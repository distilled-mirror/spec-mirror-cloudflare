---
title: "Create"
description: "Register a domain. Billable and non-refundable — a successful registration charges the account's default payment method. Input fields are extension-specific: they come from `GET /registrar/extensions/{name}` at run time. Humans can run `create <domain> --help` and use prompts. Pass contacts as an inline JSON object with `--contacts`. Agents should call with `--dry-run --body '<json>'`: incomplete input returns structured `missingFields` with paths, choices, labels, and acknowledgement text without submitting. Retain the other input, collect the missing values, and repeat the dry run before checking availability and creating with explicit confirmation. Inspect unfinished workflows with `cf registrar registrations get-registration-status <domain>`."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create

```sh
cf registrar registrations create [domain-name] [--<field> ...] [options]
```

Register a domain. Billable and non-refundable — a successful registration charges the account's default payment method. Input fields are extension-specific: they come from `GET /registrar/extensions/{name}` at run time. Humans can run `create <domain> --help` and use prompts. Pass contacts as an inline JSON object with `--contacts`. Agents should call with `--dry-run --body '<json>'`: incomplete input returns structured `missingFields` with paths, choices, labels, and acknowledgement text without submitting. Retain the other input, collect the missing values, and repeat the dry run before checking availability and creating with explicit confirmation. Inspect unfinished workflows with `cf registrar registrations get-registration-status <domain>`.

## Arguments

- `<domain-name>` (string, optional) — Fully qualified domain name to register, e.g. example.travel

## Options

- `--extension` (string, optional) — Extension whose registration schema to use (default: derived from the domain)
- `--prefer` (string, optional) — Set the Prefer header, e.g. `respond-async` to skip the synchronous wait
- `--force` (boolean, optional) — Skip the registration confirmation prompt
- `--contacts` (string, optional) — Registrant contacts as an inline JSON object. The object becomes the request's `contacts` field.
- `--body` (string, optional) — Inline JSON request body. Use instead of the per-extension fields. With `dry-run`, incomplete input returns structured `missingFields`; rerun with the completed body.
- `--dry-run` (boolean, optional) — Validate and show what would happen without executing
- `--help` (boolean, optional) — Show help, including this extension's input flags
