---
title: "Whoami"
description: "Show current user and authentication status"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Whoami

```sh
cf auth whoami [options]
```

Show current user and authentication status

## Options

- `--json` (boolean, optional) — Show full JSON (default for CI, non-interactive runs and agents; use --no-json for a summary)
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
