---
title: "Deploy"
description: "Deploy a directory of static assets as a Pages deployment."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Deploy

```sh
cf pages deploy [directory]
```

Deploy a directory of static assets as a Pages deployment.

## Arguments

- `<directory>` (string, optional) — Pages build output directory (not deployed by cf)

## Options

- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
