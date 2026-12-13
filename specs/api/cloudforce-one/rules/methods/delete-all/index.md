---
title: "Delete all rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete all rules

Path: API Reference › Cloudforce One › Rules

`DELETE /accounts/{account_id}/cloudforce-one/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules`

Delete all rules in an account.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-delete-all-rules.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules delete-all
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

All rules deleted.

#### Example

```json
{
  "deleted": 10
}
```

- `deleted` (`cloudforce-one-delete-all-rules.response.200.deleted`; number, required)
  - example: `10`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-delete-all-rules.response.401.error`; string, required)
  - example: `"Not found"`

### 409

Bulk delete blocked because email rules require individual approval.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-delete-all-rules.response.409.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/methods/delete-all/index.md
