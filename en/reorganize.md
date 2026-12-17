---
title: File Organizing
description: Media library directories and file organizing methods
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Organizing, English
editor: markdown
dateCreated: 2024-05-30T09:49:35.138Z
---

# Automatic Organizing {.tabset}

## V3

In `Settings → Directories`, choose source and destination, monitoring method, organizing method, overwrite mode and rename/scrape switches. Downloader monitoring is for organizing after completion; directory monitoring is for file changes; SMB, NFS or cloud drive event support and scan load should be evaluated separately.

First confirm container mapping following [Directories and Paths](/en/directories), then use a small sample in file management for manual preview. Check media identity, season/episode, source files, destination paths and overwrite results before submitting; organizing queue acceptance does not mean completed — finally follow organizing history and real files.

- Files completed in the downloader but not organized: check path conversion, directory scope, monitoring choices and failure records.
- Wrong recognition or episode numbers: first specify correct identity and preview again; do not use repeated automatic retries instead of fixing.
- Need splitting directories by genre: maintain the current [automatic classification strategy](/en/classification), then check directory genre and subdirectory switches.
- Need continued seeding: check move, link, copy and destination writing strategies, protecting source files.

## V3 Multi-Account Organizing

Source and destination choose accounts separately, supporting different instances of the same type. Cross-account copying and moving follow both ends' capabilities and transit conditions; same service type does not allow same-disk moving or linking. Same-path files should be checked by account name separately; batch selection and deletion also distinguish by account plus path.

New organizing tasks fix source and destination identity when accepted; storage renaming or reordering does not convert started tasks. Old type references continue compatible by the first instance; existing history and frozen tasks are not bulk-rewritten on upgrade. When the original account is deleted or unusable, first restore configuration or check failure records; do not directly point tasks to another account. Whether organizing completed still follows history, receipts and real file results.

## V3 Music Organizing

V3 treats music as a media type parallel to movies and TV shows. After downloading completes, the system reads audio tags and actual audio parameters, combines torrent names, file names, directories and media information saved when downloading, and organizes into destination directories by music rename format.

Recognition status and per-album correction features below need accompanying V3 backend and frontend. When an old backend only returns path preview, updating the frontend does not automatically add recognition basis or enable album correction.

### Tagged and Untagged Resources

- **Complete reliable tags**: necessary information such as song name and artist is complete without clear conflicts, and organizing can follow tags directly; whole-album organizing also checks album information and song scope. Temporarily unavailable online services do not mean this resource type necessarily cannot organize. MusicBrainz IDs in tags themselves do not mean online confirmation.
- **Missing or incomplete tags**: combine torrent main/subtitles, album directories, audio file names, disc numbers, track order, track counts and duration to find matches. Tags in the same album can help complete album information, but do not use the whole package title as each song's name.
- **Multiple nearby editions or conflicting evidence**: candidates, album editions or local files need checking. Do not assign remaining songs into tracklists in order based only on file sorting.

Try to keep PT resources' original album directories, disc directories such as `CD1`/`CD2` and torrent names. Flattening multiple albums into one directory first, deleting edition information, or keeping only file names such as `01.flac` reduces usable recognition basis. Online completion depends on enabled data sources and their coverage; fingerprint recognition is also supporting evidence and does not guarantee every release edition has a corresponding record.

### Directories and Multi-Disc Resources

The default naming structure is:

```text
Album Artist/Album (Year)/Track - Song.Extension
Album Artist/Album (Year)/Disc DiscNumber/Track - Song.Extension  # Known multi-disc albums
```

In `Settings -> Directories -> Music Rename Format`, Jinja2 format can adjust directories and file names; common fields include `artist`, `album_artist`, `album`, `title`, `track`, `disc`, `disc_number`, `total_discs`, `year` and `fileExt`. By default album artist is used first, falling back to song artist; disc directories are added only when total discs exceed 1. Upgrading does not replace your saved custom templates; add disc numbers yourself when needed, avoiding same-track-number songs from different discs clashing in name.

- **VA / compilations / OST**: keep each song's artist credit; album storage uses whole-album evidence such as album artist, without requiring all songs to belong to the same singer.
- **Singer complete collections**: when choosing a complete-collection directory to organize, use `Music -> Artist Collection` and check results by album subdirectories; do not manually specify the whole collection as one album.
- **Whole-track audio and CUE**: read valid CUE album and logical song information, keep whole-track audio and corresponding indexes, without automatically cutting tracks. When CUE references conflict or audio is unreadable, fix source resources first.
- **Compressed packages and disc images such as SACD**: no automatic decompression, conversion or track cutting; prepare readable audio with corresponding tools first.
- **Remote storage**: when audio cannot be read directly, only file-name information is clearly shown and cannot be treated as tags read. Current per-song checking against specific releases needs locally readable audio; related correction entry points disable.

