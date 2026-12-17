---
title: Media Servers
description: Media server connection, inventory sync, library refresh and playback entry points
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Media Library, Connection, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Purpose of Connecting a Media Server

The media server scans files, displays the media library and plays. Through the connection MoviePilot reads inventory for duplicate checking, subscription missing-episode filling, homepage cards and playback redirection; after organizing completes it can also trigger a library refresh.

Current integration types include **Emby, Jellyfin, Plex, 极影视, 飞牛影视, 绿联影视, Navidrome, Vyo**. Inventory, music, scanning and playback capabilities are not supported identically across services; actual configuration items follow the selected type.

# Adding a Connection

1. In `Settings → Connections → Media Servers`, add an instance and enable it.
2. Fill in address, API Key, token or account information by type; names should distinguish multiple servers.
3. Test the connection, read the media library list, and choose libraries to sync.
4. Check that the media server's library directories correspond to MoviePilot's organizing destinations.
5. Run one inventory sync, then check the existence status of known movies, TV shows and individual episodes.

The server-side connection address must be reachable by **MoviePilot**; the address used for user playback redirection must also be reachable by **user devices**. Container service names can be used for backend communication, but phones usually cannot resolve those service names directly.

# Distinguishing Sync, Refresh and Playback

| Action | Direction | Use |
| --- | --- | --- |
| Inventory sync | Media server → MoviePilot | Updates media library information stored by MoviePilot |
| Scan or refresh | MoviePilot → Media server | Asks the media server to discover newly added or changed files |
| Playback entry point | MoviePilot → Player or web page | Redirects to an existing media server item; does not play on behalf of the server |
| File organizing | Source storage → Media library directory | Produces destination files; does not guarantee the server has finished scanning |

So when "files organized successfully, but MoviePilot still shows not in library", first confirm the server has scanned that file, then update inventory; do not directly disable duplicate checking.

# Sync Scope and Interval

- Sync only libraries actually needed; before the first sync confirm the account has read permission for those libraries.
- Global sync settings and single-server sync configuration need checking together; there is no need to sync the whole library frequently just for one media item to appear immediately.
- With large libraries, slow remote networks or high NAS load, the first sync may take quite long. Watch tasks and logs and avoid repeated continuous triggering.
- Sync failure or an unreachable service means inventory is unknown; it cannot directly imply an empty library. Fix the connection first, then sync again.

# Media Identity and Duplicate Checking

MoviePilot V3 expresses media identity with `media_source + media_id`. Movies and TV shows must also combine type, season/episode and other information; similar names alone do not prove the same media.

When existing files are not recognized, check whether the source ID, year, type and season/episode numbers scraped by the media server are correct. Multiple versions, specials, anime cumulative episode numbers or different source items need their correspondence confirmed first, then decide on supplementary downloading or re-organizing.

Pausing a subscription does not pause tasks already handed to the downloader; similarly, a temporarily unreachable media library does not mean all content needs re-downloading. For subscription behavior see [Subscriptions](/en/subscribe).

# Music Media Library

After MoviePilot organizes and scrapes music files, they are handed to a music-supporting media server to scan. Navidrome is one of the current built-in music server types; do not assume a service supporting only movies/TV works as a music library.

Verify albums, tracks, artist information and file paths separately. Song version, album version and existing track completeness affect duplicate checking; do not look only at the album title. For music support scope see [Music](/en/music).

# Webhook and Notifications

When playback or library events are needed, configure a MoviePilot Webhook according to server-side plugin capability. For callback addresses and authentication requirements see [External Integrations](/en/integrations).

Webhook is events the server actively sends to MoviePilot, not the same as MoviePilot periodically reading inventory; before configuring callbacks, first complete basic connection and sync. Multi-instance callbacks should carry the correct source name.

# Troubleshooting Order

1. **Files**: whether the correct file exists in the destination path and the media server can read it.
2. **Server side**: whether the media server itself can find and play it, and identity and season/episode are correct.
3. **Connection**: whether MoviePilot's connection test succeeds and the account can read that library.
4. **Sync**: whether sync scope, last result and error logs match expectations.
5. **User side**: whether phones and browsers can reach the playback address and have corresponding permission.

For lower-level query contracts and per-service limits, see the main repository's [media server query documentation](https://github.com/jxxghp/MoviePilot/blob/v3/docs/media-server-query.md).
