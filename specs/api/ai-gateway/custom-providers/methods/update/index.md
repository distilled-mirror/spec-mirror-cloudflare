---
title: "Update a custom provider"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a custom provider

Path: API Reference › AI Gateway › Custom Providers

`PATCH /accounts/{account_id}/ai-gateway/custom-providers/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/custom-providers/{id}`

Updates the specified fields of a custom provider. Changes clear cached entries for the provider.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-update-account-provider.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `id` (`aig-config-update-account-provider.path.id`; string, required)
  - format: `uuid`

## Request body

- `base_url` (`aig-config-update-account-provider.base_url`; string, optional)
  - format: `uri`
- `beta` (`aig-config-update-account-provider.beta`; boolean, optional)
- `curl_example` (`aig-config-update-account-provider.curl_example`; string, optional)
- `description` (`aig-config-update-account-provider.description`; string, optional)
- `enable` (`aig-config-update-account-provider.enable`; boolean, optional)
- `headers` (`aig-config-update-account-provider.headers`; string, optional) — JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.
  - maxLength: `8192`
- `js_example` (`aig-config-update-account-provider.js_example`; string, optional)
- `link` (`aig-config-update-account-provider.link`; string, optional)
- `logo` (`aig-config-update-account-provider.logo`; string, optional)
- `name` (`aig-config-update-account-provider.name`; string, optional)
- `position` (`aig-config-update-account-provider.position`; integer, optional)
- `slug` (`aig-config-update-account-provider.slug`; string, optional)
  - pattern: `^[a-zA-Z0-9_-]+$`

## Example request

```json
{
  "base_url": "http://example.com",
  "beta": true,
  "curl_example": "string",
  "description": "string",
  "enable": true,
  "headers": "string",
  "js_example": "string",
  "link": "string",
  "logo": "string",
  "name": "string",
  "position": 0,
  "slug": "string"
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway custom-providers update <id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/custom-providers/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Returns the updated Object

#### Example

```json
{
  "result": {
    "base_url": "http://example.com",
    "beta": true,
    "created_at": "2019-08-24T14:15:22Z",
    "curl_example": "string",
    "description": "string",
    "enable": true,
    "headers": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "js_example": "string",
    "link": "string",
    "logo": "string",
    "modified_at": "2019-08-24T14:15:22Z",
    "name": "string",
    "position": 0,
    "slug": "string"
  },
  "success": true
}
```

- `result` (`aig-config-update-account-provider.response.200.result`; object, required)
  - `base_url` (`aig-config-update-account-provider.response.200.result.base_url`; string, required)
    - format: `uri`
  - `created_at` (`aig-config-update-account-provider.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`aig-config-update-account-provider.response.200.result.id`; string, required)
    - format: `uuid`
  - `modified_at` (`aig-config-update-account-provider.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-update-account-provider.response.200.result.name`; string, required)
  - `slug` (`aig-config-update-account-provider.response.200.result.slug`; string, required)
    - pattern: `^[a-zA-Z0-9_-]+$`
  - `beta` (`aig-config-update-account-provider.response.200.result.beta`; boolean, optional)
  - `curl_example` (`aig-config-update-account-provider.response.200.result.curl_example`; string, optional)
  - `description` (`aig-config-update-account-provider.response.200.result.description`; string, optional)
  - `enable` (`aig-config-update-account-provider.response.200.result.enable`; boolean, optional)
  - `headers` (`aig-config-update-account-provider.response.200.result.headers`; string, optional) — JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.
    - maxLength: `8192`
  - `js_example` (`aig-config-update-account-provider.response.200.result.js_example`; string, optional)
  - `link` (`aig-config-update-account-provider.response.200.result.link`; string, optional)
  - `logo` (`aig-config-update-account-provider.response.200.result.logo`; string, optional)
  - `position` (`aig-config-update-account-provider.response.200.result.position`; integer, optional)
- `success` (`aig-config-update-account-provider.response.200.success`; boolean, required)

### 400

Input Validation Error

#### Example

```json
{
  "errors": [
    {
      "code": 7001,
      "message": "Input Validation Error",
      "path": [
        "body"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-update-account-provider.response.400.errors`; array of object, required)
  - `code` (`aig-config-update-account-provider.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-update-account-provider.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-update-account-provider.response.400.errors.path`; array of string, required)
- `success` (`aig-config-update-account-provider.response.400.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-update-account-provider.response.404.errors`; array of object, required)
  - `code` (`aig-config-update-account-provider.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-update-account-provider.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-update-account-provider.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-providers/methods/update/index.md
