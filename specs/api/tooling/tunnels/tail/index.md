---
title: "Tail"
description: "Stream logs from a remote cloudflared instance."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Tail

```sh
cf tunnels tail [tunnel-id] [options]
```

Stream logs from a remote cloudflared instance.

## Arguments

- `<tunnel-id>` (string, optional) — Tunnel UUID to stream logs from

## Options

- `--connector-id` (string, optional) — Target a specific cloudflared connector
- `--event` (string, optional) — Filter by event type; may be repeated
  - allowed: `"cloudflared"`, `"http"`, `"tcp"`, `"udp"`
- `--level` (string, optional) — Filter by log level
  - default: `"debug"` · allowed: `"debug"`, `"info"`, `"warn"`, `"error"`
- `--sample` (number, optional) — Sample log events by fraction greater than 0.0 and no greater than 1.0
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
