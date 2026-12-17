---
title: Quick Start
description: From first deployment to a movie automatically downloaded into the library
published: 1
date: 2026-12-17T10:00:00.000Z
tags: Introduction, V3, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# First, decide what you need to accomplish

MoviePilot handles recognition, search, subscriptions, download orchestration and file organizing; the downloader fetches files, and the media server scans, displays and plays them. For first use, run the whole flow with one known movie or one TV episode, confirm the paths are correct, then expand the scope.

| Scenario | Minimum preparation |
| --- | --- |
| Only organize existing files | MoviePilot, accessible source and library directories, working network for metadata |
| Search and download site resources | Additionally a working site, user authentication and a downloader |
| Automatically follow new episodes and avoid duplicate downloads | Additionally connect a media server, check the library and subscription rules |
| Use AI, cloud drives or remote notifications | Add these as needed after the basic flow runs stably, and verify each part separately |

# 1. Install and initialize

1. Read [Environment Preparation](/en/ready) and confirm the device running MoviePilot can reach metadata, sites and release resources.
2. New users should prefer the V3 single-container Compose example in the [Installation Guide](/en/install); without Docker, see [Local CLI](/en/cli). SQLite and the built-in cache are enough to start; there is no need to set up PostgreSQL or Redis first.
3. Open `http://server-address:3000`. On first initialization, the V3 web UI creates the administrator username, password and API Key, then you log in. Do not follow old V1/V2 screenshots looking for a random administrator password in the logs.
4. If accessing via a domain, HTTPS or a phone, check the [access entry](/en/reverse-proxy) first, then enable address-dependent features such as notification callbacks and passkeys.

> Upgrades keep using the original configuration directory. Do not create a new empty `/config` for an upgrade and then think data is lost, and do not let two MoviePilot instances write to the same database at once.
{.is-warning}

# 2. Sort out the directories first

An easy-to-troubleshoot example on a single disk:

```text
/media/
├── downloads/     Downloader saves files here
└── library/       Files after MoviePilot organizes them
    ├── movies/
    └── tv/
```

- Both MoviePilot and the downloader map the same host directory to `/media`.
- In `Settings → Directories`, point the download directory and library directory to the actual paths above, and choose the media type, organizing method and monitoring method.
- When seeding needs to continue, prefer hard links or copying; moving changes the source file location.
- Hard links require the same file system and a shared mount root in the containers. Across machines or cloud drives, evaluate copying first.

For complete examples covering the same machine, remote downloaders and differing paths, see [Directories and Paths](/en/directories).

# 3. Connect the downloader and media server

1. In `Settings → Connection → Downloader`, add a downloader, enable it, select it as default, and test the connection.
2. Fill in the download address as **an address reachable from the environment running MoviePilot**. `localhost` inside a container refers to that container itself, not the host or another container.
3. Check the downloader's save path; if paths do not match, configure mapping as described in [Downloader Connection](/en/downloaders). Mapping only converts paths; it does not transfer remote files to this machine.
4. In the connection settings, add a media server, select the libraries to sync, and confirm the libraries can be read. The library folders in the media server must see the organizing destination.

If you only organize files, you can skip the downloader for now; without a media server you can first verify files are written to disk, but that does not confirm library deduplication and playback.

# 4. Complete site authentication and maintain credentials

In the avatar menu under `User Authentication`, choose a currently supported authentication site and fill in the parameters as instructed. The range of usable authentication sites follows the current resources and UI.

Then in site management, add the sites used for search and subscriptions, maintain the Cookie, API Key or other parameters each site needs, and test connectivity. **User authentication passing** and **a given site being searchable and downloadable** are two different checks; one succeeding does not mean the other is configured.

For syncing Cookies from the browser, see [Sites](/en/site). Do not paste Cookies, Passkeys or full download links into public feedback.

# 5. Manually complete one library import

1. Search for the target in media search and confirm the year, type, source and season/episode.
2. Open resource search, pick a resource with a suitable size and clear identity, and start the download.
3. In the downloader, confirm the task was really created and the save path is correct, then wait for the download to finish.
4. Check MoviePilot's organizing history. When needed, use manual organizing and preview in file management to verify the destination directory, naming and overwrite policy first.
5. Confirm the destination file in the file system, then confirm the media server has scanned it and the corresponding entry appears.

These five steps verify different stages. "Download submitted successfully" is not download complete, "organizing queued" is not imported into the library, and "organizing succeeded" does not mean the media server has finished scanning.

# 6. Then enable automation

| Desired effect | Configure next | How to confirm |
| --- | --- | --- |
| Organize after download completes | Directory downloader monitoring, or suitable directory monitoring | A successful organizing record appears after a download completes |
| Continuously follow new episodes and fill missing ones | [Subscriptions](/en/subscribe) and filter rules | Check subscription progress, refresh activity and download records |
| Split directories by movies, TV and music | [Automatic Classification](/en/classification) | Preview classification and check the destination directory |
| Receive messages after download and library import | [Notifications](/en/notification) | Both test messages and real business messages are received |
| Run multiple actions in order | [Workflow](/en/workflow) | Manually run a small-scope workflow first |
| Manage from a phone and home-screen info | [iOS and PWA](/en/mobile) | Verify real-device connection, permissions and notifications separately |

# First-time acceptance checklist

- The configuration directory, media files and downloader data all have persistent storage locations.
- After a restart you can still log in, and directory, site and connection settings remain.
- Media identity, year and season/episode are recognized correctly.
- The paths the downloader and MoviePilot use for the same file correspond to each other.
- The organizing method fits seeding needs, without mistakenly using move or overwrite.
- At least one [backup and database check](/en/backup) has been done.

When problems occur, check by failing stage starting from [Troubleshooting](/en/troubleshooting), keep logs and records first, then adjust configuration.
