---
title: "Test an email rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Test an email rule

Path: API Reference › Cloudforce One › Rules › Email

`POST /accounts/{account_id}/cloudforce-one/rules/structured/{id}/test`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/structured/{id}/test`

Test a structured email rule against sample email JSON.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-test-email-rule.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`cloudforce-one-test-email-rule.path.id`; string, required) — The unique identifier for the rule.
  - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`

## Request body

- `sample_json` (`cloudforce-one-test-email-rule.sample_json`; string, required)
  - maxLength: `16777216` · minLength: `1`

## Example request

```json
{
  "sample_json": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules email test <id> \
    --sample-json <sample-json>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/structured/$ID/test \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"sample_json":"<sample_json>"}'
```

## Responses

### 200

Test result.

#### Example

```json
{
  "error": "string",
  "matched": true,
  "rules": [
    "string"
  ]
}
```

- `matched` (`cloudforce-one-test-email-rule.response.200.matched`; boolean, required)
- `rules` (`cloudforce-one-test-email-rule.response.200.rules`; array of string, required)
- `error` (`cloudforce-one-test-email-rule.response.200.error`; string, optional)

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-test-email-rule.response.400.error`; string, required)
  - example: `"Not found"`

### 404

Rule not found.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-test-email-rule.response.404.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/email/methods/test/index.md
