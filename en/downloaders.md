---
title: Connecting Downloaders
description: Downloader connection, default instance, path mapping, automatic organizing and connection troubleshooting
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Downloaders, Connection, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# What Downloaders Are Responsible For

MoviePilot sends resources to the downloader and queries progress; actual network downloading and seeding are completed by the downloader. Current built-in downloader types include **qBittorrent, Transmission, rTorrent**; plugins can extend other types, and actual options follow the instance interface.

Maintain connections in `Settings → Connections → Downloaders`. First connect one instance and verify the whole download, completion and organizing flow, then add multiple downloaders to split traffic.

# Pre-Connection Checks

| Item | How to check |
| --- | --- |
| Downloader remote management interface enabled | Enable Web API or RPC following the downloader's own guide |
| Address reachable by MoviePilot | Choose the address by container network, local network or VPN |
| Correct credentials | Use the downloader interface account, not the MoviePilot login account |
| Download directory persistent | Files remain after the downloader container is recreated |
| Source files readable by MoviePilot | Check in file management; configure storage and mapping first when needed |

On the same Compose network a service name can be used, for example `http://qbittorrent:8080`. When the downloader is deployed on another device, fill in that device's reachable address; do not copy `127.0.0.1` from inside a container verbatim.

# Adding and Testing

1. Choose the correct type, fill in an easily distinguished name and enable.
2. Fill in address and authentication parameters. rTorrent uses its XML-RPC interface configuration; a regular web entry point cannot be used as the qBittorrent API.
3. After saving, test the connection and confirm data such as version, speed, remaining capacity or task list reads normally.
4. Set the default downloader; with multiple instances, check which one manual downloading, subscriptions and workflows actually choose.
5. Fill in mapping according to the path situation, then test a real download task.

Options such as qBittorrent categories and sequential downloading, and Transmission options such as incomplete file naming, are shown by type. Configure only fields the corresponding type supports; "connection succeeded" does not prove save directory and organizing configuration are also correct.

# Save Directory and Path Mapping

MoviePilot's download directory comes from directory configuration and specific business choices; the final path sent to the downloader must match the downloader's view.

- Same machine with both sides mounting `/media`: prefer consistent paths.
- Different paths on the two sides: in the downloader's path mapping fill in **storage path ↔ download path**.
- Remote downloader: first let MoviePilot read files through sharing or remote storage; mapping itself does not transfer files.
- Multiple downloaders: check each one's mapping separately; do not apply A's container path directly to B.

For detailed examples see [Directories and Paths](/en/directories).

# Automatic Organizing After Downloading

After directory configuration chooses downloader monitoring, MoviePilot checks completed tasks and enters the organizing flow. Check together:

- Whether the current task is managed by the expected downloader and its status is completed.
- Whether the task path is within the configured download directory scope.
- Whether files are supported media types and media identity is recognizable.
- Whether organizing method, destination storage, media library directory and overwrite policy match expectations.
- Whether organizing history already has success, failure or pending records.

When the downloader has completed but organizing never happens, first check these conditions, then see [Troubleshooting](/en/troubleshooting). Do not trigger organizing by repeatedly adding the same download task.

# Multiple Instances and Task Management

Use clear names for downloaders with different purposes, for example "Local Download" and "Remote Download". After adding a new instance check the default item, and state the instance used when testing.

Start, pause, delete, verify, move save directory and similar actions really affect the downloader. When deleting, especially distinguish "delete task only" from "also delete files"; do not casually move source files of tasks still seeding. When organizing results need deletion, also check media library files and hard link relationships.

# Common Problems

| Symptom | Check first |
| --- | --- |
| Web page opens but MoviePilot connection fails | Whether the two sides' networks, API path, authentication and HTTPS certificate are consistent |
| Returns unauthorized or forbidden | Downloader account, RPC/Web API permission, source restrictions and reverse proxy |
| Task exists but files are not in the expected location | Downloader's actual save directory, category rules, MoviePilot path conversion |
| Files not found after downloading | Whether both sides really point to the same batch of files and remote sharing is mounted |
| Multiple downloaders and tasks go to another machine | Default instance, subscription/workflow specified items and this download's options |
| Organizing succeeds but seeding cannot continue | Whether moving or rewriting source files was used, or the downloader path became invalid |

Continue reading: [Downloading](/en/download), [File Organizing](/en/reorganize), [Media Servers](/en/mediaserver).
