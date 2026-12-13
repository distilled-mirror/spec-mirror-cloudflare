---
title: "Deploy"
description: "Deploy a Worker, static site, or full-stack application to Cloudflare"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Deploy

```sh
cf deploy [directory] [options]
```

Deploy a Worker, static site, or full-stack application to Cloudflare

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
- `--provision` (boolean, optional) — Automatically provision resources for bindings that need them
  - default: `true`
- `--force` (boolean, optional) — Replace an active Worker traffic split without prompting and allow upload in CI despite conflicting remote Worker changes
  - default: `false`
- `--dispatch-namespace` (string, optional) — Name of a dispatch namespace to deploy the Worker to (Workers for Platforms)
- `--containers-rollout` (string, optional) — Rollout strategy for Container changes. Immediate rolls out to all instances in one step; none leaves deployed Containers unchanged.
  - allowed: `"immediate"`, `"gradual"`, `"none"`
- `--durable-objects-code-update-mode` (string, optional) — How to apply Durable Object code updates. `immediate` resets active objects and applies the new code right away. `deferred` lets active objects keep running their current code until they hibernate or the maximum delay passes.
  - allowed: `"immediate"`, `"deferred"`
- `--durable-objects-code-update-max-delay` (number, optional) — Maximum number of seconds, up to 86400, that an active Durable Object can keep running its current code before it resets and adopts the new code. Only valid with `deferred`. When omitted, the default maximum delay applies.
