---
title: Doctor Diagnostics and Self-Rescue
description: Using moviepilot doctor to collect diagnostic information and perform safe self-rescue when abnormal
published: 1
date: 2026-12-17T11:20:00.000Z
tags: English
editor: markdown
dateCreated: 2026-06-12T07:48:42.000Z
---

# Overview

`moviepilot doctor` is MoviePilot's offline diagnostics and self-rescue entry point, suitable when the WebUI, backend API, Agent or plugins are all unusable.

It does not call the MoviePilot backend API, but directly checks local configuration, runtime files, processes, ports, logs, dependencies, database, frontend resources and the Docker environment. Before submitting an Issue, you can also use doctor first to collect diagnostic information, reducing back-and-forth log supplementation cost.

> If pages do not open, the backend does not start, or plugins cause startup abnormalities, prefer running `moviepilot doctor` to see diagnostic results; when submitting an Issue, attaching the doctor summary is recommended.
{.is-info}

# Quick Use

## Local CLI

```shell
moviepilot doctor
moviepilot doctor --json
moviepilot doctor --fix
```

Start safe mode:

```shell
moviepilot start --safe
```

## Docker

If the container is still running:

```shell
docker exec -it <container> moviepilot doctor
docker exec -it <container> moviepilot doctor --json
docker exec -it <container> moviepilot doctor --fix
```

With Docker Compose, you can also enter the corresponding service:

```shell
docker compose exec <service> moviepilot doctor
```

Here `<container>` is the container name or ID and `<service>` is the service name in the compose file.

If the container has fully exited, use the same image with the configuration directory temporarily mounted to run doctor:

```shell
docker run --rm --entrypoint python -v <config-dir>:/config <image> -m app.cli doctor
```

Here `<config-dir>` is the MoviePilot configuration directory on the host and `<image>` is the MoviePilot image currently used.

# Common Parameters

```shell
moviepilot doctor --json
moviepilot doctor --fix
moviepilot doctor --deep
```

- `--json`: outputs structured diagnostic results, suitable for saving, reporting or handing to the Issue feedback flow
- `--fix`: performs safe fixes within the whitelist scope
- `--deep`: performs deeper checks, possibly slightly slower than default diagnostics

# Diagnostic Content

Doctor performs read-only checks by default, mainly including:

- Runtime paths: program directory, configuration directory, log directory, Python interpreter
- Key configuration: `API_TOKEN`, `PORT`, `NGINX_PORT`, proxy format, safe mode
- Processes and ports: backend and frontend port listening status, whether runtime files are expired
- Log clues: recent errors in backend logs, startup logs, frontend logs and plugin logs
- Core dependencies: whether FastAPI, Pydantic, SQLAlchemy, Uvicorn, CloakBrowser, etc. can be imported
- Database: SQLite read-only opening and integrity check; PostgreSQL configuration check by default
- Frontend resources: whether `version.txt`, `service.js` or core static files exist
- Docker: whether `/config`, the virtual environment and the `moviepilot` command in the container work

`--deep` enables checks that may be slower or depend more on network environment and the current database, for example PostgreSQL TCP connectivity.

# Self-Rescue Capability

`moviepilot doctor --fix` only makes whitelist safe fixes, avoiding accidental harm to user data.

Current main fix scope:

- Cleaning runtime files pointing to exited processes
- When not locked by system environment variables, generating a compliant value for a missing or too-short `API_TOKEN`

Doctor does not automatically delete databases, modify Docker Compose, roll back migrations, disable plugins in bulk or delete user data. For risky operations needing manual confirmation, it only gives handling recommendations.

# Safe Mode

`moviepilot start --safe` or `MOVIEPILOT_SAFE_MODE=true` skips the following in this startup:

- Third-party plugin loading and plugin sync
- Scheduler and Agent scheduled tasks
- Directory monitoring
- Command registration
- Workflow background services

Safe mode does not modify user configuration and suits first restoring backend entry when plugins, scheduled tasks or Agent prevent the backend starting. After fixing the problem, remove `MOVIEPILOT_SAFE_MODE=true` or restart normally with `moviepilot start` to restore full capability.

For Docker environments, temporarily adding the environment variable and restarting the container is recommended:

```env
MOVIEPILOT_SAFE_MODE=true
```

# Docker Diagnostic Keepalive

The old image diagnostic keepalive switch is not the current V3 process management method. V3 uses supervisor inside the container to manage Nginx and the backend; when the backend exits abnormally supervisor brings it up; Docker's restart policy only handles recovery after the whole container exits abnormally or the host restarts.

```shell
docker exec -it <container> moviepilot doctor
```

Docker `HEALTHCHECK` reports container health; it does not mean Docker automatically restarts for any unhealthy status. Check actual supervisor logs, restart counts and exit causes.

## Readiness and Liveness Probes

Backend `/health/live` only confirms the process and event loop can respond; `/health/ready` returns 200 after migration, Alembic head verification and lifecycle startup complete, and 503 on startup failure or shutdown. They need no token and do not publish database paths or exception stacks.

Access the backend port directly, avoiding mistaking web homepage HTML for a healthy result. For commands and layered judgment see [Operations and Maintenance](/en/operations).

## API Worker Count

Full-featured V3 supports only `API_WORKERS=1`; the startup entry point rejects larger values before migration and background services start, avoiding duplicated scheduling, monitoring, workflows and plugins. Do not copy generic multi-worker web service templates for performance; temporary safe-mode diagnostic exceptions do not mean normal deployment can enable it.

# Issue Feedback

The related Issue feedback Skill already supports calling:

```shell
moviepilot doctor --json
```

The diagnostic summary is written into the preview and final Issue content; full doctor JSON is saved in runtime diagnostics files and by default not pasted directly into the Issue, avoiding publishing this machine's paths and overly long output.

Before publicly pasting diagnostic results, checking whether they contain this machine's paths, domains, usernames and other information you do not want public is still recommended.
