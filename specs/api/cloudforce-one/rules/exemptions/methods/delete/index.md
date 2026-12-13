---
title: "Remove patterns from exemption rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove patterns from exemption rules

Path: API Reference › Cloudforce One › Rules › Exemptions

`DELETE /accounts/{account_id}/cloudforce-one/rules/exemptions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/exemptions`

Remove regex patterns from per-account exemption rules. Missing keys leave that type untouched; non-existent patterns are silently skipped.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-remove-account-exemptions.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `namespace` (`cloudforce-one-remove-account-exemptions.namespace`; array of string, optional)
  - minLength: `1`
- `tag_match` (`cloudforce-one-remove-account-exemptions.tag_match`; array of string, optional)
  - minLength: `1`
- `worker_name` (`cloudforce-one-remove-account-exemptions.worker_name`; array of string, optional)
  - minLength: `1`

## Example request

```json
{
  "namespace": [
    "^test-.*$"
  ],
  "tag_match": [
    "^test-.*$"
  ],
  "worker_name": [
    "^test-.*$"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules exemptions delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/exemptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Full exemption state after the subtraction.

#### Example

```json
{
  "namespace": [
    "^test-.*$"
  ],
  "tag_match": [
    "^staging-.*$"
  ],
  "worker_name": [
    "^demo-.*$"
  ]
}
```

- `namespace` (`cloudforce-one-remove-account-exemptions.response.200.namespace`; array of string, required)
  - example: `["^test-.*$"]`
- `tag_match` (`cloudforce-one-remove-account-exemptions.response.200.tag_match`; array of string, required)
  - example: `["^staging-.*$"]`
- `worker_name` (`cloudforce-one-remove-account-exemptions.response.200.worker_name`; array of string, required)
  - example: `["^demo-.*$"]`

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-remove-account-exemptions.response.400.error`; string, required)
  - example: `"Not found"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-remove-account-exemptions.response.401.error`; string, required)
  - example: `"Not found"`

### 403

Forbidden.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-remove-account-exemptions.response.403.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/exemptions/methods/delete/index.md
