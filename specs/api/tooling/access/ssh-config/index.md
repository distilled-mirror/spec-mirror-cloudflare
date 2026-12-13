---
title: "Ssh Config"
description: "Print an example SSH configuration for an Access application."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Ssh Config

```sh
cf access ssh-config [--hostname <hostname>] [--short-lived-cert]
```

Print an example SSH configuration for an Access application.

## Options

- `--hostname` (string, optional) — Hostname of the Access application
- `--short-lived-cert` (boolean, optional) — Include short-lived certificate configuration
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
