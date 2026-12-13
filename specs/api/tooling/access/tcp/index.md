---
title: "Tcp"
description: "Proxy a TCP connection through Access. The command is also available as ssh, rdp, and smb."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Tcp

```sh
cf access tcp [options]
```

Proxy a TCP connection through Access. The command is also available as ssh, rdp, and smb.

## Options

- `--hostname` (string, required) — Hostname of the Access application
- `--destination` (string, optional) — Destination address of the target server
- `--url` (string, optional) — Local host and port to forward to the Cloudflare edge
- `--header` (string, optional) — Additional request header; repeat for multiple headers
- `--service-token-id` (string, optional) — Access service token ID
- `--service-token-secret` (string, optional) — Access service token secret
- `--log-level` (string, optional) — cloudflared log level
  - allowed: `"trace"`, `"debug"`, `"info"`, `"warn"`, `"error"`, `"fatal"`, `"panic"`, `"disabled"`
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
