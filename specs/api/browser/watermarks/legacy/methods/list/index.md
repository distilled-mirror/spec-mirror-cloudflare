---
title: "List all watermarks for an account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all watermarks for an account

> **Deprecated.**

Path: API Reference › Browser › Watermarks › Legacy

`GET /accounts/{account_id}/browser-isolation/watermarks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-isolation/watermarks`

Returns a list of all watermarks for the specified account. Optionally include base64-encoded logos.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listWatermarksDeprecated.path.account_id`; string, required) — Account identifier tag

## Query parameters

- `include_logo` (`listWatermarksDeprecated.query.include_logo`; string, optional) — Include base64-encoded logo in response (default: false)
  - one of `"true"`, `"false"` · default: `"false"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-isolation/watermarks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of watermarks

#### Example

```json
{
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "etag": "string",
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "logo": "string",
      "metadata": {
        "logo": {
          "format": "string",
          "height": 0,
          "size": 0,
          "width": 0
        },
        "opacity": 1,
        "rotation": 45
      },
      "name": "string",
      "text": "string",
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ],
  "success": true
}
```

- `result` (`listWatermarksDeprecated.response.200.result`; array of object, required)
  - `created_at` (`listWatermarksDeprecated.response.200.result.created_at`; string, required) — ISO 8601 timestamp
    - format: `date-time`
  - `etag` (`listWatermarksDeprecated.response.200.result.etag`; string, required) — ETag for optimistic concurrency control
  - `id` (`listWatermarksDeprecated.response.200.result.id`; string, required) — Watermark UUID
    - format: `uuid`
  - `metadata` (`listWatermarksDeprecated.response.200.result.metadata`; object, required)
    - `logo` (`listWatermarksDeprecated.response.200.result.metadata.logo`; object, required, nullable) — Logo metadata (null if no logo)
      - `format` (`listWatermarksDeprecated.response.200.result.metadata.logo.format`; string, required) — Logo format (e.g., png)
      - `height` (`listWatermarksDeprecated.response.200.result.metadata.logo.height`; integer, required) — Logo height in pixels
      - `size` (`listWatermarksDeprecated.response.200.result.metadata.logo.size`; integer, required) — Logo file size in bytes
      - `width` (`listWatermarksDeprecated.response.200.result.metadata.logo.width`; integer, required) — Logo width in pixels
    - `opacity` (`listWatermarksDeprecated.response.200.result.metadata.opacity`; integer, required) — Opacity percentage (1-100)
      - maximum: `100` · minimum: `1`
    - `rotation` (`listWatermarksDeprecated.response.200.result.metadata.rotation`; integer, required) — Rotation angle in degrees (0-45)
      - maximum: `45` · minimum: `0`
  - `name` (`listWatermarksDeprecated.response.200.result.name`; string, required) — Display name for the watermark
  - `updated_at` (`listWatermarksDeprecated.response.200.result.updated_at`; string, required) — ISO 8601 timestamp
    - format: `date-time`
  - `logo` (`listWatermarksDeprecated.response.200.result.logo`; string, optional) — Base64-encoded logo image (only when include_logo=true)
  - `text` (`listWatermarksDeprecated.response.200.result.text`; string, optional) — Text template with placeholders like {{user.id}}
- `success` (`listWatermarksDeprecated.response.200.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`listWatermarksDeprecated.response.400.errors`; array of object, required)
  - `code` (`listWatermarksDeprecated.response.400.errors.code`; number, required)
  - `message` (`listWatermarksDeprecated.response.400.errors.message`; string, required)
- `success` (`listWatermarksDeprecated.response.400.success`; boolean, required)
  - one of `false`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`listWatermarksDeprecated.response.401.errors`; array of object, required)
  - `code` (`listWatermarksDeprecated.response.401.errors.code`; number, required)
  - `message` (`listWatermarksDeprecated.response.401.errors.message`; string, required)
- `success` (`listWatermarksDeprecated.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`listWatermarksDeprecated.response.403.errors`; array of object, required)
  - `code` (`listWatermarksDeprecated.response.403.errors.code`; number, required)
  - `message` (`listWatermarksDeprecated.response.403.errors.message`; string, required)
- `success` (`listWatermarksDeprecated.response.403.success`; boolean, required)
  - one of `false`

### 422

Unprocessable Entity

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`listWatermarksDeprecated.response.422.errors`; array of object, required)
  - `code` (`listWatermarksDeprecated.response.422.errors.code`; number, required)
  - `message` (`listWatermarksDeprecated.response.422.errors.message`; string, required)
- `success` (`listWatermarksDeprecated.response.422.success`; boolean, required)
  - one of `false`

### 500

Internal Server Error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`listWatermarksDeprecated.response.500.errors`; array of object, required)
  - `code` (`listWatermarksDeprecated.response.500.errors.code`; number, required)
  - `message` (`listWatermarksDeprecated.response.500.errors.message`; string, required)
- `success` (`listWatermarksDeprecated.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser/watermarks/legacy/methods/list/index.md
