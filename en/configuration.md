---
title: Configuration Reference
description: V3 configuration sources, UI entry points, deployment variables and common settings
published: 1
date: 2026-12-17T10:00:00.000Z
tags: Configuration, V3, English
editor: markdown
dateCreated: 2024-05-30T09:48:02.073Z
---

# Choose the right configuration method first

| Content | Recommended entry | Where it is stored |
| --- | --- | --- |
| Common scalar settings, such as proxy, recognition, LLM, update switches | Web system settings or `moviepilot config` | Usually written to `app.env` in the actual configuration directory |
| Downloaders, media servers, notification channels, directories, filter rules, workflows | The corresponding settings pages | Structured configuration in the main database |
| Ports, container runtime identity, mounts, first database connection | Compose, container or process environment | Deployment configuration |
| Deployment secrets such as API Key, database password | Secret files or trusted deployment configuration | Secret mounts or the corresponding configuration source |
| Site authentication | User Authentication in the avatar menu | Stored per current resource requirements |

For complete main-program configuration fields, types and defaults, see the [Configuration Item Index](/en/configuration-reference). That index is generated from the backend configuration model and catalog; container-script-specific variables are still explained on this page and in the [Installation Guide](/en/install).

> Runtime configuration priority is: **explicit constructor parameters > process environment variables > `<CONFIG_DIR>/app.env` > secret files > default values**. Daily deployment mainly concerns the latter four. The UI saving successfully does not mean it can override a same-named environment variable; prefer one clear management source.
{.is-warning}

Fresh V3 web initialization only creates the administrator and API Key; configure connections and business settings after logging in. **The local CLI's `setup --wizard` is a different installation entry**, which can still interactively configure the database, directories, sites, connections and AI...

# Docker / Kubernetes Secrets

V3 reads main-program deployment configuration from `/run/secrets/<configuration-item-name>`. It does not read configuration in the plugin database, nor does it export file contents as environment variables or copy them to `app.env`.

- File name case must match the configuration item, for example `API_TOKEN`, `DB_POSTGRESQL_PASSWORD`.
- Files use raw UTF-8 values, without copying dotenv's outer quotes; leading and trailing whitespace is stripped.
- Lists and dictionaries use JSON, for example `["https://mp.example.com"]`.
- Empty files, invalid encoding, type constraint errors etc. warn per item and are skipped, without printing the secret in plain text.
- Same-named secret items are managed externally; the web UI/CLI does not write back `app.env` for them, even when shadowed by a higher-priority source.
- Restart after rotation. When migrating, remove old same-named values from environment variables and `app.env`, otherwise they keep taking priority.
- The directory switch `MOVIEPILOT_SECRETS_DIR` must be set in the process environment, compatible with `SECRETS_DIR`; the former takes priority. Explicit empty value, `false`, `off`, `0` disables reading.
- The common `XXX_FILE` naming convention is not supported; mount as a file with the same name as the configuration item.

```yaml
services:
  moviepilot:
    image: jxxghp/moviepilot-v3:latest
    volumes:
      - ./config:/config
    secrets:
      - source: moviepilot_api_token
        target: API_TOKEN

secrets:
  moviepilot_api_token:
    file: ./private/api_token
```

