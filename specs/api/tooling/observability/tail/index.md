---
title: "Tail"
description: "Stream live observability events as newline-delimited JSON. Select --all for all events, --worker for a deployed Worker, --zone for a zone and its subdomains, or --filters for matching observability events. Use --filters alone or with --worker or --zone. Filters accept an inline JSON object with filterCombination and filters. Conditions can be nested in groups. Run cf observability tail --help for filter shapes and examples. Worker events require Workers logs. Each user can run one live tail per Worker and one account live tail. Streaming connections use HTTPS_PROXY and NO_PROXY. --worker requires Worker metadata access. --zone requires Zone read access. Use cf o11y telemetry keys and cf o11y telemetry values to discover fields and values."
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Tail

```sh
cf observability tail [options]
```

Stream live observability events as newline-delimited JSON. Select --all for all events, --worker for a deployed Worker, --zone for a zone and its subdomains, or --filters for matching observability events. Use --filters alone or with --worker or --zone. Filters accept an inline JSON object with filterCombination and filters. Conditions can be nested in groups. Run cf observability tail --help for filter shapes and examples. Worker events require Workers logs. Each user can run one live tail per Worker and one account live tail. Streaming connections use HTTPS_PROXY and NO_PROXY. --worker requires Worker metadata access. --zone requires Zone read access. Use cf o11y telemetry keys and cf o11y telemetry values to discover fields and values.

## Options

- `--all` (boolean, optional) — Stream all observability events
- `--worker` (string, optional) — Deployed Worker script name
- `--filters` (string, optional) — Filters to narrow live tail events. Supports nested groups via kind: 'group'. Maximum nesting depth is 4. Provide as an inline JSON object. Shape: {"filterCombination": "and" | "or", "filters": [{...}]}.
- `--dry-run` (boolean, optional) — Preview the live tail request
  - default: `false`
