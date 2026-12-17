---
title: MCP Server
description: Using MoviePilot MCP in third-party Agent tools
published: 1
date: 2026-12-17T11:20:00.000Z
tags: English
editor: markdown
dateCreated: 2026-05-07T12:00:00.000Z
---

# What the MoviePilot MCP Server Is

MoviePilot integrates a standard `MCP (Model Context Protocol)` service; third-party Agent tools can directly connect to MoviePilot as a remote MCP Server and call capabilities such as media search, subscriptions, downloading and organizing in natural language.

This means you can directly let Agents call MoviePilot in OpenClaw, Claude Code, Claude Desktop and other clients supporting remote HTTP MCP, rather than manually assembling APIs yourself.

> MoviePilot's MCP Server is part of the API service and needs no additional MCP container or separate bridge program deployment.
{.is-info}

# Confirm These Things Before Connecting

1. MoviePilot is running normally and the third-party Agent tool can access the MoviePilot API address.
2. You have obtained `API_TOKEN`; it is the MCP authentication key and also administrator-level credentials.
3. You are using the `API` port, default `3001`, not the frontend page port `3000`.

`API_TOKEN` can be viewed or changed in system settings, or obtained by searching `API_TOKEN` in startup logs. For `API_TOKEN` notes refer to [Basics](/en/basic).

> MCP clients holding `API_TOKEN` can call MoviePilot business tools exposed through MCP. Configure it only for Agent tools you trust or controlled gateways; do not hand it to untrusted third-party services.
{.is-warning}

Common address examples:

| Scenario | MCP address example |
| --- | --- |
| Agent tool and MoviePilot on the same machine | `http://127.0.0.1:3001/api/v1/mcp` |
| Agent tool accessing NAS / server through local network | `http://192.168.1.10:3001/api/v1/mcp` |
| Reverse proxy or HTTPS domain done | `https://moviepilot.example.com/api/v1/mcp` |
| Access by service name on the same Docker network | `http://moviepilot:3001/api/v1/mcp` |

> If the third-party Agent tool does not run on the same machine as MoviePilot, `localhost` or `127.0.0.1` means the Agent tool's own machine, not MoviePilot.
{.is-warning}

# MoviePilot MCP Common Connection Parameters

| Item | Value |
| --- | --- |
| MCP endpoint | `/api/v1/mcp` |
| Full example | `http://127.0.0.1:3001/api/v1/mcp` |
| Recommended authentication | Request header `X-API-KEY: <redacted>
| Fallback authentication | Query parameter `?apikey=<API_TOKEN>` |
| Recommended transport type | `HTTP` / `Remote HTTP` / `streamable-http` |
| Supported protocol versions | `2025-11-25`, `2025-06-18`, `2024-11-05` |

Points easily confused:

- MoviePilot directly uses `.../api/v1/mcp` as the MCP address, with no additional paths such as `/sse` or `/messages` appended.
- If the client configuration field is called `type`, usually fill `http`.
- If the client configuration field is called `transport`, usually fill `streamable-http`.
- If the client can only configure URL and not custom request headers, fall back to putting `API_TOKEN` in query parameter `?apikey=<redacted>

> Request header authentication is recommended first; writing `API_TOKEN` directly into URLs is not recommended, because URLs more easily appear in logs, history records or screenshots.
{.is-warning}

> If remote Agents need to access MoviePilot MCP, first complete deployment protection such as HTTPS, access control, network isolation or reverse proxy authentication; do not directly expose administrator-credential-protected interfaces bare to the public network.
{.is-warning}

# First Verify Usability with a Simple Request

Before connecting third-party Agents, checking MoviePilot MCP reachability with `curl` first is recommended.

List tools exposed by the current instance:

```bash
curl -H "X-API-KEY: <redacted>
  http://127.0.0.1:3001/api/v1/mcp/tools
```

If you obtain a JSON tool list, network, port and basic authentication are all fine.

If it returns `401`, usually `API_TOKEN` is wrong or not carried.

# Common Configuration Template

Below shows the common `mcpServers` configuration shape, convenient for corresponding URL and authentication headers; different client and version configuration structures may differ, and actual fields follow the client's official documentation. MoviePilot connection parameters follow the table above.

## Recommended Writing: Request Header Authentication

```json
{
  "mcpServers": {
    "moviepilot": {
      "type": "http",
      "url": "http://127.0.0.1:3001/api/v1/mcp",
      "headers": {
        "X-API-KEY": "YOUR_API_TOKEN"
      }
    }
  }
}
```

If your client does not use `type` but the `transport` field, change the above `type: "http"` to `transport: "streamable-http"`.

## Fallback Writing: Query Parameter Authentication

```json
{
  "mcpServers": {
    "moviepilot": {
      "type": "http",
      "url": "http://127.0.0.1:3001/api/v1/mcp?apikey=<redacted>"
    }
  }
}
```

# Connecting MoviePilot MCP in OpenClaw

OpenClaw maintains its own MCP Server registry. For remote HTTP MCP such as MoviePilot, explicitly writing `streamable-http` is recommended; do not leave it empty as default `sse`.

Recommended command:

```bash
openclaw mcp set moviepilot '{
  "url": "http://127.0.0.1:3001/api/v1/mcp",
  "transport": "streamable-http",
  "headers": {
    "X-API-KEY": "YOUR_API_TOKEN"
  }
}'
```

After writing, check:

```bash
openclaw mcp list
openclaw mcp show moviepilot
```

If your OpenClaw environment is inconvenient for request headers, change to:

```bash
openclaw mcp set moviepilot '{
  "url": "http://127.0.0.1:3001/api/v1/mcp?apikey=<redacted>",
  "transport": "streamable-http"
}'
```

Corresponding manual configuration structure is roughly:

