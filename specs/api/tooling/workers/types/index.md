---
title: "Types"
description: "Generate TypeScript declarations for a Worker defined in cloudflare.config.ts."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Types

```sh
cf workers types [--config <path>] [--output <path>] [--include-runtime <boolean>]
```

Generate TypeScript declarations for a Worker defined in cloudflare.config.ts.

## Options

- `--config` (string, optional) — Path to the Cloudflare configuration file
- `--output` (string, optional) — Output file path for generated types (default: .cloudflare/types/index.d.ts next to the config file)
- `--include-runtime` (boolean, optional) — Include Cloudflare Workers runtime types
  - default: `true`
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
