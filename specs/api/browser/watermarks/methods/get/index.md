---
title: "Get a specific watermark"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a specific watermark

Path: API Reference › Browser › Watermarks

`GET /accounts/{account_id}/browser-isolation/watermarks/{watermarkId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-isolation/watermarks/{watermarkId}`

Returns details for a specific watermark including the base64-encoded logo.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getWatermark.path.account_id`; string, required) — Account identifier tag
- `watermarkId` (`getWatermark.path.watermarkId`; string, required) — Watermark UUID
  - format: `uuid`

## Query parameters

- `include_logo` (`getWatermark.query.include_logo`; string, optional) — Include base64-encoded logo in response (default: false)
  - one of `"true"`, `"false"` · default: `"false"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-isolation/watermarks/$WATERMARKID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Watermark details

#### Example

```json
{
  "result": {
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
  },
  "success": true
}
```

- `result` (`getWatermark.response.200.result`; object, required)
  - `created_at` (`getWatermark.response.200.result.created_at`; string, required) — ISO 8601 timestamp
    - format: `date-time`
  - `etag` (`getWatermark.response.200.result.etag`; string, required) — ETag for optimistic concurrency control
  - `id` (`getWatermark.response.200.result.id`; string, required) — Watermark UUID
    - format: `uuid`
  - `metadata` (`getWatermark.response.200.result.metadata`; object, required)
    - `logo` (`getWatermark.response.200.result.metadata.logo`; object, required, nullable) — Logo metadata (null if no logo)
      - `format` (`getWatermark.response.200.result.metadata.logo.format`; string, required) — Logo format (e.g., png)
      - `height` (`getWatermark.response.200.result.metadata.logo.height`; integer, required) — Logo height in pixels
      - `size` (`getWatermark.response.200.result.metadata.logo.size`; integer, required) — Logo file size in bytes
      - `width` (`getWatermark.response.200.result.metadata.logo.width`; integer, required) — Logo width in pixels
    - `opacity` (`getWatermark.response.200.result.metadata.opacity`; integer, required) — Opacity percentage (1-100)
      - maximum: `100` · minimum: `1`
    - `rotation` (`getWatermark.response.200.result.metadata.rotation`; integer, required) — Rotation angle in degrees (0-45)
      - maximum: `45` · minimum: `0`
  - `name` (`getWatermark.response.200.result.name`; string, required) — Display name for the watermark
  - `updated_at` (`getWatermark.response.200.result.updated_at`; string, required) — ISO 8601 timestamp
    - format: `date-time`
  - `logo` (`getWatermark.response.200.result.logo`; string, optional) — Base64-encoded logo image (only when include_logo=true)
  - `text` (`getWatermark.response.200.result.text`; string, optional) — Text template with placeholders like {{user.id}}
- `success` (`getWatermark.response.200.success`; boolean, required)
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

- `errors` (`getWatermark.response.400.errors`; array of object, required)
  - `code` (`getWatermark.response.400.errors.code`; number, required)
  - `message` (`getWatermark.response.400.errors.message`; string, required)
- `success` (`getWatermark.response.400.success`; boolean, required)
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

- `errors` (`getWatermark.response.401.errors`; array of object, required)
  - `code` (`getWatermark.response.401.errors.code`; number, required)
  - `message` (`getWatermark.response.401.errors.message`; string, required)
- `success` (`getWatermark.response.401.success`; boolean, required)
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

- `errors` (`getWatermark.response.403.errors`; array of object, required)
  - `code` (`getWatermark.response.403.errors.code`; number, required)
  - `message` (`getWatermark.response.403.errors.message`; string, required)
- `success` (`getWatermark.response.403.success`; boolean, required)
  - one of `false`

### 404

Not Found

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

- `errors` (`getWatermark.response.404.errors`; array of object, required)
  - `code` (`getWatermark.response.404.errors.code`; number, required)
  - `message` (`getWatermark.response.404.errors.message`; string, required)
- `success` (`getWatermark.response.404.success`; boolean, required)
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

- `errors` (`getWatermark.response.422.errors`; array of object, required)
  - `code` (`getWatermark.response.422.errors.code`; number, required)
  - `message` (`getWatermark.response.422.errors.message`; string, required)
- `success` (`getWatermark.response.422.success`; boolean, required)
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

- `errors` (`getWatermark.response.500.errors`; array of object, required)
  - `code` (`getWatermark.response.500.errors.code`; number, required)
  - `message` (`getWatermark.response.500.errors.message`; string, required)
- `success` (`getWatermark.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser/watermarks/methods/get/index.md
