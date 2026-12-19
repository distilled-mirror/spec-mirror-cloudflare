---
title: "Update a watermark"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a watermark

> **Deprecated.**

Path: API Reference › Browser › Watermarks › Legacy

`PUT /accounts/{account_id}/browser-isolation/watermarks/{watermarkId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-isolation/watermarks/{watermarkId}`

Replaces a watermark with the provided state. All metadata fields are required. Logo field absent means keep the existing logo; logo field present but empty/null means remove the logo; logo field present with a file means replace the logo. The watermark must have at least a logo or text.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateWatermarkDeprecated.path.account_id`; string, required) — Account identifier tag
- `watermarkId` (`updateWatermarkDeprecated.path.watermarkId`; string, required) — Watermark UUID
  - format: `uuid`

## Request body (multipart/form-data)

- `metadata` (`updateWatermarkDeprecated.metadata`; object, required) — Watermark fields, sent as a JSON-encoded part
  - `name` (`updateWatermarkDeprecated.metadata.name`; string, required) — Display name for the watermark
    - maxLength: `100` · minLength: `1`
  - `opacity` (`updateWatermarkDeprecated.metadata.opacity`; integer, required) — Opacity percentage (1-100)
    - maximum: `100` · minimum: `1`
  - `rotation` (`updateWatermarkDeprecated.metadata.rotation`; integer, required) — Rotation angle (0-45)
    - maximum: `45` · minimum: `0`
  - `text` (`updateWatermarkDeprecated.metadata.text`; string, optional) — Optional text template with placeholders
    - maxLength: `150`
- `logo` (`updateWatermarkDeprecated.logo`; string, optional) — Optional PNG logo file. Absent means preserve existing logo; present but empty/null means remove logo; present with a file means replace logo.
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

### 200

Watermark updated successfully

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

- `result` (`updateWatermarkDeprecated.response.200.result`; object, required)
  - `created_at` (`updateWatermarkDeprecated.response.200.result.created_at`; string, required) — ISO 8601 timestamp
    - format: `date-time`
  - `etag` (`updateWatermarkDeprecated.response.200.result.etag`; string, required) — ETag for optimistic concurrency control
  - `id` (`updateWatermarkDeprecated.response.200.result.id`; string, required) — Watermark UUID
    - format: `uuid`
  - `metadata` (`updateWatermarkDeprecated.response.200.result.metadata`; object, required)
    - `logo` (`updateWatermarkDeprecated.response.200.result.metadata.logo`; object, required, nullable) — Logo metadata (null if no logo)
      - `format` (`updateWatermarkDeprecated.response.200.result.metadata.logo.format`; string, required) — Logo format (e.g., png)
      - `height` (`updateWatermarkDeprecated.response.200.result.metadata.logo.height`; integer, required) — Logo height in pixels
      - `size` (`updateWatermarkDeprecated.response.200.result.metadata.logo.size`; integer, required) — Logo file size in bytes
      - `width` (`updateWatermarkDeprecated.response.200.result.metadata.logo.width`; integer, required) — Logo width in pixels
    - `opacity` (`updateWatermarkDeprecated.response.200.result.metadata.opacity`; integer, required) — Opacity percentage (1-100)
      - maximum: `100` · minimum: `1`
    - `rotation` (`updateWatermarkDeprecated.response.200.result.metadata.rotation`; integer, required) — Rotation angle in degrees (0-45)
      - maximum: `45` · minimum: `0`
  - `name` (`updateWatermarkDeprecated.response.200.result.name`; string, required) — Display name for the watermark
  - `updated_at` (`updateWatermarkDeprecated.response.200.result.updated_at`; string, required) — ISO 8601 timestamp
    - format: `date-time`
  - `logo` (`updateWatermarkDeprecated.response.200.result.logo`; string, optional) — Base64-encoded logo image (only when include_logo=true)
  - `text` (`updateWatermarkDeprecated.response.200.result.text`; string, optional) — Text template with placeholders like {{user.id}}
- `success` (`updateWatermarkDeprecated.response.200.success`; boolean, required)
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

- `errors` (`updateWatermarkDeprecated.response.400.errors`; array of object, required)
  - `code` (`updateWatermarkDeprecated.response.400.errors.code`; number, required)
  - `message` (`updateWatermarkDeprecated.response.400.errors.message`; string, required)
- `success` (`updateWatermarkDeprecated.response.400.success`; boolean, required)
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

- `errors` (`updateWatermarkDeprecated.response.401.errors`; array of object, required)
  - `code` (`updateWatermarkDeprecated.response.401.errors.code`; number, required)
  - `message` (`updateWatermarkDeprecated.response.401.errors.message`; string, required)
- `success` (`updateWatermarkDeprecated.response.401.success`; boolean, required)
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

- `errors` (`updateWatermarkDeprecated.response.403.errors`; array of object, required)
  - `code` (`updateWatermarkDeprecated.response.403.errors.code`; number, required)
  - `message` (`updateWatermarkDeprecated.response.403.errors.message`; string, required)
- `success` (`updateWatermarkDeprecated.response.403.success`; boolean, required)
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

- `errors` (`updateWatermarkDeprecated.response.404.errors`; array of object, required)
  - `code` (`updateWatermarkDeprecated.response.404.errors.code`; number, required)
  - `message` (`updateWatermarkDeprecated.response.404.errors.message`; string, required)
- `success` (`updateWatermarkDeprecated.response.404.success`; boolean, required)
  - one of `false`

### 412

Precondition Failed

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

- `errors` (`updateWatermarkDeprecated.response.412.errors`; array of object, required)
  - `code` (`updateWatermarkDeprecated.response.412.errors.code`; number, required)
  - `message` (`updateWatermarkDeprecated.response.412.errors.message`; string, required)
- `success` (`updateWatermarkDeprecated.response.412.success`; boolean, required)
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

- `errors` (`updateWatermarkDeprecated.response.422.errors`; array of object, required)
  - `code` (`updateWatermarkDeprecated.response.422.errors.code`; number, required)
  - `message` (`updateWatermarkDeprecated.response.422.errors.message`; string, required)
- `success` (`updateWatermarkDeprecated.response.422.success`; boolean, required)
  - one of `false`

### 428

Precondition Required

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

- `errors` (`updateWatermarkDeprecated.response.428.errors`; array of object, required)
  - `code` (`updateWatermarkDeprecated.response.428.errors.code`; number, required)
  - `message` (`updateWatermarkDeprecated.response.428.errors.message`; string, required)
- `success` (`updateWatermarkDeprecated.response.428.success`; boolean, required)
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

- `errors` (`updateWatermarkDeprecated.response.500.errors`; array of object, required)
  - `code` (`updateWatermarkDeprecated.response.500.errors.code`; number, required)
  - `message` (`updateWatermarkDeprecated.response.500.errors.message`; string, required)
- `success` (`updateWatermarkDeprecated.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser/watermarks/legacy/methods/replace/index.md
