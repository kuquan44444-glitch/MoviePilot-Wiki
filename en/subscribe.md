---
title: Subscriptions
description: V3 following new episodes, filling missing episodes, refresh, active search, pause and upgrading to a better release
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Subscriptions, V3, English
editor: markdown
dateCreated: 2024-05-30T09:54:10.581Z
---

# Subscriptions

Click the favorite/subscribe entry point in media search results, or add a subscription in media details. Before creating, confirm type, source, year and season/episode scope; when recognized identity is wrong, adding sites or lowering filters cannot solve the problem.

Completing one [manual download into the library](/en/quickstart) first, then enabling automation for the same media type, is recommended.

| Content | Check before creating |
| --- | --- |
| Movies | Title selection identity, year, inventory and target quality |
| TV shows | Season, target episode count, existing episodes and filter scope |
| Music | Song or album identity, artist, site music category |
| Download location | Downloader, directory choice, path mapping and destination storage |
| Rules | Global rules and the current subscription's specifications, sites and priority |

## V3 Music Subscriptions

Song or album subscriptions can be created, reusing the existing site, refresh, filtering, download and organizing flows. Sites must have a usable music category or independent entry point and valid login information.

Music subscriptions do not handle playlists, independent players or media server playback status sync; for the full guide see [Music](/en/music).

# Upgrading to a Better Release

Upgrading to a better release continues searching for higher-priority resources on top of an existing version. The subscription's quality rules and currently downloaded quality together decide whether to continue downloading; a larger file alone does not necessarily mean upgrading.

| Scenario | Focus |
| --- | --- |
| Movie upgrade | Current quality and target priority of the whole movie |
| TV episode upgrade | Each episode separately stores existence and quality facts, upgrading episode by episode |
| TV complete-set upgrade | A complete season pack must cover the target episode scope, not only current gaps |
| Music upgrade | Audio quality specifications, song/album identity and resource completeness |

How completion works after reaching the target is controlled by subscription mode and current quality rules. First check actual progress and pending upgrade scope; do not confuse "already has one file" with "already reached the highest quality".

The organizing side must also cooperate: choose a suitable overwrite policy, or keep quality information in naming to distinguish versions. If "never overwrite" is used and destination file names are identical, a new download does not necessarily replace the old file; for specifics see [File Organizing](/en/reorganize).

# Subscription Sites

- On the web open `Settings → Subscriptions`; in the iOS, Android and HarmonyOS apps open `Subscriptions and Search`. Movies/TV use "Subscription Sites", music uses "Music Subscription Sites". The backend and corresponding client need updating together.
- Music subscriptions with no sites checked use all enabled music-supporting sites, including aggregated sites providing music categories. Active search and subscription refresh share this setting; manual search uses [Music Search Sites](/en/search).
- A single music subscription left empty follows the global music subscription scope. After choosing specific sites, only the intersection of the two is used. If the intersection is empty, that subscription's search and site matching are skipped this round; check site selection and enabled status.
- Confirm sites are enabled, with valid login information, access and index support for that media type.
- Prefer verifying with a few stable sites first, then expand scope; adding sites cannot fix media identity, episode number or filtering errors.

# Subscription Refresh

New subscriptions keep a one-minute editing window, then are handled by the background search flow. Actual start and completion are also affected by queues, site rate limits, network and existing tasks; completion of all sites within a fixed few minutes cannot be promised.

Refresh reads recently released site resources and matches subscriptions, different from actively searching existing inventory. Seeing no target in the refresh list alone does not prove all historical site resources do not exist.

## Subscription Modes

| Mode | Data source | Suitable use and limits |
| --- | --- | --- |
| Automatic | Supported sites' resource lists | Can use list information such as promotions and corresponding seeds; still affected by site support scope |
| Site RSS | RSS address in site configuration | Period controlled by RSS settings; usable count, fields and promotion information are limited by site RSS |

Current V3 automatic mode allocates each site **36 time slices** per day: 32 from 07:00–23:00 and 4 at night, staggered by instance time zone. Checking every minute whether something is due is not requesting sites every minute; access intervals, cooldown after failure and queuing still delay actual execution.

When no searchable subscriptions exist, all are paused or not yet started, it does not run empty against default sites. Restarting does not make up each historical request round during downtime. Time slices are refresh opportunities; pagination and independent music entry points may generate multiple requests and cannot be understood as a fixed 36 HTTP requests.

For specific scheduling and diagnostic fields see the [Automatic Subscription Refresh Guide](https://github.com/jxxghp/MoviePilot/blob/v3/docs/subscription-refresh.md).

# Subscription Search

Active search finds existing inventory, filling refresh gaps. Global `SUBSCRIBE_SEARCH` is off by default and `SUBSCRIBE_SEARCH_INTERVAL` defaults to 24 hours; specific subscriptions can also use their own settings.

Resource lists and RSS have count limits; long refresh intervals or large release volumes may miss candidates. First check gaps and sites, then decide whether to enable active search; do not pressure sites through repeated manual search or overly dense periods.

Manual search and background search have different trigger semantics; which fields the current version can edit follows subscription editing and global settings, no longer understood from old documentation as fixed and uneditable in all versions.

# Pause, Completion and Repeated Downloading

- Pausing prevents subsequent automatic search, queued new subscription search and site recovery; running automatic flows stop at safe boundaries.
- Tasks already sent to the downloader do not automatically pause or delete because a subscription is paused.
- Manually specified subscription search can still do one supplementary search for a paused subscription without temporarily enabling it; to stop that supplementary search, cancel the corresponding batch.
- A temporarily unreachable media library means existence status is unknown; do not directly treat the library as empty; handle media server faults first.
- Completion conditions for regular subscriptions, episode upgrades and complete-set upgrades differ; look at progress and history, not only whether the card remains.

For lifecycle and field semantics see the [main repository subscription guide](https://github.com/jxxghp/MoviePilot/blob/v3/docs/subscribe-lifecycle.md).

# Calendar and Sharing

The subscription calendar shows broadcast and subscription information within the current scope; it does not mean corresponding resources have been released, downloaded or put in the library. For actual downloading see the downloader and history records.

After reusing a shared subscription, recheck media identity, sites, specifications, downloader and directories. Before sharing, remove private information; do not use RSS containing Passkeys or private addresses as public guidance.

# Remote Subscriptions

After a message channel completes connection and obtains authorization, subscriptions can be created through traditional administrator commands or the controlled intelligent assistant. For current V3 approval and account linking see [Users and Security](/en/security); configuring recipients alone does not grant interaction permission.

Music command examples (kept in Chinese):

```text
音乐 订阅 周杰伦 晴天
音乐 洗版 周杰伦 晴天
```

Continue confirming song or album by candidate replies. When the intelligent assistant is enabled, natural language can also be used, but target and permission still need verification.

# What Order to Check When Nothing Downloads

1. Media identity, season/episode scope and subscription status.
2. Inventory and downloaded facts; whether gaps or upgrade targets really exist.
3. Site scope, authentication, index type and most recent access errors.
4. Filter and priority rules, and specific reasons candidates were excluded.
5. Refresh/search activity, site cooldown, task queuing and next plan.
6. Download submission results and real tasks in the downloader.

Related entry points: [Search](/en/search), [Downloading](/en/download), [Media Servers](/en/mediaserver), [Troubleshooting](/en/troubleshooting).
