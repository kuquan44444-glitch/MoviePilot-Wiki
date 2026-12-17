---
title: Music
description: V3 song and album search, subscription, downloading, organizing, lyrics and media library connection
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Music, V3, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Support Scope

V3 connects music into the existing search, subscription, download, organizing and media server flows. Songs or albums can be searched, site resources chosen for downloading, audio files organized, and tags, covers and lyrics added.

MoviePilot provides no independent music player, playlist management or another local music library. Organizing results are handed to Navidrome or another music-supporting media server to scan and play; usable capabilities of each source and service follow the current version.

# Enabling or Disabling Music

Music features are on by default. Maintain the "Music Features" switch in **Settings → Advanced Settings → Media** on the web, corresponding to configuration item `MUSIC_ENABLE`.

After disabling, the web and native Apps supporting this switch hide music discovery, search, subscriptions, music media library and music-related settings. The backend stops music business, background tasks and services, and by default also stops accessing music-only sites; movie/TV features continue. When the media module group in advanced settings has no displayable modules, the whole group title also hides; the music master switch can still re-enable it.

If you only want to pause music business while continuing music site check-in and account status refresh, in the same page after disabling music enable **Keep site access after disabling music**, corresponding to `MUSIC_SITE_ACCESS_ENABLE=true`. This option is off by default, takes effect immediately after saving, and does not enable music search, subscriptions, downloading, organizing or music library sync; it needs a backend supporting this configuration, and old backends do not show the option.

Disabling does not delete existing music subscriptions, directories, media server credentials or other music configuration. After re-enabling, related features restore by original configuration. Apps use the same server-side switch; when an old backend has not issued this item, it stays on by default.

# Preparation Before Starting

1. In directory settings add source and media library directories suitable for music, avoiding mistakenly using movie or TV rules.
2. Confirm music metadata, cover and lyrics sources are reachable in MoviePilot's network.
3. When downloading is needed, confirm sites have music categories or dedicated entry points and maintain valid credentials. Music-only sites need manual adding; CookieCloud does not connect automatically; when music is off, only after keeping site access are connected active music sites maintained, without re-enabling disabled sites.
4. When duplicate checking and playback redirection are needed, connect a music-supporting media server.

You can start from manually organizing existing audio files first, without enabling music subscriptions first.

# Search, Downloading and Subscriptions

On the search page choose the music-related entry point, check whether results are **songs** or **albums**, then look at artist, album, release information and resources. The same name may have different singers, re-recordings, single versions and album versions; do not judge by title alone.

Music subscriptions can set [subscription sites](/en/subscribe) separately, without affecting each other with music search and movie/TV subscriptions. After creating a song or album subscription, check targets and progress on the subscription page; upgrading to a better release also needs rules distinguishing audio quality and a suitable overwrite strategy.

Direct site search resources are candidates, not equivalent to completed music identity matching. Resource type, song scope and album completeness all affect later processing.

# Organizing and Preview

1. In file management choose one audio file or small directory and enter manual organizing.
2. Check recognized artist, song, album, track number and disc number; choose music identity explicitly when needed.
3. If the interface provides a final directory choice, confirm it is this time's music output directory and matches expected destination storage and permissions.
4. Preview destination path and file name first, confirm, then actually execute.
5. Scan in the media server and check album merging, track order and playback.

Current MoviePilot music tag and cover writing protects link sources: when there are actual changes, it first writes an independent copy, then replaces the media library destination; source audio stays unchanged, so the destination may take independent space. When unchanged, the original link is kept. Other software directly rewriting hard link content still affects source files; this protection cannot extend to all external software. For detailed flow see [File Organizing](/en/reorganize).

# Covers, Lyrics and Audio Information

| Item | Related setting or check |
| --- | --- |
| Cover network | `MUSIC_COVER_PROXY` and cover source reachability |
| Same-directory covers | `MUSIC_LOCAL_COVER_ENABLE`, `MUSIC_COVER_FILE_PATTERNS` |
| CUE information | `MUSIC_CUE_ENABLE`; wrong related CUE can affect track-splitting recognition |
| Standard metadata simplification | `MUSIC_METADATA_TO_SIMPLIFIED` |
| Lyrics content simplification | `MUSIC_LYRICS_TO_SIMPLIFIED`, independent of the metadata switch |
| Release priority | `MUSIC_RELEASE_REGION_PRIORITY`, `MUSIC_RELEASE_SCRIPT_PRIORITY` |
| Online lyrics | `LRCLIB_BASE_URL`, `AMLL_BASE_URL` and installed lyrics plugins |

For defaults and explanations see the [Configuration Item Index](/en/configuration-reference). Missing lyrics or covers do not necessarily mean audio recognition failed; check sources and logs separately.

The CUE switch indicates whether related information is read; do not assume from it that all whole-track formats automatically split into independent songs. Follow organizing preview, supported audio formats and actual results.

# Remote Messages

When the intelligent assistant is not enabled, connected and authorized message channels can use music commands, for example (sent verbatim in Chinese):

```text
音乐 搜索 周杰伦 晴天
音乐 下载 周杰伦 晴天
音乐 订阅 周杰伦 晴天
音乐 洗版 周杰伦 晴天
```

Continue choosing songs, albums and resources by numbers or buttons in replies. After enabling the intelligent assistant, natural language can also be used, but downloading and organizing still need to obey account permissions and actual configuration.

# Common Problems

| Symptom | Check direction |
| --- | --- |
| Songs found but no site resources | Site music categories, keywords, credentials and index support |
| Wrong album or artist | Audio tags, file names, source identity, release edition and CUE |
| Album organizing incomplete | Songs contained in resources, supported suffixes, track numbers, recognition and failure records |
| Covers or lyrics not written | Check switches, source network and current file format separately |
| Music library not updated | Destination path, server music library scope, scanning and inventory sync |

Continue reading: [Search](/en/search), [Subscriptions](/en/subscribe), [File Organizing](/en/reorganize), [Media Servers](/en/mediaserver).
