---
title: "Get managed rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get managed rules

Path: API Reference › Cloudforce One › Rules › Managed

`GET /accounts/{account_id}/cloudforce-one/rules/managed`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/managed`

Get DFP managed rule metadata (name and description) from YARA rules.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-get-managed-rules.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules managed get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/managed \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Managed rules metadata.

#### Example

```json
{
  "metadata": {
    "fetched_at": "string",
    "total_rules": 0
  },
  "rules": [
    {
      "description": "string",
      "name": "string"
    }
  ]
}
```

- `metadata` (`cloudforce-one-get-managed-rules.response.200.metadata`; object, required)
  - `fetched_at` (`cloudforce-one-get-managed-rules.response.200.metadata.fetched_at`; string, required)
  - `total_rules` (`cloudforce-one-get-managed-rules.response.200.metadata.total_rules`; number, required)
- `rules` (`cloudforce-one-get-managed-rules.response.200.rules`; array of object, required)
  - `description` (`cloudforce-one-get-managed-rules.response.200.rules.description`; string, required)
  - `name` (`cloudforce-one-get-managed-rules.response.200.rules.name`; string, required)

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-managed-rules.response.401.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/managed/methods/get/index.md
