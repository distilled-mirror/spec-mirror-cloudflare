---
title: "Build"
description: "Build a Container image from a Dockerfile."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Build

```sh
cf containers build <path> --tag <name:tag> [--push]
```

Build a Container image from a Dockerfile.

## Arguments

- `<path>` (string, required) — Directory containing the Dockerfile to build

## Options

- `--tag` (string, required) — Name and optional tag for the built image
- `--push` (boolean, optional) — Push the built image to Cloudflare's managed registry
  - default: `false`
- `--path-to-docker` (string, optional) — Path to the Docker binary if it is not on PATH
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