MoviePilot builds no independent music media library and does not handle playlist or artist library sync. After organizing completes, configured media servers scan destination directories; the iOS App can search and play media-server-indexed audio, and the web uses the media server's own player.

### Relationship Between Organizing, Scraping and Seeding Preservation

Music organizing handles matching CUE and `.lrc`, `.txt` and `.lyricsfile.yaml` in the same directory with the same base name as audio tracks. After enabling music scraping, destination file tags and covers can be written, and by the "quality upgrade" strategy embedded lyrics are read, online sources queried and sidecar lyrics generated; existing synced lyrics are not downgrade-overwritten by plain text.

> New music tag/cover writing protects linked source audio: when destinations are hard links or soft links, modifications complete first in an independent copy, then replace the media library destination entry on success. Source file content in download directories stays unchanged; after actual writing occurs, media library files take independent space. With no tag or cover changes, original links are kept. Copy failure, insufficient space or write failure keeps original links and reports errors. This protection targets MoviePilot's music writing flow; other software directly modifying hard link content still affects seeding files.
{.is-info}

While still seeding, prefer suitable link or copy methods; `Move` changes source file locations. To organize only file names and directories, `Scrape metadata` can be turned off.

### Recognition Basis Preview and Edition Correction

1. In `File Management`, choose an album directory or audio files and open organizing; re-organizing can also be entered from failed organizing history. Click `Preview` and first check destination paths and each file group.
2. Look at recognition status and file results separately. `Local tags` and `CUE information` mean local evidence used; `Online match` means online identity verified; `Manual selection` means specified identity used. `Existing media information` is not equivalent to online confirmation. Even with usable recognition information, destination categories, overwrite strategy or file operation failure can prevent library entry, so also look at per-item errors.
3. For albums with `Candidates awaiting confirmation`, `Conflicting information` or wrong editions, click that group's `Correct album / edition`. Choose a music data source, search albums, and check artist and tracklist.
4. With MusicBrainz, in `Specific release edition` check date, region, medium and track count. When the list lacks the target edition, expand `Can't find the needed release?`, paste the specific **Release UUID** and read songs. Release, Release Group and Recording are different identities and cannot substitute for each other; unreadable releases or releases not belonging to that album cannot be applied.
5. Click `Apply and preview again` and check per-song alignment and destination paths. After confirming, `Organize now` or `Add to organizing queue`; queueing means the request was received, and actual results follow queue and organizing history.

Correction only processes that group's previewed source files, keeping accompanying files together. After saving correction, this execution scope is fixed to files in the preview, without rescanning parent directories and bringing in newly added albums later. Changing global options or source file selection invalidates correction, needing preview and checking again; collapsing the preview table does not lose choices. When files still have not passed preview, complete handling first, then execute.

| Preview hint | Recommended handling |
| --- | --- |
| No match found / Candidates awaiting confirmation | Keep complete album scope and edition information, check tags, track order and track count, manually choose album and release when needed |
| Conflicting information | Check whether tags, torrent or directory names point to another album, and whether songs from other releases are mixed in |
| Recognition service temporarily unavailable / This query quota used up | Check source connectivity and retry later; this does not mean resources are permanently unrecognizable, and bulk repeated submission is not needed |
| Audio unreadable | Confirm downloading completed, file content matches extension, files are undamaged, and MoviePilot has read permission |
| File-name information only / This group temporarily cannot be corrected | Check remote storage or preview scope; download locally and preview again when needed; old services may also lack complete file scope |
| Organizing temporarily unsupported | First decompress or convert to supported audio resources, then choose files again |


## V2

MoviePilot V2 supports, by directory settings, whether organizing happens through downloader monitoring or directory monitoring, with built-in directory monitoring and no third-party plugin installation needed.
- Downloader monitoring automatic organizing interval is `5 minutes`; all downloaders enabled in settings with corresponding directories set organize automatically.
- Directory monitoring is real-time. Avoid directory monitoring with cloud drive directories, which easily triggers large API requests leading to rate limiting.

## V1

### Downloader Monitoring
MoviePilot V1 organizes downloaded files automatically through **monitoring download task status in downloaders**; enable automatic organizing through the `Automatically organize downloaded files` switch in `Settings -> Connections -> Downloaders`.
- **Automatic organizing scheduled check interval is `5 minutes`**.
- With multiple downloaders enabled, **by default only the 1st downloader's download tasks are monitored for organizing**.
- If `Downloader torrent label` is set, only download tasks in downloaders with the corresponding label organize automatically.

