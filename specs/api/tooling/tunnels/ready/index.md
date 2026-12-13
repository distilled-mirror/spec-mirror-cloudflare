---
title: "Ready"
description: "Check the /ready endpoint exposed by a local cloudflared instance."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Ready

```sh
cf tunnels ready --metrics <address>
```

Check the /ready endpoint exposed by a local cloudflared instance.

## Options

- `--metrics` (string, required) — Metrics server address for the cloudflared instance
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
