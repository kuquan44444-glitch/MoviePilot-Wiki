---
title: Troubleshooting
description: Locating problems layer by layer across startup, recognition, search, download, organizing, notifications and clients
published: 1
date: 2026-12-17T10:00:00.000Z
tags: Troubleshooting, Diagnostics, English
editor: markdown
dateCreated: 2024-05-30T09:55:21.946Z
---

# First, locate the failing stage

Keep the error time and full error first, then change configuration. Change only one verifiable condition at a time; avoid simultaneously changing the database, clearing cache, changing proxy and reinstalling plugins and losing the trail.

| Symptom | Check first | Topic |
| --- | --- | --- |
| Page does not open, startup never finishes | Container/process, backend readiness, database, startup logs | [Doctor](/en/doctor), [Operations](/en/operations) |
| Page loads but the API fails | Frontend/backend versions, proxy destination, whether HTML is being taken as JSON | [Reverse Proxy](/en/reverse-proxy) |
| Media not found or recognized wrongly | Source network, title, year, media type and source ID | [Search](/en/search), [Basics](/en/basic) |
| Site login works but no resources found | Authentication qualification, site credentials, indexer type, filtering and rate limits | [Sites](/en/site) |
| Subscription does not download | Status, library, target episode count, rules, refresh/search activity | [Subscriptions](/en/subscribe) |
| Downloader finishes but nothing enters the library | Paths, file access, monitoring, organizing history and overwrite policy | [Directories](/en/directories), [Organizing](/en/reorganize) |
| Library does not show new files | File readability, media server scan, MoviePilot library sync | [Media Server](/en/mediaserver) |
| Notifications arrive but interaction fails | Channel authorization, account linking and feature permissions | [Users and Security](/en/security) |
| Phone connection or push notification fails | Instance address, compatible versions, signing capability and device linking | [iOS and PWA](/en/mobile) |

# Page or backend does not start

Local CLI:

