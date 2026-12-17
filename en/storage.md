---
title: Storage and File Management
description: Connection and usage boundaries for local storage, SMB, Rclone, aggregated storage and cloud drives
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Storage, File Management, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Relationship Between Storage, Directories and Downloaders

**Storage** decides how files are accessed; **directory configuration** decides which files enter which media library and how they are organized; **downloaders** decide where resources are actually stored. The three must correspond but cannot substitute for each other.

Maintain storage and organizing directories in `Settings → Directories`. First confirm storage works in file management, then use it for download or organizing chains.

# Current Built-In Storage

| Type | Prepare before connecting | Check especially |
| --- | --- | --- |
| Local storage | This machine's directory or container mount | Path, running identity, permissions, space and file system |
| SMB | Sharing service, address and account | Share name, directory permissions and network availability |
| Rclone | Reachable Rclone service and remote configuration | Service connection, remote name and path correspondence |
| Alist / AlistGo | Aggregated service and login or authorization information | Actual backend driver read/write, copy and move capability |
| Alibaba Cloud Drive | Account authorization required by the current form | Authorization status, directories and platform limits |
| 115 cloud storage | Account authorization required by the current form | Authorization status, directories and platform limits |

Plugins can add custom storage. Do not infer from its display name that its capability matches some built-in type; configuration fields and usable operations follow the instance's directory settings, file management and plugin documentation.

# Multiple Accounts of the Same Type

Accompanying backend, frontend and App versions support configuring multiple SMB, 115, Alibaba Cloud Drive, Rclone, aggregated storage or custom-type accounts simultaneously; local storage keeps one item. After adding same-type storage, fill in connection and authorization parameters separately; custom names distinguish accounts, for example "Home SMB" and "Backup SMB". Renaming does not change account identity or move real files.

File management, directory source and destination, manual organizing and workflows should all choose a specific account. Even if two accounts have identical paths or remote file counts, they belong to different files; do not judge the operation target only by paths such as `/downloads`. Authorization, refresh and deletion target the selected account; a sibling account's authorization status cannot substitute.

Old configuration keeps connection parameters, extension fields, directories and history. Old clients or unadapted plugins still searching by type such as `smb` match only the first item in configuration order; adjusting order changes which account old requests use next time. New tasks already started with fixed identity continue using the original account; deleting an account does not make it automatically switch to the next item.

Custom storage still depends on the plugin providing actual read/write capability. Plugins not adapted for multiple instances serve only the first item; adding a second item does not mean that plugin supports a second account. For compatibility conventions and limits see the [Multi-Instance Storage Development Guide](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/storage-instances.md).

# Connection Steps

1. In directory settings add the needed storage type, name the account and fill in connection parameters; add and authorize other same-type accounts item by item.
2. After saving, choose that storage in file management and enter the destination directory level by level.
3. Check file names, sizes and directory levels are correct; when writing is needed, verify with a separate test directory.
4. Create directory configuration, choosing source storage, source directory, destination storage and media library directory separately.
5. Preview and organize one sample first, then configure monitoring, workflows or batch tasks.

Successful cloud drive authorization only proves account connection completed; it does not mean all files can be directly downloaded, copied, moved or read by media servers.

# What File Management Can Do

File management browses configured storage and, when permissions and storage capability allow, performs operations such as creating directories, renaming, deleting, downloading, organizing and scraping.

- Entering a full name or keyword in "Filter current directory" on web or App finds all files and directories under the current directory without first clicking "Load more". Filtering supports wildcards such as `*.mkv` and `S01E??.mkv`, and does not search content in subdirectories. Clearing the input restores the original list.
- Web-side sorting only affects loaded items. When many results match, continue loading the next page.
- Files not visible in the list: first check selected storage and current path, avoiding operating in another same-name directory.
- Deleting, moving and renaming affect real files; before large batch operations first confirm the filter scope.
- Recursive directory processing involves subdirectories. First checks should use small, recoverable data.
- Scraping mainly adds content such as metadata, posters and tags; organizing also involves paths and naming; the two are not the same action.

# Cross-Storage Organizing

Cross-storage is affected by source reading, destination writing, file size, network speed and platform API rate limits. Native copying within the same storage service also cannot be directly inferred as local hard links.

When planning organizing across local, cloud drive or SMB:

1. Be clear whether source files need keeping or moving.
2. Confirm the chosen organizing method is actually supported at both ends.
3. Confirm temporary space and destination remaining space are sufficient.
4. Keep organizing history; on failure first check whether the destination has partial results, then decide to retry.

MoviePilot connecting a cloud drive does not mean Emby, Plex or other players automatically gain access to the same cloud drive. Playback still needs the media server to have a path it can read itself or a corresponding connection method.

# Monitoring Choices

Local disks usually support event monitoring. Network shares, cloud drive mounts and aggregated services do not necessarily provide complete file events; choose compatible scanning, downloader monitoring or scheduled workflows by situation.

Directory modification time does not always update with child file changes, so snapshot settings cannot apply the same value to all storage. Current related advanced items include `RCLONE_SNAPSHOT_CHECK_FOLDER_MODTIME`, `OPENLIST_SNAPSHOT_CHECK_FOLDER_MODTIME` and `ALIPAN_SNAPSHOT_CHECK_FOLDER_MODTIME`; for defaults see the [Configuration Item Index](/en/configuration-reference).

# Upgrade and Rollback

Before upgrading, stop and back up a consistent full configuration directory (`CONFIG_DIR`) and database, and keep original version information. First check existing accounts, directories and history, then add new accounts; multi-instance features need accompanying versions, and updating pages alone cannot give an old backend that capability.

Old single-instance versions do not guarantee understanding newly added account IDs and tasks. When downgrading is needed, first stop accepting and executing tasks, handle in-progress organizing, then restore the matching full pre-upgrade backup; do not bulk-change all account IDs to types, and do not restore only a storage list. Database rollback does not undo real file copying, moving or deletion; file results still need checking.

# Common Problems

| Problem | Check first |
| --- | --- |
| Can browse but cannot write | Account permissions, share read-only status, destination space, server-side capability |
| Directory monitoring does not discover new files | File event support, monitoring scope, compatibility mode and scan period |
| Remote download completes but organizing cannot find files | Whether source storage really reads them and downloader mapping is correct |
| Organizing succeeds but player cannot see | Player's own file access, library directories and scan status |
| Operations fail after authorization expires | Re-authorize and save; check old and new task and directory choices |

Continue reading: [Directories and Paths](/en/directories), [File Organizing](/en/reorganize), [Workflows](/en/workflow).
