---
title: Environment Preparation
description: Before installation, confirm network, storage, downloader, media server and authentication conditions
published: 1
date: 2026-12-17T10:00:00.000Z
tags: Introduction, Installation, English
editor: markdown
dateCreated: 2024-05-30T06:48:30.890Z
---

# Network

Depending on the features used, MoviePilot accesses metadata services, GitHub release resources, sites, downloaders, media servers, notification platforms and model services. **The browser being able to reach something does not mean the container or backend process can**; verify from the actual runtime environment.

| Destination | Common use | Impact of failure |
| --- | --- | --- |
| Metadata sources such as TMDB | Search, recognition, scraping | Media may not be recognized correctly or metadata may be unavailable |
| GitHub and release assets | Installing and updating the main program, frontend, plugins and site resources | Installation or download fails; do not repeatedly interrupt and restart |
| Sites | Search, RSS, download links, user information | The corresponding site fails; this does not mean all sites are unusable |
| Downloader and media server | Submitting tasks, reading libraries, refresh and playback links | The corresponding business stage fails |
| Notifications, LLM, cover and lyrics sources | Optional extension features | Network and credentials need separate checks |

### Dedicated proxy

Maintain `PROXY_HOST` in the actual deployment configuration or web settings. The address must be reachable from MoviePilot; `127.0.0.1` inside a container refers to the container itself. When authentication or a special protocol is needed, fill it in according to the current fields and deployment platform requirements.

### Global proxy

When splitting traffic on the network side, distinguish metadata and GitHub, PT sites and internal network services. Do not let the downloader, media server or internal shares mistakenly go through an unreachable proxy, and do not assume every site accepts proxy egress.

### DNS pollution countermeasures and relay acceleration

First distinguish DNS, connection timeout, TLS certificate, HTTP status and server-side rejection. Configure DOH, metadata domains or `GITHUB_PROXY` as needed, adjusting only one verifiable layer at a time.

Third-party relays can access the content they forward, so choose a trusted service; do not hand site Cookies, private download addresses or authorization headers to proxies of unknown origin. For specific configuration, see [Configuration Reference](/en/configuration).

# Operating system

- Put the configuration directory and media on reliable, persistent storage, leaving space for the database, backups, logs and temporary operations.
- For container deployment, check host mounts, user UID/GID and NAS ACLs; having host root permission does not mean the container identity can write.
- Local V3 is prepared by the installer with Python 3.14+ and uv; see [Local CLI](/en/cli) for details.
- When using directory event monitoring, Linux needs sufficient inotify quota. Only adjust host limits according to the actual monitoring scale when the corresponding shortage error appears in the logs.

On Linux you can first check read-only:

```shell
sysctl fs.inotify.max_user_watches
sysctl fs.inotify.max_user_instances
```

Do not copy host kernel tuning commands into non-Linux systems or containers, and do not unconditionally raise limits to extreme values. For event support of SMB, NFS and cloud drive mounts, see [Directories and Paths](/en/directories).

# Sites

If you only organize existing files, you can prepare recognizable source files and a library directory first. When using site resource search, subscriptions and downloading, you also need a usable site account and the corresponding user authentication.

The authentication scope changes with resource updates; the selectable items in the system's `User Authentication` are authoritative, and site search credentials are maintained separately. Do not publish Cookies, Passkeys or full personal download links for authentication checks.

# Companion software

### Downloader

Built-in connections include qBittorrent, Transmission and rTorrent. Enable the corresponding Web API / RPC first, set the account and a persistent download directory, then test the connection from MoviePilot. For specific fields and path mapping, see [Downloader Connection](/en/downloaders).

### Media server

Used for playback display, library deduplication and refresh after import; choose as needed from the types supported by your version, such as Emby, Jellyfin, Plex, 极影视, 飞牛影视, 绿联影视, Navidrome and Vyo. Capabilities differ per service, and music requires a service with music support; see [Media Server](/en/mediaserver).

### CookieCloud

Used to sync site Cookies from the browser, via a supported remote service or MoviePilot's built-in service. The browser side still needs the [CookieCloud extension](https://github.com/easychen/CookieCloud), maintaining the corresponding service address, user key and end-to-end encryption password. Syncing does not replace site accounts and user authentication; see [Sites](/en/site).

### Docker manager

Being able to edit Compose, view logs, pull images and rebuild containers is enough; there is no need to expose an extra container management panel for MoviePilot. Before formal operations, confirm the configuration directory, data volumes and environment variables are preserved.

The V3 single container can start with SQLite and the in-process cache; PostgreSQL and Redis are optional, see [Database and Cache](/en/database).

### Overseerr/Jellyseerr

When multiple people need to pick movies, request and approve, this kind of request management tool can be evaluated; MoviePilot connects subscriptions through part of the Radarr/Sonarr-compatible interface. Verify MoviePilot's own complete flow first, then connect external approval; see [External Integrations](/en/integrations).

![Overseerr/Jellyseerr interface](/seerr.png)

# Pre-installation checklist

1. Confirm the deployment method, and prepare the configuration directory and the shared media root directory.
2. Confirm metadata and GitHub network reachability, and check site access independently.
3. Confirm downloader and media server addresses are reachable for the backend.
4. If using remote storage or cloud drives, verify file read/write and path relationships first.
5. Prepare a small sample and accept it step by step following the [Quick Start](/en/quickstart).
