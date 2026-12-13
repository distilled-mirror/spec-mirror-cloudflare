---
title: "Update exemption rule patterns"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update exemption rule patterns

Path: API Reference › Cloudforce One › Rules › Exemptions

`PUT /accounts/{account_id}/cloudforce-one/rules/exemptions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/exemptions`

Replace existing exemption patterns with new values. Each key maps to an array of {old_pattern, new_pattern} entries. Missing keys leave that type untouched. Fails if any old pattern is not found or any new pattern already exists.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-update-account-exemptions.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `namespace` (`cloudforce-one-update-account-exemptions.namespace`; array of object, optional)
  - `new_pattern` (`cloudforce-one-update-account-exemptions.namespace.new_pattern`; string, required)
    - minLength: `1` · example: `"^test-.*$"`
  - `old_pattern` (`cloudforce-one-update-account-exemptions.namespace.old_pattern`; string, required)
    - minLength: `1` · example: `"^test-.*$"`
- `tag_match` (`cloudforce-one-update-account-exemptions.tag_match`; array of object, optional)
  - `new_pattern` (`cloudforce-one-update-account-exemptions.tag_match.new_pattern`; string, required)
    - minLength: `1` · example: `"^test-.*$"`
  - `old_pattern` (`cloudforce-one-update-account-exemptions.tag_match.old_pattern`; string, required)
    - minLength: `1` · example: `"^test-.*$"`
- `worker_name` (`cloudforce-one-update-account-exemptions.worker_name`; array of object, optional)
  - `new_pattern` (`cloudforce-one-update-account-exemptions.worker_name.new_pattern`; string, required)
    - minLength: `1` · example: `"^test-.*$"`
  - `old_pattern` (`cloudforce-one-update-account-exemptions.worker_name.old_pattern`; string, required)
    - minLength: `1` · example: `"^test-.*$"`

## Example request

```json
{
  "namespace": [
    {
      "new_pattern": "^test-.*$",
      "old_pattern": "^test-.*$"
    }
  ],
  "tag_match": [
    {
      "new_pattern": "^test-.*$",
      "old_pattern": "^test-.*$"
    }
  ],
  "worker_name": [
    {
      "new_pattern": "^test-.*$",
      "old_pattern": "^test-.*$"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules exemptions update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/exemptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Full exemption state after the updates.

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

- `namespace` (`cloudforce-one-update-account-exemptions.response.200.namespace`; array of string, required)
  - example: `["^test-.*$"]`
- `tag_match` (`cloudforce-one-update-account-exemptions.response.200.tag_match`; array of string, required)
  - example: `["^staging-.*$"]`
- `worker_name` (`cloudforce-one-update-account-exemptions.response.200.worker_name`; array of string, required)
  - example: `["^demo-.*$"]`

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-update-account-exemptions.response.400.error`; string, required)
  - example: `"Not found"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-update-account-exemptions.response.401.error`; string, required)
  - example: `"Not found"`

### 403

Forbidden.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-update-account-exemptions.response.403.error`; string, required)
  - example: `"Not found"`

### 404

Pattern not found.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-update-account-exemptions.response.404.error`; string, required)
  - example: `"Not found"`

### 409

New pattern already exists.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-update-account-exemptions.response.409.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/exemptions/methods/update/index.md
