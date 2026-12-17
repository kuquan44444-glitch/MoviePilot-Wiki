---
title: Mobile App and PWA
description: Official three-platform App, home-screen web app, connection, native access keys, notifications and widgets
published: 1
date: 2026-12-17T11:20:00.000Z
tags: iOS, PWA, Mobile, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# Choosing How to Use

| Method | Characteristics | How to start |
| --- | --- | --- |
| Phone browser | Directly use the existing web version, no IPA installation needed | Open an instance address reachable by the phone |
| PWA / home-screen web app | Uses web resources and browser capabilities | Add to home screen in a supporting browser |
| Official iOS App | Native interface, multiple instances and system integration | Download the IPA and self-sign to install |
| Official Android App | Native interface and system credential manager | Download the officially signed APK to install |
| Official HarmonyOS App | Native interface and system FIDO2 | Follow the official distribution channel and review status |
| Community clients | Support scope maintained by each project | See [Ecosystem Projects](/en/ecosystem) |

Official App source and release packages are at [MoviePilot-App](https://github.com/jxxghp/MoviePilot-App), with minimum support **iOS 16**. All three platforms connect to an existing MoviePilot backend. The HarmonyOS app store version was still awaiting review as of December 1, 2026; build packages cannot be treated as already on the store.

# Installing the iOS App

1. In the [latest Release](https://github.com/jxxghp/MoviePilot-App/releases/latest), download the unsigned IPA and check against the release page's verification information.
2. Use your own Apple account through tools such as SideStore, AltStore Classic, Sideloadly or Xcode to sign and install.
3. Following tool prompts, complete trust installation, developer mode and re-signing; an unsigned IPA cannot be directly downloaded and tapped to install.
4. Keep the widget extension and shared group; when free self-signing has no native APNs entitlement, follow installation notes to remove push entitlement and use home-screen notifications instead.

Signing tool operations and account limits can change; full steps follow the App's [installation and re-signing notes](https://github.com/jxxghp/MoviePilot-App/blob/main/guides/install.md) and the chosen tool's official documentation. When upgrading, keep Bundle ID and signing method consistent, then overwrite-install in place by the corresponding tool's rules.

# Connecting an Instance

- First update to compatible backend, frontend and App; for specific minimum versions see the current Release and [connection notes](https://github.com/jxxghp/MoviePilot-App/blob/main/guides/connection.md).
- Enter a **Web address reachable by the phone**. `localhost` on the phone means the phone itself and cannot connect to a NAS or computer.
- For a not-yet-initialized instance, following new App prompts create the administrator then log in; when an old backend lacks the initialization interface, first complete installation following the corresponding version's initialization guide.
- Local network HTTP can use password login; HTTPS must have a system-trusted certificate. For internal network access, allow the App's local network permission.
- The App's native access key uses the system authentication window. First log in with password/OTP and add it in "Settings → Access Keys"; for new instances the administrator clicks "Enable current address" and checks the entry point before enabling. Original web keys can be kept, but an App key needs separate creation.
- Official three-platform Apps uniformly link `movie-pilot.org`; accounts, public keys and login codes still belong to your own instance. Regular self-deployed users do not need to deploy a public authentication button; official signing and domain linking must match, arbitrary personal iOS re-signing cannot inherit official linking, Android needs a usable system credential provider, and HarmonyOS native authentication needs 6.0/API 20 or above. When native credentials have never been linked, the login page does not show an access key entry point.

The connection page can save multiple addresses and keep login status separately. Internal and external network addresses can be saved separately; return to the address list from `Action Menu → Connection and Display → Switch Service`. Do not mistake an unreachable internal address for lost original account or configuration.

If remember account password is chosen, after successful login the App saves it to this device's keychain; deleting a service address or turning off the remember option cleans corresponding data by client logic. For session and cache isolation details see the connection notes.

# Choosing Notifications

The App notification center is the instance message list; system push also needs channels, device linking and system notification permission.

| Installation method | System push method | Minimum conditions |
| --- | --- | --- |
| Free Apple account self-signing | Add the independent notification web page to the home screen, then receive Web Push | iOS 16.4+, HTTPS, notifications allowed |
| Valid signing with Push Notifications capability | App native APNs | Signing, provisioning profile, Server configuration and device registration match |

Free signing cannot gain APNs entitlement through Server relay; WKWebView also does not inherit Safari or native PWA push registration.

Common configuration flow:

1. In the instance's `Settings → Notifications`, enable **AppPush** and choose message types and receiving users.
2. In the App's `Connection and Display → Notifications`, use the same message service center.
3. For free self-signing choose to generate a link code, open the notification web page in Safari, add to home screen and complete linking; for valid native signing, enable system notifications and register the device.
4. Send a test message, then verify receiving and tap navigation on a real device in background or lock screen.

The message chain is **MoviePilot → MoviePilot-Server → System push service → Phone**. Regular users usually do not need to self-host a Server; for self-hosted centers and privacy boundaries see [External Integrations](/en/integrations). "Sent" does not equal phone received; system permission, network and focus mode still affect arrival.

Full notes: [App Message Notifications](https://github.com/jxxghp/MoviePilot-App/blob/main/guides/notifications.md).

# System Widgets

System widgets need **iOS 17+**. Enable for the current service in the App's `Connection and Display → Widgets`, then add from the system home screen, lock screen or Today view.

- Content includes system overview, download status, subscriptions and recently added to library.
- Each widget chooses service and content separately and does not automatically follow the App's current instance switch.
- Uses independent read-only authorization; widgets do not automatically download, delete files or modify subscriptions.
- Refresh is scheduled by iOS and does not guarantee fixed per-minute updates; look at sampling time, and after authorization expires return to the App to renew.
- When self-signing, the `MoviePilotWidgets` extension and correct sharing entitlement must be kept.

For sizes, permissions and refresh rules see the [system widget notes](https://github.com/jxxghp/MoviePilot-App/blob/main/guides/widgets.md).

# Common Problems

| Symptom | Check first |
| --- | --- |
| Cannot connect after leaving home | Saved address is internal network; switch to an external address or VPN reachable by the phone |
| Certificate error prompt | Whether the HTTPS certificate is valid and trusted by the phone, and the address matches |
| App logs in but page preparation fails | Backend/frontend and App compatibility, API connectivity, proxy and resource cache |
| Access key button unusable | Domain, HTTPS, linking status, system capability and interface compatibility |
| No native notifications | Signing capability, AppPush channel, linking center and device registration, not only system authorization |
| Widget not found | iOS version, whether the extension was removed by the re-signing tool, sharing entitlement |

For PWA and web cache problems see [Troubleshooting](/en/troubleshooting); for specific client problems, prefer reporting to the corresponding repository.
