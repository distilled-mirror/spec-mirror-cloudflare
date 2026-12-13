---
title: "Create"
description: "Upload a new Worker Version without deploying it"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create

```sh
cf workers versions create [directory] [options]
```

Upload a new Worker Version without deploying it

## Arguments

- `<directory>` (string, optional) — Directory containing prebuilt static assets. Use only for assets-only projects; projects with server-side code require a delegated build.

## Options

- `--prebuilt` (boolean, optional) — Deploy existing Build Output Specification files without building
  - default: `false`
- `--tag` (string, optional) — A tag to associate with this Worker Version
- `--message` (string, optional) — A message to associate with this Worker Version
- `--secrets-file` (string, optional) — Path to a file containing secrets to upload with the version (JSON or .env format). Dotenv values expand $VAR and ${VAR} using process environment values and earlier file values; process environment values override file values, including empty values. Only declared file keys are uploaded. Only use trusted dotenv secrets files: they can read and upload any process environment value. Escape literal dollar signs with \$ or use JSON.
- `--dry-run` (boolean, optional) — Build a project and run checks without actually uploading the Worker
  - default: `false`
- `--worker` (string, optional) — Name of the Worker in the Build Output to use (defaults to the default Worker)
- `--preview-alias` (string, optional) — Preview alias for this Worker Version
