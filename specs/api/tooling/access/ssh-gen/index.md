---
title: "Ssh Gen"
description: "Generate a short-lived certificate for an Access SSH application."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Ssh Gen

```sh
cf access ssh-gen --hostname <hostname>
```

Generate a short-lived certificate for an Access SSH application.

## Options

- `--hostname` (string, required) — Hostname of the Access application
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
