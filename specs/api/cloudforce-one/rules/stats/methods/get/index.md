---
title: "Get dashboard stats"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get dashboard stats

Path: API Reference › Cloudforce One › Rules › Stats

`GET /accounts/{account_id}/cloudforce-one/rules/stats`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/stats`

Get statistics about rules for the dashboard.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-get-rule-stats.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules stats get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/stats \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Dashboard statistics.

#### Example

```json
{
  "pending_approvals": 5,
  "rules_by_namespace": {
    "yara/dns_record": 12,
    "yara/workers": 30
  },
  "total_rules": 42
}
```

- `pending_approvals` (`cloudforce-one-get-rule-stats.response.200.pending_approvals`; number, required)
  - example: `5`
- `rules_by_namespace` (`cloudforce-one-get-rule-stats.response.200.rules_by_namespace`; map of number, required)
  - example: `{"yara/dns_record":12,"yara/workers":30}`
- `total_rules` (`cloudforce-one-get-rule-stats.response.200.total_rules`; number, required)
  - example: `42`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-rule-stats.response.401.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/stats/methods/get/index.md
