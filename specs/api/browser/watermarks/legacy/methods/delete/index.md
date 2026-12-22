---
title: "Delete a watermark"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a watermark

> **Deprecated.**

Path: API Reference › Browser › Watermarks › Legacy

`DELETE /accounts/{account_id}/browser-isolation/watermarks/{watermarkId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-isolation/watermarks/{watermarkId}`

Permanently delete a watermark. Fails with 409 if any Gateway isolate rule still references it.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteWatermarkDeprecated.path.account_id`; string, required) — Account identifier tag
- `watermarkId` (`deleteWatermarkDeprecated.path.watermarkId`; string, required) — Watermark UUID
  - format: `uuid`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-isolation/watermarks/$WATERMARKID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Watermark deleted successfully

#### Example

```json
{
  "result": {
    "deleted": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  },
  "success": true
}
```

- `result` (`deleteWatermarkDeprecated.response.200.result`; object, required)
  - `deleted` (`deleteWatermarkDeprecated.response.200.result.deleted`; boolean, required)
  - `id` (`deleteWatermarkDeprecated.response.200.result.id`; string, required)
    - format: `uuid`
- `success` (`deleteWatermarkDeprecated.response.200.success`; boolean, required)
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

- `errors` (`deleteWatermarkDeprecated.response.400.errors`; array of object, required)
  - `code` (`deleteWatermarkDeprecated.response.400.errors.code`; number, required)
  - `message` (`deleteWatermarkDeprecated.response.400.errors.message`; string, required)
- `success` (`deleteWatermarkDeprecated.response.400.success`; boolean, required)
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

- `errors` (`deleteWatermarkDeprecated.response.401.errors`; array of object, required)
  - `code` (`deleteWatermarkDeprecated.response.401.errors.code`; number, required)
  - `message` (`deleteWatermarkDeprecated.response.401.errors.message`; string, required)
- `success` (`deleteWatermarkDeprecated.response.401.success`; boolean, required)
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

- `errors` (`deleteWatermarkDeprecated.response.403.errors`; array of object, required)
  - `code` (`deleteWatermarkDeprecated.response.403.errors.code`; number, required)
  - `message` (`deleteWatermarkDeprecated.response.403.errors.message`; string, required)
- `success` (`deleteWatermarkDeprecated.response.403.success`; boolean, required)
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

- `errors` (`deleteWatermarkDeprecated.response.404.errors`; array of object, required)
  - `code` (`deleteWatermarkDeprecated.response.404.errors.code`; number, required)
  - `message` (`deleteWatermarkDeprecated.response.404.errors.message`; string, required)
- `success` (`deleteWatermarkDeprecated.response.404.success`; boolean, required)
  - one of `false`

### 409

Watermark is still used by Gateway rules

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

- `errors` (`deleteWatermarkDeprecated.response.409.errors`; array of object, required)
  - `code` (`deleteWatermarkDeprecated.response.409.errors.code`; number, required)
  - `message` (`deleteWatermarkDeprecated.response.409.errors.message`; string, required)
- `success` (`deleteWatermarkDeprecated.response.409.success`; boolean, required)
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

- `errors` (`deleteWatermarkDeprecated.response.422.errors`; array of object, required)
  - `code` (`deleteWatermarkDeprecated.response.422.errors.code`; number, required)
  - `message` (`deleteWatermarkDeprecated.response.422.errors.message`; string, required)
- `success` (`deleteWatermarkDeprecated.response.422.success`; boolean, required)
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

- `errors` (`deleteWatermarkDeprecated.response.500.errors`; array of object, required)
  - `code` (`deleteWatermarkDeprecated.response.500.errors.code`; number, required)
  - `message` (`deleteWatermarkDeprecated.response.500.errors.message`; string, required)
- `success` (`deleteWatermarkDeprecated.response.500.success`; boolean, required)
  - one of `false`

### 503

Gateway rules could not be checked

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

Headers:

- `Retry-After` (`deleteWatermarkDeprecated.response.503.header.Retry-After`; string, required) — Seconds to wait before retrying

Body:

- `errors` (`deleteWatermarkDeprecated.response.503.errors`; array of object, required)
  - `code` (`deleteWatermarkDeprecated.response.503.errors.code`; number, required)
  - `message` (`deleteWatermarkDeprecated.response.503.errors.message`; string, required)
- `success` (`deleteWatermarkDeprecated.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser/watermarks/legacy/methods/delete/index.md
