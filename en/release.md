---
title: Release Notes
description: Important version changes to note
published: 1
date: 2026-12-17T11:20:00.000Z
tags: English
editor: markdown
dateCreated: 2024-05-30T09:49:17.992Z
---

> This page keeps historical major-version notes; it is not a complete real-time changelog. For currently downloadable versions and changes, follow the [main program Releases](https://github.com/jxxghp/MoviePilot/releases); for V3 support scope see [V3 Notes](/en/v3), and for upgrade steps see [Upgrading](/en/upgrade).
{.is-info}


> Visit [here](https://github.com/jxxghp/MoviePilot/releases) for all version changelogs. This page only explains major historical changes; before upgrading, understand this information and prepare well.
{.is-success}

# v3.0.0

MoviePilot V3 is an independent major version. Site indexes and authentication resources use the V3 resource system, and the independent image is `jxxghp/moviepilot-v3:latest`. V3 is compatible with V2 configuration and database data; plugins that do not use changed V3 contracts can be reused directly; plugins needing adaptation should install the V3-specific version provided by their developer. No user data migration is needed when upgrading, but you cannot upgrade merely by restarting a V2 container; switch to the V3 image, pull again and recreate the container. After V3 completes the database upgrade it cannot switch directly back to V2; you must first restore the V2 database structure following the [downgrade steps](/en/upgrade).

[V3 Version Notes](/en/v3)

[Migrating V2 Plugins to V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md)

Main changes:

- Movie and TV show flows continue; a new media type "Music" is added.
- Music supports metadata search, site resource search, downloading, subscription and audio file organizing.
- Recommendations and discovery add a music entry point.
- Aggregated sites can declare a music branch; the site itself does not need to be a music-only site.
- The site resource directory becomes `resources.v3`, and the site package becomes `user.sites.v3.bin`.

Music does not include a built-in media library, playlists, an artist library or a player; playback and media library management remain the job of software such as Navidrome, Emby, Jellyfin and Plex.

{.is-info}

# v2.12.0
Changed the browser core to Cloak Browser (https://cloakbrowser.dev/) to improve passing Cloudflare human verification

- Pull the new image again for it to take effect
- The first startup downloads the browser core (about 140M); adjust the Docker container browser-core cache directory mapping:
> /moviepilot/.cache/ms-playwright ==> /moviepilot/.cloakbrowser


# v2.5.9
- This version and later no longer support the Python 3.11 environment; pulling the latest image again is recommended, otherwise site resources cannot be updated automatically afterwards

# v2.0.1
- MoviePilot V1 stops feature updates, only fixing major bugs and syncing site resource package updates. V2 adds many new features, some redesigned, uses an independent image, cannot be upgraded automatically from V1, and is not compatible with old configuration files and databases.

# v1.9.8
- Supports directly organizing files in Alibaba Cloud Drive and 115 cloud storage; **after this version only problem fixes are made, no new features or major changes to existing features.**

# v1.9.4
- Optimized hard link handling logic, compatible with ZSpace, and **cross-disk no longer automatically becomes copying**; **if your host directory mapping does not meet hard link conditions, after upgrading to this version it directly reports error `-1`.**


# v1.9.1
- Directory settings completely renewed, matched by priority, supporting multiple directories; existing directory configuration automatically upgrades to the new format, **but anime originally in a separate top-level directory needs manual adjustment.**
- **Note:** Because the media library directory settings structure changed, when the `Directory Monitor` plugin specifies a destination path, automatically creating category subdirectories is no longer supported. It is recommended not to specify a destination directory in the plugin, but to set the directory structure in `Settings->Directories` for the system to match automatically (enable the same-disk priority option as needed). In practice, if directories can be specified through categories, directly using the built-in downloader monitoring feature is recommended; directory monitoring is only a plugin, suitable for monitoring and organizing files not automatically downloaded through MoviePilot.

**Directory settings change comparison:**

![Directory settings change comparison](/dir.png)
