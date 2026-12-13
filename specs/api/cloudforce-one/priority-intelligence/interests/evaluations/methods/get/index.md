---
title: "Get a persisted account-interest evaluation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a persisted account-interest evaluation

Path: API Reference › Cloudforce One › Priority Intelligence › Interests › Evaluations

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/evaluations/{evaluation_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/evaluations/{evaluation_id}`

Returns a previously completed live account-interest evaluation by ID. The evaluation must belong to this account.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirInterestEvaluationGet.path.account_id`; string, required) — Account ID
  - minLength: `1`
- `evaluation_id` (`get_PirInterestEvaluationGet.path.evaluation_id`; string, required) — Evaluation UUID
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence interests evaluations get <evaluation-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/interests/evaluations/$EVALUATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Persisted evaluation

### 404

Evaluation not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/interests/evaluations/methods/get/index.md
