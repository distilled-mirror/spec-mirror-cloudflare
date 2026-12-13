---
title: "Delete"
description: "Delete an image tag in the Cloudflare managed registry."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete

```sh
cf containers images delete <image:tag> [--force]
```

Delete an image tag in the Cloudflare managed registry.

## Arguments

- `<image>` (string, required) — Image and tag to delete, of the form IMAGE:TAG

## Options

- `--force` (boolean, optional) — Skip the deletion confirmation prompt
  - default: `false`
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
