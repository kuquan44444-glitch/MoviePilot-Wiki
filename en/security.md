---
title: Users and Security
description: Administrators, regular users, channel authorization, API Key and account security
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Users, Security, Authentication, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Distinguishing Different Authentication

| Name | Use | Do not mix up |
| --- | --- | --- |
| MoviePilot username and password | Logging in to web or App | Not equal to site accounts |
| User authentication | Confirming qualification to use capabilities such as site search, subscriptions and downloading | Passing authentication does not mean every site Cookie is valid |
| Site Cookie / API Key / Passkey | Accessing specific sites and downloading resources | Not equal to the MoviePilot API Key |
| `API_TOKEN` | Integrations such as MCP, compatible API and Webhook | Protect as administrator-level credentials, not a regular user login code |
| Login session code | Current logged-in user's identity and permissions | Not a substitute for the fixed MCP API Key |
| Access key (Passkey) | Passwordless login provided by browser or system | Unrelated to PT site download Passkeys |

# Administrators and Regular Users

A fresh V3 installation creates the administrator through first web initialization. For daily use, regular users can be created with discovery, search, subscriptions, category management and specific features enabled as needed; default permissions and display follow the current user management interface.

Administrators can maintain system settings, sites, plugins and channel authorization, with fairly broad permission scope. Regular accounts should not obtain features by sharing the administrator password; when menus do not show, first check account permissions; do not directly modify frontend hiding logic.

After an account is disabled, permissions changed and logout, the actual status of web, App, channel identities and created scheduled tasks needs separate verification. Requests already sent to external services are not automatically withdrawn because an account is disabled.

# Password, OTP and Access Keys

Maintain password, OTP and access keys in the personal information and account security area of the avatar menu.

- Use an independent strong password for the administrator; do not publish it in screenshots, Issues or command line history.
- Before enabling OTP, confirm device time is normal, complete binding and login testing, then end the original session.
- Access keys need browser, system and secure connection support. First configure `APP_DOMAIN` correctly and complete registration on the final HTTPS domain.
- After changing domains, old access keys may become unusable; keep another tested login method, then migrate binding.
- iOS App native login and web login share server-side accounts; for the specific access key flow see [iOS and PWA](/en/mobile).

# Message Channel Authorization

Current V3 centrally approves and manages members through **User Management → Channel Authorization**, no longer depending on each channel's old user/administrator whitelist as the only authorization source.

1. A member sends `申请使用` in the bot, or clicks the request-to-use button.
2. The web system administrator opens channel authorization, checks the notification instance and platform user identity, then approves.
3. Enable regular member capabilities or channel administrator permission as needed; scheduled tasks are checked separately.
4. After approval the member resends the original operation; previously rejected subscriptions or downloads do not replay automatically.

Regular members use search, subscriptions and downloading through the controlled Agent; traditional management commands and old business buttons are only for channel administrators. Channel administrators cannot further approve authorization for others. Using only the bot does not require creating a web account, and the system-internal identity is not equal to a web-login user.

The same person authorizes separately in different bots or notification instances. Default recipients, group IDs, nicknames and bot IDs cannot substitute for real platform user identity.

## Linking an Existing Web Account

After logging in to the web, generate a one-time link code in the account linking area of personal information, and within five minutes send it in the bot's **private chat**:

```text
绑定账号 关联码
```

The link code is valid once; generating a new code revokes the old one. Linking checks both sides' identities and handles that member's own business ownership; running tasks or ownership conflicts may reject merging. Linking does not replace approval, nor does it remove disabled status.

For detailed behavior and upgrade notes see the [main repository channel authorization documentation](https://github.com/jxxghp/MoviePilot/blob/v3/docs/channel-authorization.md).

# API Key and External Clients

`API_TOKEN` is at least 16 characters; use a sufficiently random value. Provide it only to trusted MCP or API clients; do not assume every write operation by a third-party Agent triggers a MoviePilot built-in confirmation box.

After rotating the API Key, update each MCP, message callback, Webhook and other integration, then verify. Prefer request header authentication; credentials in URLs easily enter proxy logs, browsing records and screenshots.

Deployment keys can use `/run/secrets/<configuration item name>`; environment variables and `app.env` have higher priority than secrets, so clean old overrides when migrating. For format and rotation see [Configuration Reference](/en/configuration).

# Plugins, AI and Public Access

- Plugins execute code in the host runtime environment; before installing check source, usage notes and compatible versions.
- AI may send messages, attachments and necessary context you provide to the configured model service; choose a provider whose data handling you can accept.
- Databases, Redis, Docker Socket, configuration directories and private keys should not be exposed as public web resources.
- Public network access needs HTTPS, account permissions and correct proxy settings; configuring `APP_DOMAIN` itself does not establish access control.
- Before public feedback, remove Cookies, Authorization, Tokens, Passkeys, QR codes and full callback links.

Continue reading: [Notifications](/en/notification), [MCP](/en/mcp), [Domain and Reverse Proxy](/en/reverse-proxy), [Backup and Restore](/en/backup).
