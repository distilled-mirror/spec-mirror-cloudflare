---
title: "Evaluate recent event-dated changes for account interests"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Evaluate recent event-dated changes for account interests

Path: API Reference › Cloudforce One › Priority Intelligence › Interests › Evaluations

`POST /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/evaluations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/evaluations`

Compares the trailing event-date window with the preceding window. Results are precision-gated to enabled account interests. Late ingestion can cause an older event to appear in a later evaluation, so results describe changes in event-dated intelligence rather than exact adversary-activity timing.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_PirInterestEvaluationCreate.path.account_id`; string, required) — Account ID
  - minLength: `1`

## Request body

- `as_of` (`post_PirInterestEvaluationCreate.as_of`; string, optional)
  - format: `date-time`
- `candidate_limit` (`post_PirInterestEvaluationCreate.candidate_limit`; integer, optional)
  - maximum: `100` · minimum: `1`
- `dataset_ids` (`post_PirInterestEvaluationCreate.dataset_ids`; array of string, optional)
  - minLength: `1`
- `emerging_min_current_count` (`post_PirInterestEvaluationCreate.emerging_min_current_count`; integer, optional)
  - maximum: `100000` · minimum: `1`
- `established_min_absolute_delta` (`post_PirInterestEvaluationCreate.established_min_absolute_delta`; integer, optional)
  - maximum: `100000` · minimum: `1`
- `established_min_prior_count` (`post_PirInterestEvaluationCreate.established_min_prior_count`; integer, optional)
  - maximum: `100000` · minimum: `1`
- `established_min_relative_delta` (`post_PirInterestEvaluationCreate.established_min_relative_delta`; number, optional, nullable)
  - maximum: `100` · minimum: `0`
- `window_days` (`post_PirInterestEvaluationCreate.window_days`; integer, optional)
  - maximum: `30` · minimum: `1` · default: `7`

## Example request

```json
{
  "as_of": "2019-08-24T14:15:22Z",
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
cf cloudforce-one priority-intelligence interests evaluations create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/interests/evaluations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Completed account-interest evaluation

### 400

Invalid evaluation parameters


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/interests/evaluations/methods/create/index.md
