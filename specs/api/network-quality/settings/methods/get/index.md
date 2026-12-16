---
title: "Get account Network Quality Test settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account Network Quality Test settings

Path: API Reference › Network Quality › Settings

`GET /accounts/{account_id}/networkquality/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/networkquality/settings`

Returns Network Quality Test settings for an account.

Accepted token permissions (at least one required): `Network Quality Read`, `Network Quality Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`network-quality-get-settings.path.account_id`; string, required) — Cloudflare account identifier.
  - pattern: `^[0-9a-f]{32}$` · example: `"0123456789abcdef0123456789abcdef"`

## Code samples

### cf CLI

```cf
cf network-quality settings get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/networkquality/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Current settings

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "enabled": true,
    "updated_at": "2026-01-01T00:00:00.000Z"
  },
  "success": true
}
```

- `errors` (`network-quality-get-settings.response.200.errors`; array of string, required)
  - example: `[]`
- `messages` (`network-quality-get-settings.response.200.messages`; array of string, required)
  - example: `[]`
- `result` (`network-quality-get-settings.response.200.result`; object, required)
  - `enabled` (`network-quality-get-settings.response.200.result.enabled`; boolean, required)
    - example: `true`
  - `updated_at` (`network-quality-get-settings.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2026-01-01T00:00:00.000Z"`
- `success` (`network-quality-get-settings.response.200.success`; boolean, required)
  - one of `true`

### 403

Account is not entitled to Network Quality Test

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`network-quality-get-settings.response.403.errors`; array of object, required)
  - `code` (`network-quality-get-settings.response.403.errors.code`; number, required)
  - `message` (`network-quality-get-settings.response.403.errors.message`; string, required)
  - `path` (`network-quality-get-settings.response.403.errors.path`; array of string, optional)
- `messages` (`network-quality-get-settings.response.403.messages`; array of string, required)
  - example: `[]`
- `result` (`network-quality-get-settings.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`network-quality-get-settings.response.403.success`; boolean, required)
  - one of `false`

### 503

Account access could not be verified

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`network-quality-get-settings.response.503.errors`; array of object, required)
  - `code` (`network-quality-get-settings.response.503.errors.code`; number, required)
  - `message` (`network-quality-get-settings.response.503.errors.message`; string, required)
  - `path` (`network-quality-get-settings.response.503.errors.path`; array of string, optional)
- `messages` (`network-quality-get-settings.response.503.messages`; array of string, required)
  - example: `[]`
- `result` (`network-quality-get-settings.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`network-quality-get-settings.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/network-quality/settings/methods/get/index.md
