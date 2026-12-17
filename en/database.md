---
title: Database and Cache
description: SQLite, PostgreSQL and Redis selection, connection, persistence and migration boundaries
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Database, Cache, Operations, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Use Default Configuration First

MoviePilot defaults to **SQLite + in-process cache (cachetools)**. First deployment needs no PostgreSQL or Redis; verify business flows first, then decide whether to switch by data volume, concurrency and maintenance capability.

| Component | Responsible for | Not responsible for |
| --- | --- | --- |
| SQLite / PostgreSQL | Storing persistent data such as users, subscriptions, sites, history and system configuration | Does not directly store media files |
| In-process cache / Redis | Cache and runtime shared data | Does not replace the main database and backups |
| File system | Media, configuration files, plugin file data and logs | Does not automatically include external databases |

Switching cache to Redis does not automatically migrate SQLite data to PostgreSQL.

# SQLite

The default database is `user.db` in the actual configuration directory. The configuration directory should be persistent and use a reliable local file system; avoid multiple instances writing the same file simultaneously.

`DB_WAL_ENABLE` is currently on by default. When the database is busy, writes are slow or disk is full, first check actual disk, concurrent tasks and logs; do not handle it by deleting WAL files or modifying migration version numbers.

For online backup use `moviepilot database backup`; see [Backup and Restore](/en/backup).

## Offline Compaction

After scheduled cleanup, SQLite reuses released pages. To shrink the main database file, first create and verify a backup, then stop MoviePilot and other processes using the same database. After reserving about twice the current database file size in free space on the disk where the main database lives, run compaction.

```shell
moviepilot database compact --confirm
```

The command processes `user.db` in the current configuration directory and shows file size before and after compaction. When the database is still occupied, wait for other connections to close, then run it.
Source deployment can use the project virtual environment to run `python -m app.cli database compact --confirm`.

Docker Compose deployment uses the original service's environment variables and `/config` mount.

```shell
docker compose stop <service>
docker compose run --rm --no-deps --entrypoint moviepilot <service> database compact --confirm
docker compose start <service>
```

# PostgreSQL

Suitable when ready to maintain an independent database. Before use, create a dedicated database and account, and ensure the account has permissions needed for main database migration; when using independent plugin schemas, also check schema usage and plugin table creation permissions needed.

MoviePilot connection parameters:

```env
DB_TYPE=postgresql
DB_POSTGRESQL_HOST=postgresql
DB_POSTGRESQL_PORT=5432
DB_POSTGRESQL_DATABASE=moviepilot
DB_POSTGRESQL_USERNAME=moviepilot
DB_POSTGRESQL_PASSWORD=<redacted>
```

`postgresql` suits a service name on the same Compose network. When the database is on the host or another machine, use an address MoviePilot can actually reach, not copy `localhost` directly. For deployment key files see [Configuration Reference](/en/configuration).

## Persistence and Versions

- Explicitly choose the PostgreSQL major version; do not let an unversioned tag automatically cross major versions and change data format.
- PostgreSQL 17 and earlier images usually mount `/var/lib/postgresql/data`; official 18+ images adjust directory layout; follow the selected image's notes.
- Upgrading the database image and upgrading MoviePilot are two things; back up separately first and follow the database's own upgrade flow.
- `pg_dump` and `pg_restore` need server version compatibility; do not use an old client to back up a higher major-version server.

For official image directory conventions and upgrades see the [Postgres image notes](https://hub.docker.com/_/postgres).

## Connection Pool

For default pool size and overflow parameters see the [Configuration Item Index](/en/configuration-reference). Before enlarging the connection pool, check the database's total `max_connections` limit, synchronous and asynchronous connection pools, plugin connections and other clients.

Full-featured MoviePilot uses a single API worker. Do not solve database concurrency problems by enlarging `API_WORKERS`, otherwise scheduling, monitoring and plugin control planes run duplicated; for diagnostics see [Doctor](/en/doctor).

# Redis

When external cache is needed, first deploy Redis with authentication and a persistence strategy, then configure:

```env
CACHE_BACKEND_TYPE=redis
CACHE_BACKEND_URL=redis://:replace-with-redis-password@redis:6379/0
```

- Use the service name on the same Compose network; no need to expose 6379 to the public network.
- When the password in the URL contains reserved characters such as `@` and `:`, URL-encode correctly.
- When the same Redis holds multiple applications, first evaluate memory strategy and management permission; do not run `FLUSHALL` on a shared instance to clean MoviePilot cache.
- Database backup does not automatically back up an independent Redis service. Whether its cache and runtime facts need keeping should be arranged by actual use.

After configuring, restart and check logs, confirming the expected cache backend is used.

# Data Migration

Changing `DB_TYPE` only changes the connection target; it **does not copy old data**. SQLite and PostgreSQL migration also involves field types, JSON, constraints, auto-increment sequences, independent plugin data and the current Alembic revision.

Recommended flow:

1. Record the MoviePilot version and current database type, and back up fully.
2. Rehearse on an isolated target, keeping the source version stopped from writing or using a consistent snapshot.
3. Use a migration plan matching the current structure; check tables, constraints, sequences and business data.
4. Start the same MoviePilot version with the target database and observe migration and health status.
5. Verify users, subscriptions, history, plugins and new tasks; after confirming, switch the official connection.

> Do not copy fixed `alembic_version` values from old documentation, and do not manually modify version numbers to bypass migration. Normal V2 to V3 upgrade itself does not require changing databases; keep the original database connection.
{.is-danger}

On structure conflicts, first save errors and backups, locate following [Troubleshooting](/en/troubleshooting), and do not repeatedly run table-cleaning scripts pieced together online in a production database.
