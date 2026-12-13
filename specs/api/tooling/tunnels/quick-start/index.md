---
title: "Quick Start"
description: "Expose a local URL with a temporary trycloudflare.com tunnel. The tunnel remains active until cf exits."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Quick Start

```sh
cf tunnels quick-start <url> [--allowed-mail <recipient>] [--log-level <level>]
```

Expose a local URL with a temporary trycloudflare.com tunnel. The tunnel remains active until cf exits.

## Arguments

- `<url>` (string, required) — Local URL to expose (for example, http://localhost:3000)

## Options

- `--allowed-mail` (string, optional) — Require email authentication (cloudflared 2026.9.2 or later). Accepts an exact address or domain wildcard such as user@example.com or *@example.org. May be repeated or comma-separated.
- `--log-level` (string, optional) — cloudflared log level
  - default: `"info"` · allowed: `"trace"`, `"debug"`, `"info"`, `"warn"`, `"error"`, `"fatal"`, `"panic"`, `"disabled"`
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
