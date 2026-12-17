---
title: Local CLI
description: V3 local installation, initialization, service management, updates, backup and tool calls
published: 1
date: 2026-12-17T11:20:00.000Z
tags: CLI, Installation, Operations, English
editor: markdown
dateCreated: 2026-04-16T12:04:54.839Z
---

# Overview

`moviepilot` is the integrated entry point for local source deployment, managing dependencies, frontend release packages, site resources, initialization, frontend/backend processes and updates. This page follows **V3** and applies to macOS and Linux; for native Windows and WSL installation support see the [Installation Guide](/en/install) separately.

Normal use needs no separate frontend clone, Rust toolchain installation or manual site resource copying. For secondary development see [Development Introduction](/en/development) separately.

# One-Click Installation

```shell
curl -fsSL https://raw.githubusercontent.com/jxxghp/MoviePilot/v3/scripts/bootstrap-local.sh | bash
```

The script checks and tries to prepare Git, curl, **uv 0.12.5+, Python 3.14+**, downloads source and installs dependencies by `uv.lock`; the frontend by default downloads the release package corresponding to `FRONTEND_VERSION` declared in backend `version.py`; V3 resources install from `resources.v3/` to `app/application/site/`.

It then prepares the local Node runtime, initializes configuration and the global command, and starts services by the installation flow. Linux system dependencies may need sudo; read the script and prompts before installing, and do not clean existing source changes without checking.

If the terminal cannot find `moviepilot`, reopen the terminal, or add the actual command directory to PATH following installer prompts. Do not repeatedly create instances in different locations to fix PATH.

# Configuration Directory

The default configuration directory is outside the program directory:

- macOS: `~/Library/Application Support/MoviePilot`
- Linux: `${XDG_CONFIG_HOME:-~/.config}/moviepilot`

```shell
moviepilot config path
moviepilot setup --config-dir /path/to/moviepilot-config
```

Interactive installation without a specified directory asks and shows the default path. Quote paths containing spaces. Program code, frontend and runtime can be reinstalled; external configuration directories and databases must be backed up separately.

# Initialization Wizard

```shell
moviepilot setup --wizard
moviepilot init --wizard
```

The CLI wizard can configure items such as administrator, API Key, database, download and media library directories, user site authentication, downloaders, media servers, notifications, AI and startup on boot. It differs from the V3 web first-administrator initialization page.

Remote downloader download directories are stored by downloader path and do not automatically create a same-name download path on this machine; media library directories belong to storage MoviePilot can access. For path relationships see [Directories and Paths](/en/directories).

Existing instances should not repeatedly run forced initialization to adjust one item; prefer the corresponding interface or `config` subcommand. Automation administrator parameters can enter shell history; interactive scenarios prefer wizard password entry.

# Common Commands

## Installation and Initialization

```shell
moviepilot install deps
moviepilot install frontend
moviepilot install resources
moviepilot install cjk --check
moviepilot init --wizard
moviepilot setup --wizard
```

| Command | Use |
| --- | --- |
| `install deps` | Creates the selected virtual environment and installs backend dependencies by lock file |
| `install frontend` | Installs the accompanying frontend release package and local runtime dependencies |
| `install resources` | Installs V3 site resources to `app/application/site/` |
| `install cjk` | Installs or checks the Agent Chinese full-text index extension |
| `init` | Initializes configuration, with explicit configuration directory possible |
| `setup` | Sequentially runs dependencies, frontend, resources and initialization |

