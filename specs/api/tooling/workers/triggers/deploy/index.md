---
title: "Deploy"
description: "Apply triggers (Routes, Workflows, Cron triggers etc.)"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Deploy

```sh
cf workers triggers deploy [options]
```

Apply triggers (Routes, Workflows, Cron triggers etc.)

## Options

- `--prebuilt` (boolean, optional) — Use existing Build Output Specification files without building
  - default: `false`
- `--dry-run` (boolean, optional) — Run checks without applying triggers
  - default: `false`
- `--worker` (string, optional) — Name of the Worker in the Build Output to use (defaults to the default Worker)
