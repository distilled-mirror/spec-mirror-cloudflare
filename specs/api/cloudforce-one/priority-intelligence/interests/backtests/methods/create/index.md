---
title: "Backtest account-interest change detection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Backtest account-interest change detection

Path: API Reference › Cloudforce One › Priority Intelligence › Interests › Backtests

`POST /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/backtests`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/backtests`

Uses bounded full-span top-N candidates and daily event-date buckets. Results are conservative rather than an exact historical replay.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_PirInterestBacktestCreate.path.account_id`; string, required) — Account ID
  - minLength: `1`

## Request body

- `as_of` (`post_PirInterestBacktestCreate.as_of`; string, optional)
  - format: `date-time`
- `backtest_days` (`post_PirInterestBacktestCreate.backtest_days`; integer, optional)
  - maximum: `90` · minimum: `1` · default: `30`
- `candidate_limit` (`post_PirInterestBacktestCreate.candidate_limit`; integer, optional)
  - maximum: `100` · minimum: `1`
- `dataset_ids` (`post_PirInterestBacktestCreate.dataset_ids`; array of string, optional)
  - minLength: `1`
- `emerging_min_current_count` (`post_PirInterestBacktestCreate.emerging_min_current_count`; integer, optional)
  - maximum: `100000` · minimum: `1`
- `established_min_absolute_delta` (`post_PirInterestBacktestCreate.established_min_absolute_delta`; integer, optional)
  - maximum: `100000` · minimum: `1`
- `established_min_prior_count` (`post_PirInterestBacktestCreate.established_min_prior_count`; integer, optional)
  - maximum: `100000` · minimum: `1`
- `established_min_relative_delta` (`post_PirInterestBacktestCreate.established_min_relative_delta`; number, optional, nullable)
  - maximum: `100` · minimum: `0`
- `window_days` (`post_PirInterestBacktestCreate.window_days`; integer, optional)
  - maximum: `30` · minimum: `1` · default: `7`

## Example request

```json
{
  "as_of": "2019-08-24T14:15:22Z",
  "backtest_days": 30,
  "candidate_limit": 1,
  "dataset_ids": [
    "string"
  ],
  "emerging_min_current_count": 1,
  "established_min_absolute_delta": 1,
  "established_min_prior_count": 1,
  "established_min_relative_delta": 100,
  "window_days": 7
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence interests backtests create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/interests/backtests \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Completed account-interest backtest

### 400

Invalid or over-limit backtest parameters


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/interests/backtests/methods/create/index.md
