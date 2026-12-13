---
title: "Run"
description: "Run inference on a Workers AI model. The request body is model-specific: fetch the model's input schema with `cf ai get-model-schema --model <id>` (or `cf ai run <model> --help`) to discover its fields, then pass them as flags or as a single JSON payload via --body. `cf ai models list` enumerates the models this account can run."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run

```sh
cf ai run <model-name> [--<model-field> ...] [options]
```

Run inference on a Workers AI model. The request body is model-specific: fetch the model's input schema with `cf ai get-model-schema --model <id>` (or `cf ai run <model> --help`) to discover its fields, then pass them as flags or as a single JSON payload via --body. `cf ai models list` enumerates the models this account can run.

## Arguments

- `<model-name>` (string, required) — Model ID, e.g. @cf/meta/llama-3.1-8b-instruct

## Options

- `--body` (string, optional) — Inline JSON request body. Use instead of the model's input flags.
- `--dry-run` (boolean, optional) — Validate and show what would happen without executing
- `--help` (boolean, optional) — Show help, including this model's input flags
