---
title: "Deactivate"
description: "Remove the auth profile binding from a directory"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Deactivate

```sh
cf auth deactivate [dir]
```

Remove the auth profile binding from a directory

## Arguments

- `<dir>` (string, optional) — Directory to unbind (defaults to current directory). Must be the exact directory the profile was bound to.

## Options

- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
