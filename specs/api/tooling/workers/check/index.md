---
title: "Check"
description: "Profile a Worker's startup performance locally using Build Output Specification files."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check

```sh
cf workers check [--outfile <path>] [--prebuilt] [--worker <name>]
```

Profile a Worker's startup performance locally using Build Output Specification files.

## Options

- `--outfile` (string, optional) — Output file for the startup CPU profile
  - default: `"worker-startup.cpuprofile"`
- `--prebuilt` (boolean, optional) — Use existing Build Output Specification files without building
  - default: `false`
- `--worker` (string, optional) — Name of the Worker in the Build Output to use (defaults to the default Worker)
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
