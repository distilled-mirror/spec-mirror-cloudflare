---
title: "Create"
description: "Create a new empty D1 migration file, numbered one above the highest existing migration. Entirely local — takes no database, needs no credentials and makes no network calls. If an ORM manages your migrations, use its own generator instead; for Drizzle, use `drizzle-kit generate`."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create

```sh
cf d1 migrations create <message> [--dir <path>] [--pattern <glob>]
```

Create a new empty D1 migration file, numbered one above the highest existing migration. Entirely local — takes no database, needs no credentials and makes no network calls. If an ORM manages your migrations, use its own generator instead; for Drizzle, use `drizzle-kit generate`.

## Arguments

- `<message>` (string, required) — Describes what the migration does

## Options

- `--dir` (string, optional) — Directory containing migration files (default: ./migrations)
- `--pattern` (string, optional) — Glob the new file must match, so `apply` will pick it up
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
