---
title: "Get exemption rules for an account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get exemption rules for an account

Path: API Reference › Cloudforce One › Rules › Exemptions

`GET /accounts/{account_id}/cloudforce-one/rules/exemptions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/exemptions`

Get all exemption rule patterns for the account, grouped by type.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-get-exemptions.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules exemptions get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/exemptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Exemption rules grouped by type.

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

- `namespace` (`cloudforce-one-get-exemptions.response.200.namespace`; array of string, required)
  - example: `["^test-.*$"]`
- `tag_match` (`cloudforce-one-get-exemptions.response.200.tag_match`; array of string, required)
  - example: `["^staging-.*$"]`
- `worker_name` (`cloudforce-one-get-exemptions.response.200.worker_name`; array of string, required)
  - example: `["^demo-.*$"]`

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-exemptions.response.400.error`; string, required)
  - example: `"Not found"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-exemptions.response.401.error`; string, required)
  - example: `"Not found"`

### 403

Forbidden.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-exemptions.response.403.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/exemptions/methods/get/index.md
