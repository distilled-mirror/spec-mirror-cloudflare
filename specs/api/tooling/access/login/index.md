---
title: "Login"
description: "Authenticate with an Access application and store its JWT through cloudflared."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Login

```sh
cf access login <url>
```

Authenticate with an Access application and store its JWT through cloudflared.

## Arguments

- `<url>` (string, required) — URL of the Access application

## Options

- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
