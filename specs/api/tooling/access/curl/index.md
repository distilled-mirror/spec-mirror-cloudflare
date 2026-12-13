---
title: "Curl"
description: "Run curl against an Access-protected application with its JWT injected by cloudflared."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Curl

```sh
cf access curl [--allow-request] <url> [-- <curl arguments...>]
```

Run curl against an Access-protected application with its JWT injected by cloudflared.

## Arguments

- `<url>` (string, required) — URL of the Access application

## Options

- `--allow-request` (boolean, optional) — Continue the request when no Access token is available
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