When the Chinese index extension is not ready, the automatic installation flow warns and keeps search fallback; when supplementary installation is needed see current command help and the [main repository CLI documentation](https://github.com/jxxghp/MoviePilot/blob/v3/docs/cli.md); there is no need to reinstall all components repeatedly.

## Service Management

```shell
moviepilot start
moviepilot stop
moviepilot restart
moviepilot status
moviepilot version
moviepilot logs --lines 100
moviepilot logs --stdio
moviepilot logs --frontend
```

`start` starts the backend first, then the frontend. **Normal start and restart do not check, download or install updates**; development mode also cannot replace explicit updates.

For startup troubleshooting:

```shell
moviepilot doctor
moviepilot doctor --json
moviepilot start --safe
```

Doctor is read-only by default; `--fix` performs limited fixes; for specific boundaries see [Doctor Diagnostics](/en/doctor).

## Startup on Boot

```shell
moviepilot startup status
moviepilot startup enable
moviepilot startup disable
```

macOS uses LaunchAgent; Linux prefers systemd user services, falling back to XDG autostart when unavailable. Registration items call the same CLI startup entry point; after installation path, virtual environment or configuration directory changes, check again.

## Updates

[Back up](/en/backup) first, then:

```shell
moviepilot stop
moviepilot update all
moviepilot start
```

Update separately or choose mode as needed:

```shell
moviepilot update backend
moviepilot update frontend
moviepilot update all --skip-resources
moviepilot update all --no-dev
moviepilot update all --dev
```

- Non-DEV mode chooses the accompanying frontend by backend declaration; do not assume all components should blindly choose their own latest branch.
- DEV mode tracks development branches and downloads the latest frontend release package, re-fetching even the same version, suitable for users explicitly accepting development state.
- `MOVIEPILOT_UPDATE_DEV` affects manual update default mode; `--dev` / `--no-dev` can override.
- When fixing versions, use `moviepilot help update` to see `--ref` and `--frontend-version`; versions must actually exist and be compatible.
- When tracked source has changes, updating prompts whether to clean; refusal or non-interactive cancels. Before confirming cleaning, save your own changes first; do not understand this confirmation as lossless updating.

For background prompt, download and restart installation of stable versions see [Upgrading](/en/upgrade).

## Database Backup

```shell
moviepilot database backup
moviepilot database list
moviepilot database verify <filename>
```

Restore uses `database restore <filename> --confirm` and must stop MoviePilot first and check version and backup scope. For detailed flow and Docker one-off container usage see [Backup and Restore](/en/backup).

## Agent

```shell
moviepilot agent help me analyze why the most recent search failed
moviepilot agent --session cli-debug-1 help me see why organizing is not automatic
moviepilot agent --new-session help me summarize clear problems in the configuration
```

First enable the intelligent assistant and configure a usable model. The CLI Agent assembles official capabilities in an independent local process; the same user and session can restore persistent history and is not a read-only log query tool. When actions need limiting to clear needs, for details see [Intelligent Assistant](/en/agent).

## Configuration, Tools and Scheduling

```shell
moviepilot config path
moviepilot config keys
moviepilot config describe API_TOKEN
moviepilot config get PORT

moviepilot tool list
moviepilot tool show moviepilot_api
moviepilot tool run moviepilot_api operation_id=scheduler.list
moviepilot scheduler list
```

Current business capabilities uniformly use fixed `operation_id` values of `moviepilot_api`, no longer old independent business tool names such as `query_schedulers` and `search_torrents`. First use `tool show` to read the current parameter contract; objects, arrays and boolean values use valid JSON.

Read-only media search example:

```shell
moviepilot tool run moviepilot_api operation_id=media.search 'query={"title":"流浪地球","type":"media"}'
```

To run a scheduled task, first take the exact ID from the list, then run `moviepilot scheduler run <job_id>`. Advanced native downloader and media server capabilities have dedicated entry points; third-party interface names cannot be directly treated as MoviePilot operations.

## Uninstall

```shell
moviepilot uninstall
```

Uninstall stops CLI-managed services, cleans its installation products and handles startup items, keeping the source directory; whether to delete the configuration directory needs explicit confirmation and defaults to not deleting. Before starting, confirm the current instance and backups; do not treat uninstall as a routine troubleshooting step.

# Help and Discovery

```shell
moviepilot --help
moviepilot commands
moviepilot help install
moviepilot help update
moviepilot help config
moviepilot help database
moviepilot help tool
moviepilot help scheduler
```

Commands and fields evolve; current installation help takes priority over old screenshots. Full parameters are maintained by the [main repository CLI documentation](https://github.com/jxxghp/MoviePilot/blob/v3/docs/cli.md).

# Full Command List

```text
moviepilot install deps
moviepilot install cjk
moviepilot install frontend
moviepilot install resources
moviepilot init
moviepilot setup
moviepilot uninstall
moviepilot update backend
moviepilot update frontend
moviepilot update all
moviepilot startup enable
moviepilot startup disable
moviepilot startup status
moviepilot agent
moviepilot start
moviepilot stop
moviepilot restart
moviepilot status
moviepilot logs
moviepilot doctor
moviepilot version
moviepilot config path
moviepilot config list
moviepilot config get
moviepilot config set
moviepilot config keys
moviepilot config describe
moviepilot database backup
moviepilot database list
moviepilot database verify
moviepilot database restore
moviepilot tool list
moviepilot tool show
moviepilot tool run
moviepilot scheduler list
moviepilot scheduler run
moviepilot help
moviepilot commands
```

Subcommands needing parameters should first be viewed through `moviepilot help <command>`; do not treat the list as an installation script to execute sequentially in full.

# Related Notes

- Docker deployment continues using container lifecycle; do not start another local instance with the same configuration directory on the host.
- Resources, plugins, frontend, backend and Rust packages have separate versions; record the real combination when accepting.
- When third-party Agents connect over HTTP see [MCP](/en/mcp); do not fill local CLI installation paths into remote server URLs.
