---
title: Getting Started
description: MoviePilot V3 documentation guide for installation, media automation, operations and development
published: 1
date: 2026-12-17T10:00:00.000Z
tags: Guide, V3, English
editor: markdown
dateCreated: 2024-05-30T04:38:01.345Z
---

> MoviePilot is redesigned based on part of the NAStool codebase, focusing on core automation needs, reducing problems while being easier to extend and maintain.

**Project introduction:** https://movie-pilot.org · **API documentation:** https://api.movie-pilot.org · **Release channel:** https://t.me/moviepilot_channel

> This wiki is synced with https://github.com/jxxghp/MoviePilot-Wiki.
{.is-success}

> Please do not post or quote any content from this wiki on **any domestic (Chinese) platform**, and avoid mentioning the full name `MoviePilot` in public domestic spaces; if truly necessary, use the abbreviation: `MP`.
{.is-danger}

> English translation complete: all 45 pages are translated. Links in the form `/en/...` are English pages. See `en/README.md` in the GitHub repository for progress.
{.is-info}

# Getting started

This documentation uses **V3** as the current main line. Content specific to V1 and V2 is marked separately; before switching major versions, read the upgrade guide and make a backup first.

| What do you want to do now | Start here |
| --- | --- |
| Deploy for the first time and get one movie downloaded into the library | [Quick Start](/en/quickstart) |
| Understand what MoviePilot, the player and the downloader are each responsible for | [Project and Feature Map](/en/projects) |
| Already installed, just looking for a setting | [Configuration Reference](/en/configuration) |
| Migrating from V2, or learning the media and plugin boundaries of V3 | [Introducing V3](/en/v3), [Upgrade](/en/upgrade) |
| Automatic downloading, organizing or notifications not working as expected | [Troubleshooting](/en/troubleshooting) |

# Installation

- [Environment Preparation *Network conditions, companion services and file system.*](/en/ready)
- [Installation Guide *Docker, Windows, Synology package and local deployment.*](/en/install)
- [Local CLI *Install, initialize and manage from the command line on macOS/Linux.*](/en/cli)
- [Configuration Reference *Configuration sources, UI entry points and common settings.*](/en/configuration)
- [Configuration Item Index *Types, defaults and purposes generated from source code.*](/en/configuration-reference)
- [Directories and Paths *Container mapping, directory matching and hard link conditions.*](/en/directories)
{.links-list}

# User guide

Run through **recognition → search → download → organize → media server scan** first, then enable subscriptions and other automation.

- [Basics *Initialization, user authentication, recognition and priority.*](/en/basic)
- [Sites *Site credentials, indexers, CookieCloud and connectivity.*](/en/site)
- [Search *Media, site resources, online search and AI suggestions.*](/en/search)
- [Downloader Connection *Downloader types, save paths and path mapping.*](/en/downloaders)
- [Download *Manual download, automatic organizing and remote interaction.*](/en/download)
- [Subscriptions *Following new episodes, filling missing episodes, refreshing, searching and upgrading to better releases.*](/en/subscribe)
- [File Organizing *Organizing methods, overwrite policy, preview and re-organizing.*](/en/reorganize)
- [Media Server *Connection, library sync, refresh and playback entry.*](/en/mediaserver)
- [Music *Search, subscriptions, organizing and scraping songs and albums.*](/en/music)
- [Automatic Classification *Categories, rules, preview, impact analysis and publishing.*](/en/classification)
- [Storage and File Management *Local, SMB, cloud drives and pooled storage.*](/en/storage)
- [Workflow *Combining actions, manual checks, schedules and event triggers.*](/en/workflow)
- [Advanced *Priority rules, recognition words and rename templates.*](/en/advanced)
{.links-list}

# Connection and extension

- [Notifications *Notification channels, message types and remote interaction.*](/en/notification)
- [Users and Security *Accounts, channel authorization, API Key and passkey.*](/en/security)
- [Plugins *Plugin market, installation, upgrade and plugin data.*](/en/plugin)
- [AI Assistant *Model settings, tools, skills and use cases.*](/en/agent)
- [MCP *HTTP connection for third-party Agents and parameter discovery.*](/en/mcp)
- [iOS and PWA *Installation, connection, multiple instances, notifications and widgets.*](/en/mobile)
- [External Integrations *Seerr, Webhook, OCR and private message center.*](/en/integrations)
- [Ecosystem *Community clients and browser extensions.*](/en/ecosystem)
{.links-list}

# Maintenance and troubleshooting

- [Upgrade *Images, local CLI, site resources and rolling back between versions.*](/en/upgrade)
- [Backup and Restore *Consistent backup while running, offline restore and migration acceptance.*](/en/backup)
- [Database and Cache *Choosing and deploying SQLite, PostgreSQL, Redis.*](/en/database)
- [Domain and Reverse Proxy *HTTPS, streaming responses and public access entry.*](/en/reverse-proxy)
- [Operations *Health checks, logs, scheduled tasks and capacity management.*](/en/operations)
- [Doctor Diagnostics *Offline diagnostics and safe mode when the site is unavailable.*](/en/doctor)
- [Troubleshooting *Locating problems layer by symptom and preparing effective feedback.*](/en/troubleshooting)
- [Release Notes *Changes in historical major versions.*](/en/release)
{.links-list}

# Developers

- [Project and Feature Map *Responsibilities of each repository and cross-repository change points.*](/en/projects)
- [Development Introduction *Entry points for backend, frontend, plugin, resources and client documentation.*](/en/development)
- [:closed_book: Plugin Development *Stable SDK, module federation and release conventions.*](/en/plugindev)
- [:art: Interface Theming *How to use additional CSS and its compatibility scope.*](/en/themedev)
- [Contributing Documentation *Wiki.js format, source verification and local checks.*](/en/documentation)
{.links-list}

# Join in

- [:question: Q&A *Join the Telegram group to discuss; respect others and communicate politely.*](https://t.me/moviepilot_official)
- [:fire: Report a Bug *Before submitting, locate the failing step and prepare logs with sensitive information masked.*](https://github.com/jxxghp/MoviePilot/issues/new?assignees=&labels=bug&projects=&template=bug_report.yml&title=%5B%E9%94%99%E8%AF%AF%E6%8A%A5%E5%91%8A%5D%3A+)
- [:bulb: Feature Request *Improvement suggestions with concrete use cases are welcome.*](https://github.com/jxxghp/MoviePilot/issues/new?assignees=&labels=feature+request&projects=&template=feature_request.yml&title=%5BFeature+Request%5D%3A+)
- [Community Honors *Contributors, medals and statistics rules.*](/en/community)
{.links-list}

# Project repositories

Responsibilities and repository entry points for the main program, frontend, plugins, App, resources and peripheral services are covered together in [Project and Feature Map](/en/projects).

# Feature preview

> **https://movie-pilot.org**

![MoviePilot dashboard](/仪表盘.png)
