---
title: "Deploy"
description: "Deploy a Worker Preview"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Deploy

```sh
cf previews deploy [directory] [options]
```

Deploy a Worker Preview

## Arguments

- `<directory>` (string, optional) — Directory containing prebuilt static assets. Use only for assets-only projects; projects with server-side code require a delegated build.

## Options

- `--preview-name` (string, optional) — Preview name. Defaults to the current CI or Git branch; required if no branch is available.
- `--prebuilt` (boolean, optional) — Use existing Preview Build Output Specification files without building
  - default: `false`
- `--worker` (string, optional) — Name of the Worker in the Build Output to use (defaults to the default Worker)
- `--secrets-file` (string, optional) — Path to a file containing secrets to upload with the Preview deployment (JSON or .env format). Dotenv values expand $VAR and ${VAR} using process environment values and earlier file values; process environment values override file values, including empty values. Only declared file keys are uploaded. Only use trusted dotenv secrets files: they can read and upload any process environment value. Escape literal dollar signs with \$ or use JSON.
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