### Directory Monitoring
For download tasks not added by MoviePilot, plugins such as `Directory Monitor` in the plugin market implement automatic monitoring and organizing; this plugin type organizes automatically by monitoring file changes. **Note to refer to the operating system chapter in [Environment Preparation](/en/ready) to adjust file system parameters, and enable the downloader's `Add extension to incomplete files` option, avoiding files still downloading being moved automatically.**

> Content downloaded through MoviePilot is recommended to prefer built-in **automatic downloaded file organizing** for automatic organizing; directory-monitoring-based organizing is only plugin-provided functionality, not the recommended organizing method.
{.is-warning}


# File Organizing Methods

Decide which file organizing method to use comprehensively by disk structure, space size, seeding preservation needs, etc., adjusting in `Settings -> Directories -> Organizing Mode`.

- **Hard link**: one file generates multiple file entries but takes only one copy of storage space, released only when all entries are deleted; file names after hard linking can be changed without affecting original file seeding (file content cannot be changed); **requires the same disk/storage space/mapped path to hard link.**
- **Soft link**: similar to a shortcut; after original files are deleted soft links become invalid; original file paths when using soft links need consistency with original file paths when soft links were generated, otherwise unusable — in Docker environments, directory paths before and after mapping need consistency.
- **Copy**: copies a duplicate, taking another copy of space.
- **Move**: moves file storage location and affects original file seeding.
- **Rclone copy**: uses Rclone to copy local files to cloud drives; rclone configuration directories need manual mapping into the container (`/moviepilot/.config/rclone`) or rclone configuration completed in the container with `rclone config`; the cloud drive configuration name must be: `MP`; transfer optimization parameters can be passed through Docker environment variables, refer to: https://rclone.org/docs/#environment-variables .
- **Rclone move**: uses Rclone to move local files to cloud drives, otherwise consistent with Rclone copy.


# File Overwrite Methods

Adjust in `Settings -> Directories -> Organizing Mode` the corresponding handling strategy when same-name files (same suffix too) already exist in the media library:

- `Never overwrite`: when same-name files exist in the media library, organizing interrupts and an organizing error record is generated in history.
- `Overwrite by size`: when downloaded files are larger than existing media library files, existing files are overwritten; otherwise organizing interrupts and an organizing error record is generated in history.
- `Always overwrite`: directly overwrite same-name media library files with downloaded files.
- `Keep only latest version`: for the same movie or TV episode, **delete other-version files in the media library (including inconsistent file names)**, keeping only the latest downloaded and organized version.

# Manual File Organizing

- When automatic file organizing fails, failure records are generated and can be manually organized in `History Records`.
- Through `File Management`, browse the file system and manually organize whole directories or specific files.
- When organizing a whole music album, directly click organize on the album directory in `File Management`, or enter multi-select mode and check that directory; after choosing type `Music`, the `Album` entity is used by default, and single audio files use the `Single` entity by default.

For simultaneously organizing many similar files (for example a TV show with many episodes), refer to the batch manual organizing chapter in [Advanced](/en/advanced).

# Re-organizing in History Records

Single records in `History Records -> Organizing History` currently usually have two re-handling methods:

- `Re-organize`
  - Suitable when you already know correct media information, destination directories or storage locations
  - Essentially manual correction then organizing again
- `Intelligent Assistant Organizing`
  - Suitable when failure causes are complex and need context-based re-judgment
  - Calls the intelligent assistant and system tools to re-analyze that organizing record

## Intelligent Assistant Organizing

Usage prerequisites:

- Intelligent assistant correctly configured
- `AI_AGENT_ENABLE` enabled

Execution characteristics:

- Starts tasks targeting single organizing records
- Processing progress shown through real-time scrolling text
- History record list refreshes automatically after completion
- If the intelligent assistant is not enabled, this entry point is disabled

> `Intelligent Assistant Organizing` is an independent backend interface, not simple packaging of the traditional `/redo` command.
{.is-success}

## /redo Command

Users familiar with command-style problem handling can still use through message channels:

```text
/redo [id]
/redo [id] [media_source]|[media_id]|[type]
```

Suitable for:

- You already know the correct media source and that source's original ID
- Wanting to directly specify movie / TV type
- Needing to quickly handle single failure records in remote message channels

If unsure how to correct, prefer trying `Intelligent Assistant Organizing`, usually less work.
