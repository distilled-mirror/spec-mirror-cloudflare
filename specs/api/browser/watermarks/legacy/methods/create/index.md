---
title: "Create a new watermark"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new watermark

> **Deprecated.**

Path: API Reference › Browser › Watermarks › Legacy

`POST /accounts/{account_id}/browser-isolation/watermarks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-isolation/watermarks`

Creates a new watermark with text and/or a logo image. Logo must be PNG format, 200KB max, 100-700px dimensions.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createWatermarkDeprecated.path.account_id`; string, required) — Account identifier tag

## Request body (multipart/form-data)

- `metadata` (`createWatermarkDeprecated.metadata`; object, required) — Watermark fields, sent as a JSON-encoded part
  - `name` (`createWatermarkDeprecated.metadata.name`; string, required) — Display name for the watermark
    - maxLength: `100` · minLength: `1`
  - `opacity` (`createWatermarkDeprecated.metadata.opacity`; integer, required) — Opacity percentage (1-100)
    - maximum: `100` · minimum: `1`
  - `rotation` (`createWatermarkDeprecated.metadata.rotation`; integer, required) — Rotation angle (0-45)
    - maximum: `45` · minimum: `0`
  - `text` (`createWatermarkDeprecated.metadata.text`; string, optional) — Optional text template with placeholders
    - maxLength: `150`
- `logo` (`createWatermarkDeprecated.logo`; string, optional) — Optional PNG logo file
  - format: `binary`

## Example request

```text
{
  "logo": "<logo>",
  "metadata": {
    "name": "string",
    "opacity": 1,
    "rotation": 45,
    "text": "string"
  }
}
```

## Responses

### 201

Watermark created successfully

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

- `result` (`createWatermarkDeprecated.response.201.result`; object, required)
  - `created_at` (`createWatermarkDeprecated.response.201.result.created_at`; string, required) — ISO 8601 timestamp
    - format: `date-time`
  - `etag` (`createWatermarkDeprecated.response.201.result.etag`; string, required) — ETag for optimistic concurrency control
  - `id` (`createWatermarkDeprecated.response.201.result.id`; string, required) — Watermark UUID
    - format: `uuid`
  - `metadata` (`createWatermarkDeprecated.response.201.result.metadata`; object, required)
    - `logo` (`createWatermarkDeprecated.response.201.result.metadata.logo`; object, required, nullable) — Logo metadata (null if no logo)
      - `format` (`createWatermarkDeprecated.response.201.result.metadata.logo.format`; string, required) — Logo format (e.g., png)
      - `height` (`createWatermarkDeprecated.response.201.result.metadata.logo.height`; integer, required) — Logo height in pixels
      - `size` (`createWatermarkDeprecated.response.201.result.metadata.logo.size`; integer, required) — Logo file size in bytes
      - `width` (`createWatermarkDeprecated.response.201.result.metadata.logo.width`; integer, required) — Logo width in pixels
    - `opacity` (`createWatermarkDeprecated.response.201.result.metadata.opacity`; integer, required) — Opacity percentage (1-100)
      - maximum: `100` · minimum: `1`
    - `rotation` (`createWatermarkDeprecated.response.201.result.metadata.rotation`; integer, required) — Rotation angle in degrees (0-45)
      - maximum: `45` · minimum: `0`
  - `name` (`createWatermarkDeprecated.response.201.result.name`; string, required) — Display name for the watermark
  - `updated_at` (`createWatermarkDeprecated.response.201.result.updated_at`; string, required) — ISO 8601 timestamp
    - format: `date-time`
  - `logo` (`createWatermarkDeprecated.response.201.result.logo`; string, optional) — Base64-encoded logo image (only when include_logo=true)
  - `text` (`createWatermarkDeprecated.response.201.result.text`; string, optional) — Text template with placeholders like {{user.id}}
- `success` (`createWatermarkDeprecated.response.201.success`; boolean, required)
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

- `errors` (`createWatermarkDeprecated.response.400.errors`; array of object, required)
  - `code` (`createWatermarkDeprecated.response.400.errors.code`; number, required)
  - `message` (`createWatermarkDeprecated.response.400.errors.message`; string, required)
- `success` (`createWatermarkDeprecated.response.400.success`; boolean, required)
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

- `errors` (`createWatermarkDeprecated.response.401.errors`; array of object, required)
  - `code` (`createWatermarkDeprecated.response.401.errors.code`; number, required)
  - `message` (`createWatermarkDeprecated.response.401.errors.message`; string, required)
- `success` (`createWatermarkDeprecated.response.401.success`; boolean, required)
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

- `errors` (`createWatermarkDeprecated.response.403.errors`; array of object, required)
  - `code` (`createWatermarkDeprecated.response.403.errors.code`; number, required)
  - `message` (`createWatermarkDeprecated.response.403.errors.message`; string, required)
- `success` (`createWatermarkDeprecated.response.403.success`; boolean, required)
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

- `errors` (`createWatermarkDeprecated.response.422.errors`; array of object, required)
  - `code` (`createWatermarkDeprecated.response.422.errors.code`; number, required)
  - `message` (`createWatermarkDeprecated.response.422.errors.message`; string, required)
- `success` (`createWatermarkDeprecated.response.422.success`; boolean, required)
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

- `errors` (`createWatermarkDeprecated.response.500.errors`; array of object, required)
  - `code` (`createWatermarkDeprecated.response.500.errors.code`; number, required)
  - `message` (`createWatermarkDeprecated.response.500.errors.message`; string, required)
- `success` (`createWatermarkDeprecated.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser/watermarks/legacy/methods/create/index.md
