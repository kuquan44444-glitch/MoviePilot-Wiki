---
title: Backup and Restore
description: Online consistent database backup, configuration archiving, offline restore and migration acceptance
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Backup, Operations, Upgrade, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# What Needs Backing Up

| Content | Includes | Backup method |
| --- | --- | --- |
| MoviePilot main database | Users, sites, subscriptions, history, system and plugin configuration, etc. | Use the built-in database backup or the corresponding database tool |
| Full configuration directory | `app.env`, configuration files such as categories, plugin file data, keys and runtime data | Archive the real configuration directory after stopping writes |
| External deployment configuration | Compose, environment variables, secret files, reverse proxy, external database connections | Back up separately and protect credentials |
| Plugin databases and external services | Independent plugin data, downloaders, PostgreSQL, private Server, etc. | Back up in their own format and restore flow |
| Media files | Downloaded source files, organizing results, subtitles and scraped files | File system snapshot or independent file backup |

Database backup does not include all media files and is not a whole-NAS backup. Docker `/config` is a container path; when backing up, first find the corresponding real host directory; for local installation use `moviepilot config path` to confirm.

# Creating and Verifying Database Backups

Local CLI:

```shell
moviepilot database backup
moviepilot database list
```

Copy the actual file name from the list, then verify:

```shell
moviepilot database verify <filename>
```

For Docker Compose deployment, run in the directory containing the Compose file; for example with service name `moviepilot`:

```shell
docker compose exec moviepilot moviepilot database backup
docker compose exec moviepilot moviepilot database list
docker compose exec moviepilot moviepilot database verify <filename>
```

The service name `moviepilot` here is not necessarily the same as `container_name`. Angle-bracket content is a placeholder; do not run it verbatim. The backup command accesses the database the current configuration points to; before running, confirm the connection is the instance to protect.

SQLite uses the online backup API; PostgreSQL uses the custom format of `pg_dump`. For source deployment with PostgreSQL, prepare `pg_dump` and `pg_restore` in the runtime environment and ensure the client is compatible with the database version.

Backups default to `database_backup/` in the configuration directory and can be adjusted with `DB_BACKUP_PATH`. Plugin SQLite databases also have independent backup directories; plugin and external service restore scope should be checked separately — do not treat restoring the main database as all plugin files restored.

# Automatic Backup

| Setting | Default | Meaning |
| --- | --- | --- |
| `DB_BACKUP_ENABLE` | `false` | Enable scheduled database backup |
| `DB_BACKUP_CRON` | `0 3 * * *` | Daily 03:00 in the instance time zone; empty means no scheduled task registered |
| `DB_BACKUP_ON_UPGRADE` | `true` | Create a restore point first when database migration is detected |
| `DB_BACKUP_RETENTION_DAYS` | `30` | Local retention days; `0` means no time-based cleanup |
| `DB_BACKUP_MAX_COUNT` | `30` | Maximum local copies kept; `0` means no count-based cleanup |

For configuration details see the [Configuration Item Index](/en/configuration-reference). Automatic backups and pre-upgrade restore points cannot replace off-machine backups; if the configuration disk fails, backups in the same directory may be lost together.

# Archiving the Configuration Directory

Before upgrading, migrating or adjusting storage, besides database backup, archiving the full configuration directory and deployment configuration is recommended:

1. Record the current backend, frontend, image versions and configuration directory.
2. Create and verify a database backup.
3. Stop MoviePilot and wait for background tasks to exit.
4. Use system backup tools to copy the configuration directory, secret files and Compose file, preserving permissions and times.
5. PostgreSQL deployments keep a separate database backup; do not directly package a running PostgreSQL data directory as a consistent backup.
6. Copy the backup to another trusted location and verify it is readable.

For SQLite with WAL enabled, do not copy only `user.db` while running and ignore unmerged writes. Prefer online backup; full directory archiving should be done after stopping writes.

# Offline Restore

> Restore overwrites the current database. First keep a backup of the current state, check the target version and backup time, stop MoviePilot, then operate. The running Web API provides no database restore entry point.
{.is-danger}

Local CLI:

```shell
moviepilot stop
moviepilot database restore <filename> --confirm
moviepilot start
```

Docker Compose:

```shell
docker compose stop moviepilot
docker compose run --rm --no-deps --entrypoint moviepilot moviepilot database restore <filename> --confirm
docker compose start moviepilot
```

The one-off container must reuse the original service's configuration directory, database connection and secret mounts. The PostgreSQL database service should stay reachable; what stops is MoviePilot's writing processes.

When restoring files, old configuration and the database should use the same restore point. Cross-V2/V3 database structure cannot be reverted just by changing the image; see [Upgrading](/en/upgrade).

# Post-Migration Acceptance

- The original administrator can log in and regular user permissions are correct.
- Counts of sites, subscriptions, download history and organizing history match expectations.
- Plugin configuration and necessary file data work.
- Download paths, media library, shares and file permissions on the new machine are remapped.
- A new test task completes and notifications reach the correct account.
- Automatic backup can be created again in the new environment and passes verification.

Backups contain Cookies, Tokens and personal data; do not upload them to public repositories or attach them directly in Issues.
