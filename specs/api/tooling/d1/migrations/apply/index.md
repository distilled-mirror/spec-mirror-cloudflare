---
title: "Apply"
description: "Apply any unapplied D1 migrations. Creates the bookkeeping table if absent, diffs the migration files under --dir against what the table records, and applies the rest in numeric order. Wire-compatible with `wrangler d1 migrations apply`: same table shape, same --dir-relative recorded names, same ordering. The database must be identified by ID; names and binding names are not accepted."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Apply

```sh
cf d1 migrations apply <database> [--dir <path>] [--pattern <glob>] [--table <name>]
```

Apply any unapplied D1 migrations. Creates the bookkeeping table if absent, diffs the migration files under --dir against what the table records, and applies the rest in numeric order. Wire-compatible with `wrangler d1 migrations apply`: same table shape, same --dir-relative recorded names, same ordering. The database must be identified by ID; names and binding names are not accepted.

## Arguments

- `<database>` (string, required) — D1 database ID

## Options

- `--dir` (string, optional) — Directory containing migration files (default: ./migrations)
- `--pattern` (string, optional) — Glob for discovering migration files. Defaults to "<dir>/*.sql"; Drizzle's nested layout uses "<dir>/*/migration.sql"
- `--table` (string, optional) — Table recording applied migrations; must use Wrangler's bookkeeping schema (default: d1_migrations)
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
