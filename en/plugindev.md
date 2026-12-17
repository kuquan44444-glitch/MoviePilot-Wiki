---
title: Plugin Development
description: Developing plugins to add features to MoviePilot
published: 1
date: 2026-12-17T11:20:00.000Z
tags: English
editor: markdown
dateCreated: 2024-05-30T09:48:59.557Z
---

# Plugin Development

The current plugin development target of MoviePilot is V3. The full development contract is maintained uniformly in the `MoviePilot-Plugins` repository; the Wiki only provides entry points and does not copy catalogs, interfaces or mapping lists, avoiding inconsistent content across documents.

> For your first plugin, start from the [MoviePilot Plugin Development Guide (V3)](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Plugin_Development.md) in the plugin repository. That guide covers the development environment, directories, minimal skeleton, lifecycle, stable SDK, pages, events, API, services, testing and release.
{.is-success}

## Topic Documents

- Migrating existing V2 plugins, legacy import compatibility, media identity or inventory data:
  [Migrating V2 Plugins to V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md)
- Plugin backend API, Python HTTP calls or Vue remote components:
  [Plugin API Topics](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_API_Response_Adaptation.md)
- Multi-instance storage, legacy first-item compatibility, version capability declarations, file events and selectors:
  [Multi-Instance Storage Development](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/storage-instances.md)
- Directories, index, versions, CI and Release of the official plugin repository:
  [Repository and Release Guide](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Repository_Guide.md)
- Specific capabilities such as messages, scheduled services, cache, workflows, Agent and storage:
  [Plugin FAQ](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/FAQ.md)
- Vue module federation remote components and the frontend host SDK:
  [Module Federation Guide](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/module-federation-guide.md), [Plugin Frontend SDK](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/plugin-frontend-sdk.md)
- Mobile app plugin containers, minimized floating capsules, three-platform screen widgets (preset forms and declared custom layouts) and native device capabilities:
  [App Plugin Development Guide](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-development-guide.md), [Backend Widget Protocol](https://github.com/jxxghp/MoviePilot/blob/v3/docs/widgets.md)
- Vue plugin native background audio, real-time spectrum analysis and status bar / lock screen / now-playing widget linkage:
  [App Native Audio and Status Bar Playback Control Guide](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-audio-and-status-bar-guide.md)

Legacy registered imports such as `app.core.*`, `app.helper.*` and `app.utils.*` remain compatible in V3; Debug mode suggests the stable SDK migration path. Do not copy host implementation just to remove warnings; follow the migration topics.

Plugins depend only on the public SDK, Host SPI and the `get_api()` registration contract. The host-internal API / Application / Runtime / Adapter split does not require plugins to keep multiple exports; migrated legacy paths are mapped precisely by the host compatibility layer. Plugin dynamic APIs are not required to use the host response envelope `{success, message, data}`; when the public Vue remote component `pluginApi` meets a non-standard `Response` structure, it passes it through unchanged to the plugin caller.

## Releasing Plugins

Third-party plugin repositories are recommended to fork [MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins), keep the V3 directory structure and index, and provide them to users through `PLUGIN_MARKET`; you can also submit a PR to the official plugin repository.

Before release, you must complete version consistency checks, related tests and real V3 host loading verification following the full development guide and repository guide.
