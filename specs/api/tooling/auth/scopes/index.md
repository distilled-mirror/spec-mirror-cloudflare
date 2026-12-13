---
title: "Scopes"
description: "Show the OAuth scopes granted to the current login, by product"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Scopes

```sh
cf auth scopes [product] [options]
```

Show the OAuth scopes granted to the current login, by product

## Arguments

- `<product>` (string, optional) — Show the granted permissions in product areas matching this name, such as dns or developer

## Options

- `--all` (boolean, optional) — Show every granted permission, grouped by product
  - default: `false`
- `--filter` (string, optional) — Show the granted permissions whose scope contains this term
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
