---
title: Downloading
description: Download directories and manual downloading
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Downloading, English
editor: markdown
dateCreated: 2024-05-30T09:48:22.298Z
---

# Download Directory

Add download directory configuration in `Settings`. If you deploy with Docker, the host directory corresponding to the download directory must be mapped into the container; otherwise downloaded files are stored inside the container and can cause container problems.

The download path should match the downloader's actual view; on the same machine, prefer consistent paths, and convert inconsistent paths or remote downloaders through path mapping. Mapping does not mount or transfer files; for full examples see [Directories and Paths](/en/directories) and [Connecting Downloaders](/en/downloaders).

See also the chapter on multiple directories and categories in [Advanced](/en/advanced).

# Manual Downloading
- In the V3 download dialog you can choose an available downloader and a configured save directory; defaults are decided by the business context and directory configuration.
- Advanced options can match media type, source and ID within the source; do not mix numeric IDs from different sources. Music also needs song versus album distinguished.
- When directory candidates are insufficient or none matches the scope, fix the directory settings first; do not fill in a path the downloader cannot access just to submit successfully.
- After submitting, first check the task and path in the downloader, then the organizing history after completion; an accepted request does not mean downloaded or in the library.

## V3 Music Downloading

V3 music downloading reuses the existing downloader and download task flow: in music search results, choose a site resource and submit the download; after downloading, the file organizing flow recognizes the audio and organizes it by the music directory rules.

Music downloading does not create a built-in MoviePilot music library. First configure the music destination directory in `Settings -> Directories`, and confirm the downloader path is consistent with MoviePilot's directory mapping; organized files are scanned and played by an external media server.


# Remote Downloading

After a message channel is connected and the corresponding channel authorization is obtained, you can search and download through a messaging client or a controlled intelligent assistant. For the current V3 boundaries of requests, approval, regular members and administrators, see [Users and Security](/en/security). When the intelligent assistant is not enabled, you can also use the following formats to start music interaction (commands kept in Chinese):

- `音乐 搜索 周杰伦 晴天` (music search Jay Chou Sunny Day) or `搜歌 周杰伦 晴天` (search song): after choosing a single track or album, find the corresponding site resources.
- `音乐 下载 周杰伦 晴天` (music download): even if the music is already in the media library, you can choose a music result and continue finding resources.

Music candidates state whether they are a single track or an album, the artist and album information; reply with the number as prompted, or use the buttons provided by the channel to continue choosing.

V1 uses the maintenance variable `AUTO_DOWNLOAD_USER` to set whether remote search automatically picks the best download or sends a resource list for the user to choose; V2 can adjust this directly in the interface settings.

If the intelligent assistant is also enabled, these message entry points can continue to carry the assistant's remote interaction capabilities, for example sending text, images, files or voice messages to analyze problems further. See [Notifications](/en/notification) and [Intelligent Assistant](/en/agent).

# Adjusting Download Tasks

V3 task settings provide options such as labels, Tracker, save path, category and speed limits according to downloader capability; different downloaders support different items. After changing, check each item's result and the downloader's actual state. Moving the save path involves real files; before acting, confirm seeding and organizing dependencies; when deleting, distinguish deleting only the task from also deleting files.

For download failures, first check site download permission, the download link, downloader connection, directory and disk space; do not resubmit repeatedly to hide the failure. See [Troubleshooting](/en/troubleshooting).
