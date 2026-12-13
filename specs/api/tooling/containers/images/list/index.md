---
title: "List"
description: "List images in the Cloudflare managed registry."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List

```sh
cf containers images list [--filter <regex>]
```

List images in the Cloudflare managed registry.

## Options

- `--filter` (string, optional) — Regex to filter repository names
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
