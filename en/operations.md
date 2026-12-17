---
title: Operations and Maintenance
description: Daily checks of health probes, logs, background tasks, capacity and updates
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Operations, Diagnostics, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# What to Check Daily

| Check item | Focus |
| --- | --- |
| Service status | Whether the backend is ready and the container restarts repeatedly |
| Business results | Subscription activity, download progress, organizing history and failure causes |
| Space | Configuration disk, download disk, media library, backups and logs |
| External connections | Sites, downloaders, media servers, notifications and model services |
| Backups | Most recent time, verification result, off-machine copy and retention strategy |
| Versions | Backend, frontend, site resources and plugins, not just a single version number |

# Health Checks

The backend provides two minimal probes that need no token:

| Path | What it indicates |
| --- | --- |
| `/health/live` | The process and event loop can respond |
| `/health/ready` | Database migration, Alembic head verification and lifecycle startup have completed |

The default local API port is 3001:

```shell
curl --fail --show-error http://127.0.0.1:3001/health/ready
```

Inside Docker you can run:

```shell
docker compose exec moviepilot curl --fail --show-error http://127.0.0.1:3001/health/ready
```

Adjust to the actual backend port. Do not treat the frontend HTML homepage returned on 3000 as a passing probe. The readiness probe returns 503 when startup is incomplete, failed or shutting down; it does not guarantee every site, plugin and external service is healthy.

Probes only return minimal status; for detailed causes see logs or the local Doctor. The Docker image includes a health check; container health status and restart count should be checked separately.

# Logs and Diagnostics

Local CLI:

```shell
moviepilot status
moviepilot version
moviepilot logs --lines 100
moviepilot logs --stdio
moviepilot logs --frontend
moviepilot doctor
```

Docker Compose:

```shell
docker compose ps
docker compose logs --tail 100 moviepilot
docker compose exec moviepilot moviepilot doctor
```

The main log is `logs/moviepilot.log` in the actual configuration directory. The CLI also keeps backend and frontend startup logs; container-layer problems need `docker compose logs` as well. For detailed commands see [Local CLI](/en/cli) and [Doctor](/en/doctor).

Prefer capturing the complete error within the same time range as the operation, not just the last line. Record task or history identifiers to help correlate search, download and organizing. Before publishing, mask credentials, full callback URLs and unnecessary private paths.

# Background Tasks

Built-in system scheduling, subscription refresh, directory monitoring, plugin services, workflows and Agent scheduled tasks each have their own entry point. Before triggering manually, first check whether the same task is already running, avoiding repeated clicks creating extra requests.

```shell
moviepilot scheduler list
```

When a task needs to run, take the actual task ID from the current list, then use `moviepilot scheduler run <job_id>`. Do not directly treat a business tool name or a task name from old guides as the current ID.

Pausing a subscription, disabling a workflow or restarting a service does not withdraw tasks already sent to an external downloader. To check final task status, see [Subscriptions](/en/subscribe) and [Workflows](/en/workflow).

# Shutdown and Restart

Docker V3 uses supervisor to manage Nginx and the backend; restarting from the web does not need the Docker Socket. Compose uses `stop_grace_period: 120s` to allow time for background finishing; host restart and abnormal container recovery are handled by the Docker restart strategy.

Restarting does not replace upgrading. Stable updates, resource updates and development mode have different switches; see [Upgrading](/en/upgrade). When a plugin prevents entering the page, first use [safe mode](/en/doctor), then locate the specific plugin.

# Space and Performance

- Besides the database, the configuration directory also grows with logs, images, package cache, temporary files and backups.
- Data cleanup sets retention time by record category; it is not automatic cleanup of all media files.
- Large media library sync, compatible directory scanning, music scraping and batch organizing can clearly increase disk and network load; check in batches, then expand.
- Do not directly flush a shared Redis, delete database log files or clean media source directories still in use for "optimization".
- Rust acceleration status and switches are in the current laboratory settings; turning acceleration off can be used for troubleshooting comparison and does not mean Rust must be compiled in the main program yourself.

Before cleaning or moving, first confirm what is regenerable cache and what is unique data. For configuration, backup and database maintenance specifics, see [Configuration Reference](/en/configuration), [Backup and Restore](/en/backup) and [Database and Cache](/en/database).