```json
{
  "mcp": {
    "servers": {
      "moviepilot": {
        "url": "http://127.0.0.1:3001/api/v1/mcp",
        "transport": "streamable-http",
        "headers": {
          "X-API-KEY": "YOUR_API_TOKEN"
        }
      }
    }
  }
}
```

Note:

- `openclaw mcp set` only registers MoviePilot into OpenClaw MCP configuration and does not mean a connection is immediately initiated.
- If OpenClaw and MoviePilot are not on the same host or same container network, change `127.0.0.1` to MoviePilot's real address.
- If you see other OpenClaw examples written as `type: "http"`, OpenClaw usually handles them compatibly too, but in OpenClaw's own configuration the `transport: "streamable-http"` writing is preferred.

# Connecting in Tools Such as Claude Code / Claude Desktop

If you use a client supporting standard `mcpServers` configuration, directly use the common JSON template above.

For Claude Code, `add-json` can also be used directly:

```bash
claude mcp add-json moviepilot '{"type":"http","url":"http://127.0.0.1:3001/api/v1/mcp","headers":{"X-API-KEY":"YOUR_API_TOKEN"}}'
```

For Claude Desktop-type clients using configuration files, write directly:

```json
{
  "mcpServers": {
    "moviepilot": {
      "url": "http://127.0.0.1:3001/api/v1/mcp",
      "headers": {
        "X-API-KEY": "YOUR_API_TOKEN"
      }
    }
  }
}
```

# How to View Currently Usable Tools

The number of tools MoviePilot exposes to MCP changes by version and may increase with installed plugins, so follow the tool list actually returned by your current instance.

Common interfaces:

- `GET /api/v1/mcp/tools`: list all tools
- `GET /api/v1/mcp/tools/{tool_name}`: view a single tool definition
- `GET /api/v1/mcp/tools/{tool_name}/schema`: view parameter Schema
- `POST /api/v1/mcp/tools/call`: directly call tools REST-style

Local CLI users can also directly use:

```bash
moviepilot tool list
moviepilot tool show moviepilot_api
```

> MCP does not open internal tools such as `execute_command`, arbitrary local file reading/writing and `read_skill`. But this entry point still has administrator-level business capability; hiding internal tools is not fine-grained permission isolation. Every request needs authentication, and a valid super administrator must exist in the instance; write-operation user authorization is obtained by the caller, and built-in Agent confirmation boxes should not be assumed.
{.is-info}

## Current Main Entry Points

| Tool | Use |
| --- | --- |
| `moviepilot_api` | Whitelisted business operations such as media, subscriptions, search, downloading, organizing, sites, plugins, settings, scheduling and workflows |
| `downloader_operation` | Configured downloader native advanced actions |
| `mediaserver_operation` | Configured media server native actions such as library, scanning and playback |
| `database_operation` | Database queries within clear scope and authorized modifications |

`moviepilot_api` selects Schema branches by `operation_id`; the other three entry points select by `action`. Do not directly send old tool names such as `search_torrents` and `add_subscribe` to new instances, and do not guess arbitrary REST paths are whitelisted.

When model clients cannot handle large Schemas, add `X-MCP-Schema-Mode: compact`, then get needed full contracts from `GET /api/v1/mcp/tools/{tool_name}/schema`. Compact mode only changes discovery display and does not relax actual parameter validation and permissions.

Endpoints support REST return wrapping `success`, `message`, `data`; `/api/v1/mcp` uses JSON-RPC, and tools may also return business failures. Check HTTP, protocol, business and final task results separately, avoiding repeatedly submitting write operations just from seeing 200. For full examples and error handling see the [main repository MCP documentation](https://github.com/jxxghp/MoviePilot/blob/v3/docs/mcp-api.md).

# Common Problems

## 1. Returns 401 or Unauthenticated

Check first:

- Whether `API_TOKEN` is written wrong
- Whether request header `X-API-KEY` is omitted
- If using `?apikey=<redacted> whether it is really appended after `/api/v1/mcp`

## 2. Cannot Connect to MoviePilot

Most common causes:

- Port written as frontend page port `3000` rather than API port `3001`
- Only WEB port mapped, API port not exposed
- Reverse proxy does not correctly forward `/api/v1/mcp` to the MoviePilot API service
- Agent tool and MoviePilot are not on the same machine, yet `localhost` is still used

If you already access MoviePilot pages through a unified domain, prefer trying `https://your-domain/api/v1/mcp` first.

## 3. Client Requires SSE, or Transport Mismatch After Connecting

The MoviePilot side is used preferentially as remote HTTP MCP.

Recommended handling:

- When the client has `type`, choose `http`
- When the client has `transport`, choose `streamable-http`
- Do not configure MoviePilot as a separate SSE address

If an Agent tool supports only `stdio` or forcibly requires a fixed remote `SSE` format and cannot configure HTTP MCP, it usually cannot directly connect to MoviePilot and needs an MCP bridge or additional proxy layer.

## 4. Tool List Differs from Others' Screenshots

This is normal; common causes include:

- Different MoviePilot versions
- Different plugin installation situations
- Different current instance configuration
- Some high-risk tools intentionally hidden by MoviePilot, not exposed externally through MCP

## 5. Wanting to Expose to the Public Network for Remote Agents

Possible, but strongly recommended:

- Use `HTTPS`
- Add access control in reverse proxy, gateway or network layer, allowing only trusted clients
- Do not write `API_TOKEN` into public repositories or public screenshots
- Do not casually share URLs carrying `apikey=<redacted>
- Treat `API_TOKEN` as highly sensitive administrator credentials

# Related Documentation

- [Basics](/en/basic)
- [Configuration Reference](/en/configuration)
- [Intelligent Assistant](/en/agent)
