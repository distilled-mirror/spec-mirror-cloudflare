---
title: "Delete"
description: "Delete a Worker and its associated versions and deployments. Container applications are only deleted with confirmation or --delete-containers."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete

```sh
cf workers delete [worker] [options]
```

Delete a Worker and its associated versions and deployments. Container applications are only deleted with confirmation or --delete-containers.

## Arguments

- `<worker>` (string, optional) — Identifier for the Worker, which can be ID or name.

## Options

- `--worker` (string, optional) — Identifier for the Worker, which can be ID or name.
- `--delete-with-references` (boolean, optional) — Delete the Worker even when other Workers still reference it. Service bindings in those Workers may be left broken. Durable Object namespaces implemented by the deleted Worker are deleted even if other Workers reference them.
- `--delete-containers` (boolean, optional) — Also delete Container applications owned by this Worker.
  - default: `false`
- `--dry-run` (boolean, optional) — Preview the deletion without making API requests.
  - default: `false`
- `--force` (boolean, optional) — Skip confirmation (useful in scripts and CI)
  - default: `false`
