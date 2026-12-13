---
title: "Activate"
description: "Bind a named auth profile to a directory"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Activate

```sh
cf auth activate <name> [dir]
```

Bind a named auth profile to a directory

## Arguments

- `<name>` (string, required) — Name of the auth profile to activate
- `<dir>` (string, optional) — Directory to bind the profile to (defaults to current directory)

## Options

- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
