---
title: "Schema"
description: "Show API schema details for a command"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Schema

```sh
cf schema [command..] [options]
```

Show API schema details for a command

## Arguments

- `<command>` (string, optional) — Command path segments (e.g., dns records create)

## Options

- `--list` (boolean, optional) — List all available schemas
  - default: `false`
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
