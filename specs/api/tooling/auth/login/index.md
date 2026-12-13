---
title: "Login"
description: "Authenticate with Cloudflare"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Login

```sh
cf auth login [options]
```

Authenticate with Cloudflare

## Options

- `--force` (boolean, optional) — Force re-authentication even if already logged in
  - default: `false`
- `--browser` (boolean, optional) — Open the authorization link in a browser (use --no-browser to print it instead)
  - default: `true`
- `--device` (boolean, optional) — Use OAuth device authorization (use --no-device for the localhost callback flow)
  - default: `true`
- `--scopes` (string, optional) — The set of OAuth scopes to request
- `--use-keyring` (boolean, optional) — Encrypt OAuth credentials using the OS keychain (default when available; persisted across invocations; use --no-use-keyring to disable)
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