This is a secret mount snippet; for the complete container template see the [Installation Guide](/en/install). Exclude actual secret files from version control and ensure the runtime user can read them. For complete rules, see the [main repository secrets documentation](https://github.com/jxxghp/MoviePilot/blob/v3/docs/secrets.md).

# Environment variables

Environment variables suit settings that must be determined before startup. After editing Compose, recreate the container to apply the new environment; merely editing files inside the container or clicking ordinary restart is not enough.

## Site authentication

`AUTH_SITE` and site-specific parameters are determined by the current authentication resources. Prefer the `User Authentication` UI, which dynamically shows usable sites and required parameters; do not judge current support from fixed site tables from years ago.

The environment variable method still applies to automated deployment; parameter names and meanings follow the current authentication UI and resource explanations. Authentication qualification and a site's Cookie/API Key validity are checked separately; see [Basics](/en/basic) and [Sites](/en/site) for details.

## Basic settings

| Variable | Purpose and notes |
| --- | --- |
| `NGINX_PORT` / `PORT` | Default web 3000, API 3001; must not conflict. Container ports and host port mappings are maintained separately |
| `HOST` | Backend listening address, default `0.0.0.0`, not the browser access URL |
| `CONFIG_DIR` | Configuration directory; usually `/config` in Docker, see below for the CLI default external directory |
| `TZ` | Instance time zone, default `Asia/Shanghai`, affects time interpretation such as Cron |
| `PUID` / `PGID` / `UMASK` | Docker runtime identity and new-file permissions, must coordinate with host directory permissions and ACLs |
| `START_NOGOSU` | Container does not switch runtime user, for situations where non-root container permissions are understood; `PUID/PGID` then has no effect |
| `NGINX_CLIENT_MAX_BODY_SIZE` | Request body size limit of the Docker built-in proxy, check together with the outer proxy |

V3 does not initialize the administrator password via the deployment variable `SUPERUSER_PASSWORD`. Fresh web installs create it via the initialization page; CLI automation uses its own explicit parameters. Do not keep the administrator password in plain text as long-term environment configuration.

## HTTPS access

HTTPS can be managed by an outer reverse proxy, or configured via the Docker built-in certificate feature:

| Variable | Purpose |
| --- | --- |
| `ENABLE_SSL` | Docker built-in HTTPS switch |
| `SSL_DOMAIN` / `SSL_NGINX_PORT` | Certificate domain and HTTPS listening port |
| `SSL_EMAIL` | Certificate application email |
| `AUTO_ISSUE_CERT` | Automatic certificate issuance switch; when enabled, prepare DNS verification |
| `DNS_PROVIDER` / `ACME_ENV_*` | acme.sh DNS provider and its authorization parameters |

Manual certificates use `/config/certs/latest/fullchain.pem` and `privkey.pem`. Certificate application capability only solves certificates and listening; it does not replace domain resolution, port forwarding or access control. For reverse proxy, streaming response and passkey requirements, see [Domain and Reverse Proxy](/en/reverse-proxy).

# Configuration file

`app.env` in the actual configuration directory uses dotenv format. Do not create a same-named file in another empty directory and think it takes effect automatically, and do not treat an old `main` branch template as the complete V3 parameter table.

```env
APP_DOMAIN=https://mp.example.com
PROXY_HOST=http://192.168.1.2:7890
AI_AGENT_ENABLE=false
```

The above only illustrates the format; do not add ineffective addresses for unneeded features. After manually editing the file, restart as required by the corresponding configuration; hot-updatable items are preferably saved in the UI and read back.

Default local configuration directory locations:

- macOS: `~/Library/Application Support/MoviePilot`
- Linux: `${XDG_CONFIG_HOME:-~/.config}/moviepilot`

```shell
moviepilot config path
moviepilot config keys
moviepilot config describe API_TOKEN
moviepilot config get PORT
```

List or dictionary parameters use valid JSON. Do not publicly share `config list` output containing full secrets directly.

## Frontend configuration entries

| Entry | Common content |
| --- | --- |
| `Settings → System` | Basic, advanced, network, search, subscription, site, AI assistant and laboratory groups... |
| `Settings → Advanced Settings → Media` | Master switch for [music features](/en/music), on by default; when off, hides music features and settings and stops background music branches, while keeping separate access to the music page |
| `Settings → Connection` | Downloaders and media servers |
| `Settings → Directories` | Storage, source and destination directories, organizing, scraping and automatic classification |
| `Settings → Notifications` | Notification channels, message types and sending scope |
| User management and personal information | User permissions, channel authorization, OTP, passkey and account linking |
| Plugin settings and plugin market | Installed plugins, configuration, plugin market addresses |
| Workflow | Workflows, actions and trigger methods |

Specific groups adjust with the compatible frontend; names follow the current version. Structured settings cannot be created merely by adding same-named environment variables.

## Basic configuration

`APP_DOMAIN` is the root address of the domain users actually access; `API_V1_STR` defaults to `/api/v1` and usually needs no change; `FRONTEND_PATH` is managed by the image or CLI installation process. For differences between administrators, ordinary users and API Key, see [Users and Security](/en/security).

## Network & proxy

`PROXY_HOST`, `DOH_ENABLE`, `DOH_DOMAINS`, `DOH_RESOLVERS` handle problems at different layers. First determine whether it is DNS, TLS, HTTP status or destination service rejection; do not change all parameters at once.

`GITHUB_PROXY` relays GitHub downloads, `GITHUB_TOKEN` authenticates corresponding GitHub access; they are not the same feature. Do not hand URLs containing private Tokens to untrusted relay services. For network dependencies, see [Environment Preparation](/en/ready).

## Restart & system update

- `MOVIEPILOT_AUTO_UPDATE`: boolean value, default `false`, enables stable version checking and reminders, without automatically downloading or installing.
- `AUTO_UPDATE_RESOURCE`: independently controls site resource checking; installing resources still needs confirmation and applies on restart.
- `MOVIEPILOT_UPDATE_DEV`: independent development-mode switch; Docker startup tracks the development branch, and the local CLI affects the default mode of manual `update`.

Ordinary restart, stable upgrade and image rebuild are explained separately in [Upgrade](/en/upgrade). The legacy value conversion `dev/release` is not a current way to fill these in.

## Cache

Default `CACHE_BACKEND_TYPE=cachetools`. Redis connects via `CACHE_BACKEND_URL` and does not replace the main database. Image, package and temporary file caches have separate capacity or retention configuration; see [Database and Cache](/en/database) and [Operations](/en/operations).

## Database configuration

SQLite by default; for PostgreSQL configure `DB_TYPE` and `DB_POSTGRESQL_*`. Switching connections does not migrate old data; do not manually edit `alembic_version` to bypass schema migration. For deployment and migration boundaries see [Database and Cache](/en/database), and for automatic backup configuration see [Backup and Restore](/en/backup).

## Security authentication configuration

`API_TOKEN` is at least 16 characters, protected as an administrator-level integration key. `ALLOWED_HOSTS` in current configuration represents allowed cross-origin sources, not a NAS firewall or client IP whitelist. `API_DOCS_ENABLE` controls the versioned API documentation entry, off by default.

## Log configuration

Log level, rotation size and retained count are controlled by `LOG_LEVEL`, `LOG_MAX_FILE_SIZE`, `LOG_BACKUP_COUNT`... For log format and async-write compatibility items see the [Configuration Item Index](/en/configuration-reference), and for reading and masking sensitive information see [Operations](/en/operations).

## Security

Image proxy domain configuration and private-network passthrough affect SSRF protection; configure only for clearly needed sources, and do not use wildcards to exclude all checks. For plugin code data scope, MCP keys and AI attachments, see [Users and Security](/en/security).

## AI assistant

Minimum configuration is enabling `AI_AGENT_ENABLE` and choosing a usable `LLM_PROVIDER`, `LLM_MODEL`, `LLM_API_KEY` and necessary `LLM_BASE_URL`. Model catalogs change; UI loading and connection tests are authoritative.

- `LLM_API_PROTOCOL`: `auto`, `chat_completions` or `responses`, chosen by compatible endpoint capability.
- `LLM_WEB_SEARCH_MODE`: `local`, `builtin`, `auto`, `disabled`; server-side search also depends on model catalog declarations and actual provider capability.
- `LLM_TEMPERATURE`: empty does not override the provider default; explicit `0` differs from empty.
- Image input, voice input and voice output have separate switches; audio also fills in `AUDIO_INPUT_*`, `AUDIO_OUTPUT_*` independently.
- For timeout, context, tool and scheduled task parameters see the configuration index; do not casually release all resource limits in pursuit of speed.

For use cases and channel explanations, see [AI Assistant](/en/agent).

## Media organizing

The directories page maintains source, destination, monitoring method, organizing method and overwrite mode. `MOVIE_RENAME_FORMAT`, `TV_RENAME_FORMAT`, `MUSIC_RENAME_FORMAT` affect naming; the organizing flow, task timeout and failure retry have other independent parameters. Preview before executing; see [Directories and Paths](/en/directories) and [File Organizing](/en/reorganize).

## Media recognition

`RECOGNIZE_SOURCE`, `SEARCH_SOURCE`, `SCRAP_SOURCE` affect recognition, search and scraping respectively; do not interpret changing one item as changing all sources. TV/movie and music identity in V3 is represented by source and original ID pairs. For advanced TMDB, TVDB, Bangumi, Fanart and music source parameters, see the index.

## Media server

Connection parameters are configured on the connection page; `MEDIASERVER_SYNC_INTERVAL` is the global sync-interval related item. Library sync, scan requests and playback are checked separately; see [Media Server](/en/mediaserver).

## Subscriptions

`SUBSCRIBE_MODE` selects automatic fetching or RSS mode, `SUBSCRIBE_SEARCH` and `SUBSCRIBE_SEARCH_INTERVAL` control proactive search, and `LOCAL_EXISTS_SEARCH` relates to checking existing media. Refresh and search are not the same cycle; see [Subscriptions](/en/subscribe) for details.

## Sites

Site details maintain credentials, RSS, priority and connection parameters. Browser simulation, FlareSolverr... are special-scenario capabilities and do not mean every site must enable them. For current resource support and error types, see [Sites](/en/site).

## Search & download

Global search sources, filter rules and specific subscription conditions together affect results. Downloaders and directories are maintained via their pages; for actual types and defaults of advanced items such as `SEARCH_RESOURCE_PAGES`, see the index. For current directory selection in manual download, see [Download](/en/download).

## CookieCloud

The UI maintains the service address, user key, end-to-end encryption password and sync interval; the built-in service is controlled by `COOKIECLOUD_ENABLE_LOCAL`. CookieCloud syncs browser Cookies and does not replace site authentication, downloader accounts or media servers.

## Background services

Task IDs follow the current scheduler list, viewable via `moviepilot scheduler list`. `MP_SERVER_HOST` refers to the peripheral central service, not this machine's backend API address; for related boundaries see [External Integrations](/en/integrations).

## Plugins

The plugin market and per-plugin configuration are maintained separately. `PLUGIN_INSTALL_FROM_RELEASE`, `PLUGIN_RELEASE_TIMEOUT`, `PLUGIN_AUTO_RELOAD`... control server installation and development behavior; for dependency and V3 compatibility requirements see [Plugins](/en/plugin) and [Plugin Development](/en/plugindev).

## Sharing

Usage statistics, plugin statistics, subscriptions and workflow sharing have separate switches. Before enabling, understand the sending scope; do not share credentials, private RSS or workflows without sensitive information masked. For central service responsibilities, see [Project and Feature Map](/en/projects).

## Cloud drives

Alibaba cloud drive, 115 and pooled storage complete authorization and access verification on the directories page first. Main-program open platform identifiers are not the user's own credentials; do not merely edit global identifiers in place of actual account authorization. See [Storage and File Management](/en/storage).

## Personalization

UI settings, wallpaper, primary color... fall within user or client scope, and adjustable items differ between the App and ordinary web. Confirm you are adjusting the current account and current entry first; see [iOS and PWA](/en/mobile) and [Interface Theming](/en/themedev).

## Performance

`RUST_ACCEL`, `BIG_MEMORY_MODE`, encoding probing and background concurrency affect different stages. Look at load and bottlenecks first, then adjust item by item; do not increase the full-featured instance's background process count by raising `API_WORKERS`. See [Operations](/en/operations).

## Data cleanup

`DATA_CLEANUP_ENABLE` and the various `*_DAYS` control history record retention; main database backup uses independent `DB_BACKUP_*`. Cleaning records, cleaning cache and deleting media files are not the same action; back up and check the target scope first.

After enabling scheduled data cleanup, subscription rounds generated from search and refresh are cleaned in batches by end time.

- `DATA_CLEANUP_SUBSCRIBE_ACTIVITY_EMPTY_DAYS` keeps empty rounds for 14 days by default.
- `DATA_CLEANUP_SUBSCRIBE_ACTIVITY_DAYS` keeps other final-state rounds for 90 days by default.

Setting an item to `0` disables time-based cleanup for that round type. In-progress rounds, rounds awaiting retry and subscription lifecycle events are kept.
When SQLite main database disk space needs releasing, compaction can be arranged while stopped. See [Database and Cache](/en/database#sqlite).

# Settings item and variable cross-reference

For complete static fields, types, defaults and source commits, see the [Configuration Item Index](/en/configuration-reference). When confirming a specific parameter in the current version:

```shell
moviepilot config keys
moviepilot config describe <configuration-item-name>
```

The index does not show actual runtime values. External management, compatibility migration and environment differences can affect the final result; the current version's explanation and read-back after saving are authoritative.

# Installing Redis

Not required for first deployment. When external cache is needed, set authentication, network, persistence and the connection URL following [Database and Cache](/en/database); for full combined deployment see the [Installation Guide](/en/install). Do not misjudge an anonymous `PING` failing against password-protected Redis as the service not having started.

# Installing Postgresql

Not required for first deployment. For differences between new deployments and version directories see [Database and Cache](/en/database); before migrating, use [Backup and Restore](/en/backup) to create a consistent backup, and do not copy old pinned revisions or table-dropping scripts.

# External service paths

Common callback paths:

- Receiving messages: `/api/v1/message/?token=<API_TOKEN>&source=<configuration-name>`.
- Webhook: `/api/v1/webhook?token=<API_TOKEN>&source=<configuration-name>`.
- HTTP MCP: `/api/v1/mcp`, prefer the `X-API-KEY` request header.

Different notification channels do not necessarily all use the same HTTP callback. For complete authentication and applicable scope, see [External Integrations](/en/integrations), [Notifications](/en/notification) and [MCP](/en/mcp).
