---
title: Development Introduction
description: Development documentation entry points for backend, frontend, plugins, resources, Rust, App and peripheral services
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Development, Contribution, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# First Determine Where Changes Land

First see the [Project and Feature Map](/en/projects), then read the target repository's `AGENTS.md`, README and related development documentation. The Wiki provides introduction and contract entry points and does not copy full constantly changing interface lists.

Do not develop and test directly on a production instance. Specify an independent configuration directory for development data, use the corresponding project's virtual environment or package manager, and accept external site write operations, real downloaders and media files separately.

# Backend

Current V3 runtime depends on **Python 3.14+, uv 0.12.5+**, with dependency declarations and locks in `pyproject.toml` and `uv.lock`. Independent development environment checks usually run from the repository root:

```shell
uv sync --locked
```

When shared runtime and isolated test environments already exist, first choose by workspace conventions; do not overwrite a running environment. Tests must use a temporary `CONFIG_DIR`; do not read production `app.env` or databases.

| Document | Use |
| --- | --- |
| [Development Environment](https://github.com/jxxghp/MoviePilot/blob/v3/docs/development-setup.md) | Dependency locks, platforms and shared environments |
| [Architecture Overview](https://github.com/jxxghp/MoviePilot/blob/v3/docs/architecture-overview.md) | Layering, data flow and lifecycle |
| [Rules Entry Point](https://github.com/jxxghp/MoviePilot/blob/v3/docs/rules/README.md) | Coding, naming, comments, interfaces, persistence and collaboration |
| [Testing Notes](https://github.com/jxxghp/MoviePilot/blob/v3/docs/testing.md) | Isolation, execution scope and CI evidence |
| [CLI](https://github.com/jxxghp/MoviePilot/blob/v3/docs/cli.md) | Installation, running, diagnostics and management commands |

The main program is layered by responsibilities such as `foundation`, `domain`, `application`, `runtime` and `adapters`. `app.core`, `app.helper` and `app.utils` are registered legacy plugin compatibility entry points; the main program should not rebuild entity directories there or keep adding old-path dependencies.

# Frontend

The frontend is a Vue 3, Vuetify 3, TypeScript and Vite project, currently minimum Node.js 20.19, Node.js 24 recommended, fixed to Yarn 1 and `yarn.lock`. First connect an independent development backend following the [frontend README](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/README.md).

- Page and layout changes need, besides static checks, real browser coverage of desktop and narrow screens.
- Plugin frontend uses the [Module Federation Guide](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/module-federation-guide.md) and [Plugin Frontend SDK](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/plugin-frontend-sdk.md).
- Native client adaptation enters from [Native Menus](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/native-menus.md), [Widgets](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/native-widgets.md) and [Session Data Isolation](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/session-data-isolation.md).
- Development build passing does not mean the production version is updated; release assets and actual browser cache need separate verification.

# Plugins

New plugins target V3 and prefer the stable `app.sdk` contract; plugin implementation, index, version and dependency declarations must sync. For entry points see [Plugin Development](/en/plugindev).

The full guide, lifecycle, database access, events, notifications, storage, workflows, Agent, screen widget extensions and plugin frontend remote components are maintained uniformly in the [Plugin Development Guide](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Plugin_Development.md) and [FAQ](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/FAQ.md); when involving mobile App native bridges, three-platform screen widget customization or native background audio, also refer to the [App Plugin Development Guide](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-development-guide.md) and [Native Audio and Playback Control Guide](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-audio-and-status-bar-guide.md).

# Sites, Authentication and Resources

- The main program owns site business, indexers and resource installation logic.
- `MoviePilot-Build` owns site resource generation, authentication configuration and `resource_versions.toml`.
- `MoviePilot-Resources` publishes generated `resources.v3/`; do not manually edit compiled files as source fixes.
- Troubleshooting user problems needs checking three layers: generation source, published resources and the version actually loaded by the instance.

Development entry points: [Build README](https://github.com/jxxghp/MoviePilot-Build/blob/main/README.md), [Site API Integration Contract](https://github.com/jxxghp/MoviePilot/blob/v3/docs/site-api-integration.md), [Desensitized Sample Collection Protocol](https://github.com/jxxghp/MoviePilot-Build/blob/main/site_samples/README.md).

Before submitting site samples, desensitization checks are mandatory; do not submit Cookies, Passkeys, authorization headers or full private download addresses. Collector desensitization declarations cannot replace manual checking.

# Rust, App and Peripheral Services

| Direction | Development and verification entry point |
| --- | --- |
| Rust acceleration / PyO3 | [MoviePilot-Rust](https://github.com/jxxghp/MoviePilot-Rust); build the wheel, then return to the main program to verify Python connection and fallback |
| iOS | [App Development Notes](https://github.com/jxxghp/MoviePilot-App/blob/main/ios/README.md) and [Frontend Integration](https://github.com/jxxghp/MoviePilot-App/blob/main/integration/README.md); distinguish simulator, IPA, signing and real-device results |
| Center service | [Server](https://github.com/jxxghp/MoviePilot-Server); independent configuration, database, deployment and push contracts |
| OCR | [OCR](https://github.com/jxxghp/MoviePilot-OCR); sync verification of the HTTP protocol called by the main program |
| User documentation | [Building Documentation Together](/en/documentation); use Wiki.js format and link checks |

# An Acceptable Contribution

1. State the problem, expected behavior and modification repository clearly.
2. Start from the latest code on the target branch and keep existing unsubmitted work.
3. Add meaningful Chinese explanations for new and related classes, methods and interfaces.
4. Run risk-matched tests, keeping external services and real user data isolated.
5. When user-visible behavior changes, sync the Wiki; when development contracts change, sync target repository documentation.
6. The PR description records actual tests performed, without mixing local passing, CI, release, deployment and real-device acceptance.

Each repository's rules take priority over this page's overview; full interfaces, versions and commands follow the current corresponding branch.
