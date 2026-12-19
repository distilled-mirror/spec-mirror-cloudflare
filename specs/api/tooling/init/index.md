---
title: "Init"
description: "Create a new Cloudflare project or set up an existing one"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Init

```sh
cf init [directory] [options]
```

Create a new Cloudflare project or set up an existing one

## Arguments

- `<directory>` (string, optional) — Directory to initialize; created when missing. Use . for the current directory. If omitted, defaults to the Worker name with --from-worker; otherwise prompts.

## Options

- `--from-worker` (string, optional) — Download an existing Worker by name without deploying
- `--install` (boolean, optional) — Install dependencies after creating a new project (use --no-install to skip)
  - default: `true`
- `--package-manager` (string, optional) — Package manager for a new project (prompts when interactive)
  - allowed: `"npm"`, `"pnpm"`, `"yarn"`, `"bun"`
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