```shell
moviepilot status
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

Adjust to the actual service name. When the container has exited, use the one-off diagnostics method in [Doctor](/en/doctor), reusing the original mounts and connection settings.

- **Database connection or migration failure**: check the actual configuration directory, database address, permissions, remaining capacity and the full Alembic error. Do not wipe the database or manually edit the revision.
- **Plugin causing startup failure**: temporarily enter the backend in safe mode, locate the specific plugin, then handle it; do not directly delete all configuration.
- **Port occupied**: distinguish container ports, host mappings and local service listening, and confirm a second instance is not started with the same configuration directory.
- **Repeated restarts**: check supervisor, the container exit cause and health status; ordinary restart policies cannot fix code or dependency errors.

The backend's `/health/ready` reflects whether core startup is complete better than "the port connects"; see [Operations](/en/operations).

# Recognition, search and subscriptions

## Media found, but fewer site results

Exact media search matches target identity, type, year and season/episode, and applies related rules. Original search results on the site's web page do not mean all of them suit MoviePilot's current task.

Look at the specific reasons candidates were filtered first, then consider adjusting rules; do not disable all checks for the sake of quantity. For differences between direct site search and exact media search, see [Search](/en/search).

## User authentication succeeds, but a site cannot be searched

Authentication qualification, site login, search interface and download permission are different checks. Check that site's actual credentials, domain, API/RSS support, site categories, browser simulation and most recent error type.

If only one site fails, locate that site first; do not replace every site's Cookie because of it. Authentication timeout, DNS, TLS, HTTP rejection and credential errors are handled separately.

## Subscription waits forever or has no new tasks

Check whether the subscription is paused, not yet started, already satisfied by the library or upgrading to a better release; then look at candidates, filtering, refresh/search records, site waiting time and queueing. Current automatic refresh has day/night time windows; do not judge faults by the old explanation "completely stops at night".

Manually specifying a paused subscription can still trigger one supplementary search, and pausing does not revoke tasks already handed to the downloader. For full semantics, see [Subscriptions](/en/subscribe).

# Download, organizing and library

## Downloader connects successfully, but completed files are not found

A connection test only verifies the interface. Pick a real completed file and compare the path returned by the downloader with the path in MoviePilot file management; across containers or remote machines there must be real file access and mapping — merely substituting strings does not transfer files.

## Organizing preview succeeds, actual execution fails

Preview is a plan; it does not lock subsequent file permissions, capacity, network and destination state. Check the actual execution error and per-file results; if the destination has partial results, check the content before retrying, avoiding duplicate overwrites.

## File entered the library, page still shows it does not exist

Check separately the destination file, the media server's own entries, scan status and MoviePilot's library sync scope. A media server query failure means unknown, not that the library is empty. See [Media Server](/en/mediaserver).

## Music has wrong album or incomplete tracks

Check tags, CUE, directories, track numbers and the specific release version; look at recognition evidence in preview first, and when needed correct by album then preview again. Covers, lyrics and audio identity are checked separately; see [Music](/en/music) and [Music Organizing](/en/reorganize).

# Hard link transfer shows error "-1"

The common cause is source and destination being on different file systems, storage pools or separate container mounts, so a hard link cannot be created. Also check the actual storage type, directory permissions and destination conflicts.

Following [Directories and Paths](/en/directories), check the shared mount root and real file system first; do not turn every link error into "automatic copy" hiding capacity and policy changes. The early V1 automatic-copy compatibility behavior applies only to historical versions; see [Release Notes](/en/release).

# Directory monitoring does not automatically organize files

1. Check the source directory, monitoring method, destination directory and current task records.
2. Downloader monitoring checks real completion status and paths; directory monitoring checks operating system file event support.
3. When SMB, NFS or cloud drive mounts do not provide complete events, evaluate compatible scanning or workflows per scenario, minding load.
4. Only when logs clearly state insufficient inotify quota, check and adjust on the Linux host; do not copy commands into containers or non-Linux systems.

For read-only quota checks see [Environment Preparation](/en/ready); do not unconditionally rewrite system kernel parameters.

# Notifications and AI

## Notifications received, but commands are rejected

Receiving notifications does not mean having operation permission. Current V3 members need to apply and be approved by the web system administrator in channel authorization; linking a web account does not replace approval, and legacy default recipients are not automatically granted permission.

## AI assistant does not respond or calls fail

Check layer by layer: model connection, provider protocol, model name, Key, proxy, timeout, tool results and current account permissions. A normal text model does not mean voice or image capabilities work; audio has independent parameters.

Do not repeatedly send the same download or delete request when the model times out; check the actual business result first. For complete settings, see [AI Assistant](/en/agent) and [MCP](/en/mcp).

# Page does not scroll normally

Disable additional CSS, third-party web UI or PWA first, then refresh to verify. Old custom styles may depend on changed structures; the official iOS App's native UI entry differs from the web.

# Page displays abnormally, scrolling is abnormal, options do not show and other UI problems

Check the frontend version declared as accompanying the backend, and clear browser resource cache via the entry in the about/update dialog. The reverse proxy should not long-cache the home page, Service Worker, user APIs or login responses.

If it appears only in a specific browser, window width or client, record the specific version and screenshots, and keep the first effective error from the developer console; do not just report "the latest version is abnormal".

# Browser kernel downloads repeatedly on startup

Check whether the kernel directory actually used by the image is correctly persisted. The current V3 example is:

```text
/moviepilot-v3/core:/moviepilot/.cloakbrowser
```

Confirm the mount is not replaced by another empty directory and the runtime user can read and write it, and check the download failure cause together with startup logs. The old V1 Playwright path cannot directly serve as the current V3 path.

# Restart log outputs `No module named 'app.helper.sites'`

This is a historical error common in old-version installations or incomplete updates. Current V3 site resources are at `app/application/site/`, and old plugin imports are handled through an exact compatibility layer; do not manually create `app/helper` and copy files of a different version.

Check whether the image, source code, Python environment and resources come from consistent versions. Keep the data mapping and rebuild with the correct image, or install resources and dependencies following the current CLI; back up first, do not delete `/config`.

# Search reports error: `SitesHelper' object has no attribute 'async_get_indexers'`

In old V2 this could be a main program and resource version mismatch. Current V3 also needs the main program and V3 resource combination checked; do not copy old minimum resource versions or mix `resources.v2`. For fixes see [Upgrade](/en/upgrade) and [Sites](/en/site).

# Sending effective feedback

Please provide:

- The specific time the problem occurred, the operation entry, expected and actual results.
- Deployment method, backend and frontend versions, and related resource/plugin/App/system versions.
- Minimum reproducible steps; for file problems include file names and path relationships with sensitive information masked.
- Full errors and necessary context from the same time period, with a Doctor summary when needed.
- Actions already tried, and whether other sites, accounts or devices are affected.

Do not send complete databases, `app.env`, Cookies, Authorization, Tokens, Passkeys or unmasked collection packages. For choosing the feedback repository see [Project and Feature Map](/en/projects); you can also discuss in the [discussion group](https://t.me/moviepilot_official).
