---
title: Directories and Paths
description: Download directories, organizing destinations, container mounts, remote path mapping and hard links
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Directories, Downloading, Organizing, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# First Distinguish Three Kinds of Paths

| Path | Who uses it | Use |
| --- | --- | --- |
| Host path | NAS, Linux, macOS file system | Real storage location, for example `/mnt/media` |
| Downloader path | qBittorrent, Transmission, rTorrent | Task save location, for example `/downloads` |
| MoviePilot storage path | MoviePilot container or local process | Reading source files and writing the media library, for example `/media/downloads` |

Container mapping `host directory:container directory` decides what the process sees. Local paths in MoviePilot settings should be filled in from **inside MoviePilot's view**; paths the downloader actually receives must match the downloader's view. When the two sides differ, downloader path mapping can establish the correspondence.

# Recommended Same-Machine Mounting

Suppose the host's real directories are:

```text
/mnt/media/downloads
/mnt/media/library/movies
/mnt/media/library/tv
```

Mount the same common root directory into both MoviePilot and the downloader:

```yaml
# Add separately to the MoviePilot and downloader service configuration
volumes:
  - /mnt/media:/media
```

Both sides use `/media/downloads` as the download location, and MoviePilot's media library destinations use `/media/library/movies` and `/media/library/tv`. This configuration usually needs no additional path mapping.

> A common directory is only a path-layer condition. Hard links also require source files and destination directory on the same file system and the running user to have permission; different disks, storage pools, sharing protocols or mount points cannot be solved just by rewriting paths.
{.is-warning}

# Mapping When Paths Are Inconsistent

Suppose the same file is `/downloads/Example.mkv` in the downloader and `/media/downloads/Example.mkv` in MoviePilot:

| Field in downloader configuration | Value |
| --- | --- |
| Storage path | `/media/downloads` |
| Download path | `/downloads` |

Fill this in `Settings → Connections → Downloaders → Path Mapping`. MoviePilot converts between storage paths and downloader paths through it; prefixes and suffixes should point to the same batch of files.

When testing, choose a real completed file: the path returned by the downloader after conversion must find that file in MoviePilot file management, not just an empty directory with the same name. Multiple mappings should each cover a clear directory scope, avoiding mutual conflicts.

# Remote Downloaders

When the downloader is not on the same machine as MoviePilot, MoviePilot must also be able to access its files:

1. Provide shared storage between the two devices, or configure remote storage supported by MoviePilot.
2. In MoviePilot verify the source directory can be listed and files read.
3. Then configure mapping for the downloader from source storage to the download save path.
4. Use a small file to verify organizing into the media library, confirming actual transfer method, time cost and permissions.

Path mapping does not mount shares, sync files, or give two machines cross-machine hard link capability. For network read/write scenarios see [Storage and File Management](/en/storage).

# How to Choose Directory Configuration

Directory configuration can include download directory, media type, fixed category, monitoring method, organizing method, overwrite mode, media library storage and media library directory together.

When using multiple accounts of the same type, source storage and media library storage each choose a specific account, then use the directory selector to locate paths. The same path does not mean the same account; between different instances hard links or soft links cannot be used, nor can it be handled as same-disk moving. Type references in old directories continue pointing to the first instance; when editing configuration the selected account identity is kept. Before re-organizing storage, check old directories, clients and plugins depending on the first item.

Instance IDs are maintained by the system; do not manually replace them with display names or rewrite in bulk by type. Keep existing downloader path mapping, adjusting only when the actual download location changes.

- Multiple directories matching conditions are processed by priority, smaller values first; put clear-scope rules before general fallback rules.
- When movies, TV shows and music are configured separately, first check media type consistency with recognition results.
- Fixed categories reference categories in the current [automatic classification policy](/en/classification); when invalid or mismatch hints appear, choose a valid category again and save.
- "Classify by type" and "Classify by category" add corresponding paths under the root directory. Do not add the same level repeatedly in the root path and subdirectory switches.
- Downloader "categories/labels" are for download task management, not equal to MoviePilot media categories.

Before complex configuration, first set up one working directory each for movies and TV shows, then gradually split anime, different storage and music directories.

# Choosing an Organizing Method

| Method | Source files | Capacity and conditions | Suitable scenarios |
| --- | --- | --- | --- |
| Move | Leaves original location after success | Not suitable for tasks still depending on the original path for seeding | No need to keep source files |
| Copy | Kept | Usually takes another copy of file capacity | Cross-disk, cross-device, or keeping independence |
| Hard link | Kept | Same file system; shares the same file content | Keeping download location to continue seeding |
| Soft link | Kept | Destination references the source path; the player must also resolve it | Scenarios where paths and lifecycle are clearly understood |
| Reflink | Kept | Needs actual file system and storage support | Local storage wanting copy-on-write |

The two names of a hard link point to the same content; directly rewriting one file's content affects the other; deleting one name does not automatically delete the other. Do not understand hard links as two independent backup copies.

# Monitoring and Permissions

- Downloader monitoring suits "organize after downloading"; directory monitoring suits source changes such as external copying or manual placement.
- Local event monitoring depends on file system events. When SMB, NFS or cloud drive mount events are incomplete, then evaluate compatibility mode, noting scan load.
- `PUID`, `PGID`, shared directory permissions and NAS ACLs can all affect reading and writing. Check under MoviePilot's running identity; do not use the host administrator being able to open files as the only basis.
- Avoid repeated monitoring on nested directories, and avoid treating organizing destinations as new sources processed repeatedly.

# How to Accept

Find a sample in file management, enter manual organizing, and first look at source path, destination path, media identity and file name in the preview. After confirming actual organizing, check source files, destination files, organizing history and media server scanning separately.

Preview verification is a plan; permission changes, network faults, disk capacity or same-name destinations can all affect actual execution. For the full guide see [File Organizing](/en/reorganize).
