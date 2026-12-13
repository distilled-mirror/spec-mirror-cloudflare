---
title: "Create"
description: "Create or re-authenticate a named auth profile"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create

```sh
cf auth create <name> [options]
```

Create or re-authenticate a named auth profile

## Arguments

- `<name>` (string, required) — Name for the auth profile

## Options

- `--browser` (boolean, optional) — Open the authorization link in a browser (use --no-browser to print it instead)
  - default: `true`
- `--device` (boolean, optional) — Use OAuth device authorization (use --no-device for the localhost callback flow)
  - default: `true`
- `--scopes` (string, optional) — The set of OAuth scopes to request
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
