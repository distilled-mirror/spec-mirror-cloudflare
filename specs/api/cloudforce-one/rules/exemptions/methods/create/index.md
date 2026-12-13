---
title: "Add patterns to exemption rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add patterns to exemption rules

Path: API Reference › Cloudforce One › Rules › Exemptions

`POST /accounts/{account_id}/cloudforce-one/rules/exemptions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/exemptions`

Add regex patterns to per-account exemption rules (union semantics). Missing keys leave that type untouched; duplicates are silently deduped.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-add-account-exemptions.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `namespace` (`cloudforce-one-add-account-exemptions.namespace`; array of string, optional)
  - minLength: `1`
- `tag_match` (`cloudforce-one-add-account-exemptions.tag_match`; array of string, optional)
  - minLength: `1`
- `worker_name` (`cloudforce-one-add-account-exemptions.worker_name`; array of string, optional)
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
cf cloudforce-one rules exemptions create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/exemptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Full exemption state after the union.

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

- `namespace` (`cloudforce-one-add-account-exemptions.response.200.namespace`; array of string, required)
  - example: `["^test-.*$"]`
- `tag_match` (`cloudforce-one-add-account-exemptions.response.200.tag_match`; array of string, required)
  - example: `["^staging-.*$"]`
- `worker_name` (`cloudforce-one-add-account-exemptions.response.200.worker_name`; array of string, required)
  - example: `["^demo-.*$"]`

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-add-account-exemptions.response.400.error`; string, required)
  - example: `"Not found"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-add-account-exemptions.response.401.error`; string, required)
  - example: `"Not found"`

### 403

Forbidden.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-add-account-exemptions.response.403.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/exemptions/methods/create/index.md
