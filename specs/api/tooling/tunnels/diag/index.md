---
title: "Diag"
description: "Create a diagnostic report from a local cloudflared instance."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Diag

```sh
cf tunnels diag [options]
```

Create a diagnostic report from a local cloudflared instance.

## Options

- `--metrics` (string, optional) — Metrics server address for the cloudflared instance
- `--diag-container-id` (string, optional) — Container ID or name to collect logs from
- `--diag-pod-id` (string, optional) — Kubernetes pod to collect logs from
- `--no-diag-logs` (boolean, optional) — Exclude logs
- `--no-diag-metrics` (boolean, optional) — Exclude metrics
- `--no-diag-network` (boolean, optional) — Exclude network diagnostics
- `--no-diag-runtime` (boolean, optional) — Exclude runtime information
- `--no-diag-system` (boolean, optional) — Exclude system information
- `--dry-run` (boolean, optional) — Parse arguments and show the command without executing it
  - default: `false`
