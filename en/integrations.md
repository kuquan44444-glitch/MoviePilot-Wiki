---
title: External Integrations
description: Connection boundaries for Seerr request management, Webhook, MCP, OCR and the App message center
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Integrations, API, OCR, Notifications, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Choosing the Right Entry Point

| Need | Connection method | Documentation |
| --- | --- | --- |
| Multiple users choosing titles, requesting and approving | Seerr-type projects, through Radarr/Sonarr compatible interfaces | This page |
| Media server sending events to MoviePilot | Webhook | This page and server-side configuration |
| Interaction from messaging clients | Notification channels and channel authorization | [Notifications](/en/notification), [Users and Security](/en/security) |
| Third-party AI managing the instance | HTTP MCP | [MCP](/en/mcp) |
| Recognizing site verification codes | MoviePilot-OCR | This page |
| Relaying iOS system notifications | AppPush and MoviePilot-Server | [iOS and PWA](/en/mobile) and this page |

# Seerr-Type Request Management

MoviePilot provides part of the Radarr/Sonarr compatible interfaces, letting request management tools such as Overseerr and Jellyseerr handle title selection, users and approval, while MoviePilot turns approved requests into subscriptions and continues search, downloading and organizing.

When configuring, in the request management tool add movie and TV services separately, choose the corresponding Radarr/Sonarr type, fill in MoviePilot's reachable address, port and API Key, and use its connection test to read information such as quality configuration and root directories.

This is a specific compatible interface, not a full Radarr or Sonarr running. Do not infer from it that all third-party plugins and every Arr API work; when version differences cause failure, keep the request path, HTTP status and desensitized logs.

First run through a normal subscription in MoviePilot, then test an external approval request. Check media type, source identity, season/episode, ownership and duplicate requests, avoiding treating "approval passed" as download completed.

For interface source see the [main repository Servarr routes](https://github.com/jxxghp/MoviePilot/blob/v3/app/api/servarr.py).

# Webhook and Message Callbacks

Common paths:

| Use | Example path |
| --- | --- |
| Media server Webhook | `/api/v1/webhook?token=<API_TOKEN>&source=<configuration name>` |
| Message channels needing HTTP callbacks | `/api/v1/message/?token=<API_TOKEN>&source=<configuration name>` |

The table shows path templates; angle-bracket content must be replaced; when names contain Chinese, spaces or special characters, URL-encode them. Multiple instances of the same type should be distinguished correctly with `source`, keeping configuration names and callback sources consistent.

Whether a callback produces the expected action also depends on media server events, notification channels, listening plugins and user permissions. External services must be able to reach the callback address; MoviePilot itself reaching that URL does not prove external callbacks succeed.

Use HTTPS where possible and prevent full Token URLs entering public logs. For proxy configuration see [Domain and Reverse Proxy](/en/reverse-proxy).

# Self-Hosted OCR

[MoviePilot-OCR](https://github.com/jxxghp/MoviePilot-OCR) provides a site verification code recognition service; the Docker image is `jxxghp/moviepilot-ocr:latest` and the default port is 9899.

After deploying where MoviePilot can reach it, set `OCR_HOST` to the service root address, for example:

```env
OCR_HOST=http://moviepilot-ocr:9899
```

Fill in only the root address; do not append `/captcha/base64`. On the same Compose network a service name can be used; otherwise use the actual local network address.

- `GET /` is for basic checks.
- `POST /captcha/base64` receives the `base64_img` field.
- `POST /captcha/image` receives image bytes; the response similarly takes `result` as the recognized text.

The current implementation targets six-character uppercase English letters and digits verification codes, and does not cover sliding, click-selection, Chinese and all site types. On recognition failure, check the original image type, service status and output; do not treat small-sample regression results as general accuracy.

For protocol, image limits and deployment commands, follow the [OCR project guide](https://github.com/jxxghp/MoviePilot-OCR/blob/main/README.md). Do not expose an unprotected verification code service to untrusted networks.

# MoviePilot-Server and AppPush

MoviePilot-Server is a peripheral center service, not a replacement for MoviePilot's local backend. It handles capabilities such as sharing, statistics, recognition correspondence and optional App message relay; regular users do not need to deploy another Server just to use MoviePilot.

When using AppPush, MoviePilot's channel and the App must use the same center. Automatic connection generates independent credentials from the instance; regular receiving users do not need to register an account on the Server or apply for a separate key.

Self-hosting operators need to maintain HTTPS, database, Redis, persistent VAPID private keys and optional APNs keys. The center can access message content awaiting relay and device addresses; the current design provides no end-to-end encryption against the operator; choose a trusted center and protect backups.

For full deployment and rotation rules see the [Server private push documentation](https://github.com/jxxghp/MoviePilot-Server/blob/main/docs/PUSH.md). Do not directly apply the Server's database, ports or key variables to the MoviePilot main program; the two sides have different configuration contracts.

# API Development and Troubleshooting

The main program's regular REST API and MCP use different wrapping: REST usually returns `success`, `message`, `data`; MCP uses JSON-RPC and tool results. Plugin dynamic APIs may also keep their own response format.

When debugging, check transport status, business result and final task status separately. Confirm whether write operations such as downloading and organizing have produced results before deciding to retry. For more entry points see [Development Introduction](/en/development).
