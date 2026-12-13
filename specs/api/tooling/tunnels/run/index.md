---
title: "Run"
description: "Run a named Cloudflare Tunnel using the cf-managed cloudflared binary."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run

```sh
cf tunnels run [tunnel] [options]
```

Run a named Cloudflare Tunnel using the cf-managed cloudflared binary.

## Arguments

- `<tunnel>` (string, optional) — Tunnel name or UUID; required unless --token is provided

## Options

- `--token` (string, optional) — Tunnel token supplied directly to cloudflared
- `--log-level` (string, optional) — cloudflared log level
  - default: `"info"` · allowed: `"trace"`, `"debug"`, `"info"`, `"warn"`, `"error"`, `"fatal"`, `"panic"`, `"disabled"`
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
