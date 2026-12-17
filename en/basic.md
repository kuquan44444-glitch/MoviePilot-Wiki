---
title: Basics
description: Initial user password, user authentication and basic concepts
published: 1
date: 2026-12-17T10:00:00.000Z
tags: Basics, English
editor: markdown
dateCreated: 2024-05-30T09:47:38.779Z
---

# Initial user password
A fresh V3 installation does not initialize an administrator username or password during startup, nor does it print an initial password to the logs. When you first access the web address, the system automatically enters the initialization page; enter the administrator username, password and password confirmation and save, and only then is the administrator account created.

V1 and V2 keep the original behavior:

- If `SUPERUSER_PASSWORD` was set during installation, or an administrator password was filled in the V2 installation wizard / local CLI initialization wizard, that value is the initial login password.
- If not set, the system generates a random complex password according to the corresponding version's rules, and **you must obtain the administrator's initial password from the backend log file or the terminal log of the first startup to log in**.

After logging in, you can change the password in `Settings -> Users`.

- The V1/V2 log file path is the `logs/moviepilot.log` file under the directory mapped to `/config`.
- Search for the keyword `超级管理员` (super administrator) to quickly locate the password.

![Illustration of the administrator initial password](/password.gif)
> The administrator must not use a weak password! Do not expose it to the public network unless necessary. If management account access is stolen, sensitive data such as site Cookies will leak!
{.is-danger}

# API_TOKEN
A fresh V3 web installation generates and saves the API Key on the initialization page, and after login it is maintained in the system basic settings. This is administrator-level integration information, at least 16 characters; do not rely on startup logs to find it or print it in plain text publicly. After changing it, update consumers such as MCP, Webhook and message callbacks in sync. For full permissions and rotation guidance, see [Users and Security](/en/security).

The following is historical V2 behavior:

For security, V2 checks at each startup whether `API_TOKEN` meets the minimum security requirements (**a complex string of 16 or more characters**). If not, the system automatically generates a random `API_TOKEN` and writes it to the log file. You can view details in the backend log file, or after logging in go to `Settings-System-API Token` to modify it. Note in particular: if `API_TOKEN` is set in the environment variables but its value does not meet the security requirements, the system generates a new random `API_TOKEN` at every startup, so fix it as soon as possible.

- The log file path is the `logs/moviepilot.log` file under the directory mapped to `/config`.
- Search for the keyword `API_TOKEN` to quickly locate the relevant log content.
- If you want to connect MoviePilot in third-party Agent tools such as OpenClaw or Claude Code, the same `API_TOKEN` is used as the MCP authentication key; see [MCP Server](/en/mcp).

# User authentication
**To control the number of users and avoid large-scale abuse**, MoviePilot introduced a PT user authentication mechanism; you need an account within the authentication site scope to use the software's resource search, subscription and download features. This measure is unrelated to profit and is a reluctant lesson learned from failures on the NAStool journey.

There are currently three common configuration methods:

- V1/V2 first installation can complete user site authentication directly in the initialization wizard
- After entering the system, click `User Authentication` in the avatar menu at the top right
- Use the environment variable to configure `AUTH_SITE` and the corresponding site parameters

Prefer the first two methods, because the system dynamically lists authenticatable sites according to current resource support. The environment variable method still suits automated deployment or batch maintenance; see the `AUTH_SITE` explanation in the [Configuration Reference](/en/configuration).

# Media recognition
`Recognition` means the program must tell from a sparse resource name which movie or TV show it is and find the corresponding metadata, so that automatic subscription and organizing can be achieved; **this is also the core characteristic distinguishing MoviePilot from other resource search and download management tools**.

For humans, looking at a very long resource name makes it easy to tell what it is, but not for a program; for a program to know what a resource is, two conditions must hold:
1. The resource is named in an agreed format, so the program can extract the needed keywords from the name.
2. The corresponding keywords have metadata maintained on a media management platform, so the program can look up and match the metadata.

MoviePilot parses resource names with built-in rules, extracts title keywords, and searches `TheMovieDb` or `豆瓣` (Douban) for matching metadata by those keywords; if the data matches, the resource is recognized successfully, otherwise recognition fails. **For resources that fail recognition, MoviePilot does not perform further processing such as downloading or organizing.**

The V1/V2 first-installation wizard uses `themoviedb` as the recognition source by default, to reduce recognition drift from switching sources at first use. V3 first initialization only creates the administrator and API Key; complete settings such as the recognition source are adjusted as needed after login.

MoviePilot's built-in recognition program is optimized for PT site resources, but in practice not all resources are named conventionally, especially **cloud drive, BT and anime** resources; besides the built-in recognition rules, the following methods currently improve the recognition rate:
- `Custom recognition words`: set manual rules to preprocess resource titles to meet recognition format requirements; see the related explanation in the [Advanced](/en/advanced) chapter.
- `Recognition enhancement`: for example, after enabling recognition enhancement in the `ChatGPT` plugin, ChatGPT's AI capability can assist MoviePilot in analyzing resource names and supplementing recognition information; see the related explanation in the [Plugins](/en/plugin) chapter.
- `Complete the metadata`: log in to http://www.themoviedb.org, add metadata, alternative titles and translated titles, convenient for yourself and for others.

> In the top right of the web management UI, `Shortcuts -> Recognition` opens a recognition test window to quickly determine how a resource name is recognized.
{.is-success}

# Search matching

Compared with finding more resources, **MoviePilot leans toward finding resources more accurately**; the purpose of this tool is automatic subscription and organizing, and whether it can automatically find the most accurate resource without mismatching matters more.

Therefore, search and subscriptions in MoviePilot's default mode both perform matching; the matching process uses metadata to determine whether a resource is that movie or TV show, and **if it is not, or is doubtful, the resource is filtered out and not used**. This is also why many MoviePilot users find fewer resources than searching directly on the site.

Of course, MoviePilot also provides a non-matching direct site search as a manual search supplement; see the explanation in the [Search](/en/search) chapter.

# Priority
`Priority` is a core concept in MoviePilot, and many scenarios have priority settings, for example `site priority`, `directory priority`, `filter rule priority`, `classification strategy priority`...

Understand priority according to each setting's semantics: ordered configurations such as directories usually prefer earlier items, and the UI supports drag-and-drop adjustment where available. The first-matching filter rule and the quality score saved when upgrading to a better release are not the same kind of ordinal number; do not directly compare values across different pages.

- `Site priority`: in site-priority mode, resources from earlier-ranked sites are downloaded first; see the explanation in the [Sites](/en/site) chapter.
- `Directory priority`: earlier-ranked download and library directories are matched first, and a match is used; see the explanations in the [Download](/en/download) and [File Organizing](/en/reorganize) chapters.
- `Filter rule priority`: rules are matched in priority order, and the priority of the first matching rule becomes the resource's priority; if none match, the resource is filtered out; see the explanation in the [Subscriptions](/en/subscribe) chapter.
- `Classification strategy priority`: matched top-down in configuration order, and a match uses that category; see the explanation in the [Advanced](/en/advanced) chapter.
