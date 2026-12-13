---
title: "List"
description: "List unapplied D1 migrations as JSON. Applies nothing."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List

```sh
cf d1 migrations list <database> [--dir <path>] [--pattern <glob>] [--table <name>]
```

List unapplied D1 migrations as JSON. Applies nothing.

## Arguments

- `<database>` (string, required) — D1 database ID

## Options

- `--dir` (string, optional) — Directory containing migration files (default: ./migrations)
- `--pattern` (string, optional) — Glob for discovering migration files. Defaults to "<dir>/*.sql"
- `--table` (string, optional) — Table recording applied migrations; must use Wrangler's bookkeeping schema (default: d1_migrations)
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
