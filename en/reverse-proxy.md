---
title: Domain and Reverse Proxy
description: Web and API entry points, HTTPS, streaming responses, callbacks and access key configuration
published: 1
date: 2026-12-17T11:20:00.000Z
tags: Network, HTTPS, Reverse Proxy, English
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# First Distinguish Access Addresses

| Address | Default port | Use scenario |
| --- | --- | --- |
| Web entry point | `3000` | Pages and `/api` same origin; Docker built-in Nginx or CLI frontend service |
| Backend API | `3001` | Backend interface, readiness probe and controlled direct connections |
| External domain | Usually `443` | Unified entry point used by browsers, phones, callbacks and third-party integrations |

Normal deployment only reverse-proxies to the **Web entry point**, with the built-in proxy handling `/api`; there is no need to assemble another domain API address for pages. Do not forward all page requests directly to backend 3001.

Using an independent subdomain for MoviePilot is recommended, for example `mp.example.com`. The given `/api/v1` is an API prefix and does not mean the system supports arbitrary subpath deployment; stuffing the whole site into `/moviepilot/` needs additional adaptation and verification.

# Nginx Example

Put the following into a `server` with domain, TLS certificate and listening port already configured, replacing `192.168.1.10:3000` with the actual Web entry point:

```nginx
location / {
    proxy_pass http://192.168.1.10:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Connection "";

    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

The outer proxy should keep the original request path and query parameters, avoiding accidentally deleting `/api/v1` or callback `source` and `token`. After changing, first check Nginx configuration, then reload the actual proxy service.

When uploading images, voice or attachments is needed, also check outer `client_max_body_size` and MoviePilot internal `NGINX_CLIENT_MAX_BODY_SIZE`; the final limit is the smallest value among layers.

# Streaming Responses Must Not Be Buffered

Search, messages, progress, logs and the intelligent assistant use long connections or streaming responses. If an outer CDN, proxy or compression layer collects the full response before forwarding, "page does not move for long, then shows all results at once" can appear.

- Disable proxy buffering, shared cache and conversions unsuitable for streaming for these interfaces.
- Keep sufficient read timeout and check every proxy layer, not only the layer nearest the container.
- HTTP/2 can improve browser concurrent connection experience, but cannot replace disabling buffering and is not a way to authenticate all streaming interfaces.
- Do not enable public page caching for login, API, MCP, notification or user-data responses.

Built-in routing and timeouts can be checked against the [Docker Nginx configuration](https://github.com/jxxghp/MoviePilot/blob/v3/docker/nginx.common.conf).

# APP_DOMAIN, Certificates and Access Keys

In basic settings configure `APP_DOMAIN` as the entry point users actually access, for example `https://mp.example.com`. It is used to verify addresses such as notification links and access keys, and does not create DNS, certificates or reverse proxy for you.

Access keys require a secure connection, valid certificate and consistent domain. First register and verify on the final domain, then log in with the iOS App; local network HTTP can still use normal password login, but access keys cannot be judged certainly usable from that.

Docker also provides built-in certificate-related settings. When choosing an outer reverse proxy to terminate TLS, be clear which layer manages certificates, avoiding filling inconsistent domains in two layers. For related fields see [Configuration Reference](/en/configuration).

# Callbacks and Third-Party Clients

| Feature | Direction to check |
| --- | --- |
| WeCom, Webhook | Whether external services can access the MoviePilot callback entry point |
| Actively connecting channels such as Telegram | Whether MoviePilot can access the corresponding platform interface |
| MCP | Whether the client supports HTTP MCP, custom authentication headers and the current Schema |
| iOS App | Whether the phone can access the instance domain and trusts the certificate |
| Web Push | Secure context, permission and reachability of the browser or home-screen web app push service |

Not every notification channel requires opening a public MoviePilot entry point; configure by actual channel mode. For connection details see [Notifications](/en/notification), [MCP](/en/mcp) and [External Integrations](/en/integrations).

# Verification Order

1. Whether direct internal-network connection to the Web entry point can log in, search and view logs.
2. Whether accessing the same features by domain is normal, and API returns JSON rather than HTML.
3. Whether search and assistant return step by step, and long tasks break midway.
4. Whether logout, re-login, App connection and callbacks are normal.
5. Check whether databases, Redis, management panels or backend diagnostic details are accidentally published.

API Keys should prefer request headers; when URL callback credentials must be used, avoid writing full addresses into public logs or screenshots.
