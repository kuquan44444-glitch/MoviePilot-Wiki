---
title: Project and Feature Map
description: MoviePilot product components, repository responsibilities, data flow and issue reporting destinations
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Project, Guide, Development, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# MoviePilot's Place in the Whole Flow

MoviePilot connects metadata, sites, downloaders, file storage, media servers and notification channels to complete movie/TV and music management. Distinguishing each component's responsibility first makes it easier to locate where configuration or a problem should be fixed.

| Stage | Main input | Output and destination |
| --- | --- | --- |
| Recognition and title selection | Name, media source, ID within source | Determined movie, TV show or music identity |
| Search and subscription | Media target, sites, rules, inventory | Matched and filtered site resources |
| Downloading | Torrent or download link, downloader configuration | Tasks and source files in the downloader |
| Organizing and scraping | Source files, directory strategy, naming and overwrite settings | Media library files, metadata, covers, etc. |
| Scanning and playback | Media server connection and destination directory | Inventory information, display and playback entry points |
| Automation and interaction | Background tasks, workflows, messages, Agent | Combined operations, status and notifications |

Web, iOS, message bots, CLI and MCP are different entry points; core business is still handled by the MoviePilot backend. Client-displayed success should be accepted together with actual downloader results, organizing history and the media server.

# What Each Repository Is Responsible For

| Repository | Responsibility | Boundary not to confuse |
| --- | --- | --- |
| [MoviePilot](https://github.com/jxxghp/MoviePilot) | Backend runtime, subscriptions, search, downloading, organizing, API, Agent and plugin host | Does not maintain Vue business pages or official plugin source |
| [MoviePilot-Frontend](https://github.com/jxxghp/MoviePilot-Frontend) | Vue business interface, settings, plugin UI, module federation and container adaptation | Does not copy backend authentication and business rules |
| [MoviePilot-App](https://github.com/jxxghp/MoviePilot-App) | iOS native navigation, WKWebView, connection, notifications and system widgets | Business pages continue reusing the frontend and cannot replace backend services |
| [MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins) | Official plugin source, market index, icons, plugin documentation and releases | Plugin running and permissions are still handled by the main program |
| [MoviePilot-Build](https://github.com/jxxghp/MoviePilot-Build) | Generates resources from site source, authentication configuration and version files | Not the backend users install daily |
| [MoviePilot-Resources](https://github.com/jxxghp/MoviePilot-Resources) | Publishes site indexes and authentication resources consumed at runtime | Resource generation logic is in the Build repository |
| [MoviePilot-Rust](https://github.com/jxxghp/MoviePilot-Rust) | Performance acceleration extensions such as parsing, filtering and wheel releases | Used by the main program through the `moviepilot-rust` dependency; not an independent business service |
| [MoviePilot-Server](https://github.com/jxxghp/MoviePilot-Server) | Optional sharing, statistics, public capabilities and App message relay | Different from the user's own MoviePilot backend and database configuration |
| [MoviePilot-OCR](https://github.com/jxxghp/MoviePilot-OCR) | HTTP service recognizing site verification codes | Not responsible for site login status or user authentication qualifications |
| [MoviePilot-Web](https://github.com/jxxghp/MoviePilot-Web) | Official website introduction and display | Not the product management interface source |
| [MoviePilot-Wiki](https://github.com/jxxghp/MoviePilot-Wiki) | Installation, configuration, use, operations and development guidance | Does not replace each source repository's full development contract |

# Why Versions Are Not Necessarily Identical

- Backend releases declare the accompanying frontend version; default installation and CLI stable updates follow that declaration.
- The App, plugins, site authentication resources, site indexes and Rust package each have their own versions and are not required to match the backend number exactly.
- V3 resources install from `resources.v3/` to the backend `app/application/site/`; V2 files cannot be copied and mixed.
- Plugins have generation indexes and main-program version ranges; "visible in the market" does not mean some old copy fits the current contract.

For compatibility problems, record the combination of **backend, frontend, resources, related plugin or App**, not just "latest version". For version switching see [Upgrading](/en/upgrade).

# Where to Report Issues

| Problem | Preferred destination | Recommended attachments |
| --- | --- | --- |
| Subscriptions, recognition, download scheduling, organizing and main-program API | Main program repository | Backend version, desensitized logs, minimal reproduction |
| Page interaction, settings display, web and PWA | Frontend repository | Backend/frontend versions, browser, width and screenshots |
| Native connection, navigation, signing or widgets | App repository | App/iOS versions, signing method, compatible frontend |
| A specific plugin's behavior | Plugin author's repository | Plugin version, main program version and that plugin's logs |
| A specific site's adaptation | Main program or resources related maintenance entry point | Site type, resource version and compliant desensitized samples |
| OCR itself or private message center faults | OCR or Server repository | Corresponding service version, call status and logs |
| Wiki outdated, missing or wrong links | Wiki repository | Page address, wrong content and basis in current behavior |

When unsure, first distinguish the failing stage following [Troubleshooting](/en/troubleshooting), then choose the repository. For development entry points see [Development Introduction](/en/development).
