---
title: "Push"
description: "Push an existing local Docker image to Cloudflare's managed registry."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Push

```sh
cf containers push --tag <name:tag>
```

Push an existing local Docker image to Cloudflare's managed registry.

## Options

- `--tag` (string, required) — Tag of the local image to push
- `--path-to-docker` (string, optional) — Path to the Docker binary if it is not on PATH
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
