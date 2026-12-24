---
title: "Migrate"
description: "Migrate a Wrangler project to cf"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Migrate

```sh
cf migrate [options]
```

Migrate a Wrangler project to cf

## Options

- `--wrangler-config` (string, optional) — Path to the Wrangler configuration file to migrate (defaults to the wrangler.json, wrangler.jsonc or wrangler.toml in the current directory)
- `--dry-run` (boolean, optional) — Show the files that would change without writing them
  - default: `false`
- `--force` (boolean, optional) — Skip setup's questions and use the detected settings
  - default: `false`
