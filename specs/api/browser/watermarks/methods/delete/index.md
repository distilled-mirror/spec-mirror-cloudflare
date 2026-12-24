---
title: "Delete a watermark"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a watermark

Path: API Reference › Browser › Watermarks

`DELETE /accounts/{account_id}/browser/watermarks/{watermarkId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser/watermarks/{watermarkId}`

Permanently delete a watermark. Fails with 409 if any Gateway isolate rule still references it.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteWatermark.path.account_id`; string, required) — Account identifier tag
- `watermarkId` (`deleteWatermark.path.watermarkId`; string, required) — Watermark UUID
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf browser watermarks delete <watermarkId>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser/watermarks/$WATERMARKID \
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

- `result` (`deleteWatermark.response.200.result`; object, required)
  - `deleted` (`deleteWatermark.response.200.result.deleted`; boolean, required)
  - `id` (`deleteWatermark.response.200.result.id`; string, required)
    - format: `uuid`
- `success` (`deleteWatermark.response.200.success`; boolean, required)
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

- `errors` (`deleteWatermark.response.400.errors`; array of object, required)
  - `code` (`deleteWatermark.response.400.errors.code`; number, required)
  - `message` (`deleteWatermark.response.400.errors.message`; string, required)
- `success` (`deleteWatermark.response.400.success`; boolean, required)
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

- `errors` (`deleteWatermark.response.401.errors`; array of object, required)
  - `code` (`deleteWatermark.response.401.errors.code`; number, required)
  - `message` (`deleteWatermark.response.401.errors.message`; string, required)
- `success` (`deleteWatermark.response.401.success`; boolean, required)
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

- `errors` (`deleteWatermark.response.403.errors`; array of object, required)
  - `code` (`deleteWatermark.response.403.errors.code`; number, required)
  - `message` (`deleteWatermark.response.403.errors.message`; string, required)
- `success` (`deleteWatermark.response.403.success`; boolean, required)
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

- `errors` (`deleteWatermark.response.404.errors`; array of object, required)
  - `code` (`deleteWatermark.response.404.errors.code`; number, required)
  - `message` (`deleteWatermark.response.404.errors.message`; string, required)
- `success` (`deleteWatermark.response.404.success`; boolean, required)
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

- `errors` (`deleteWatermark.response.409.errors`; array of object, required)
  - `code` (`deleteWatermark.response.409.errors.code`; number, required)
  - `message` (`deleteWatermark.response.409.errors.message`; string, required)
- `success` (`deleteWatermark.response.409.success`; boolean, required)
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

- `errors` (`deleteWatermark.response.422.errors`; array of object, required)
  - `code` (`deleteWatermark.response.422.errors.code`; number, required)
  - `message` (`deleteWatermark.response.422.errors.message`; string, required)
- `success` (`deleteWatermark.response.422.success`; boolean, required)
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

- `errors` (`deleteWatermark.response.500.errors`; array of object, required)
  - `code` (`deleteWatermark.response.500.errors.code`; number, required)
  - `message` (`deleteWatermark.response.500.errors.message`; string, required)
- `success` (`deleteWatermark.response.500.success`; boolean, required)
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

- `Retry-After` (`deleteWatermark.response.503.header.Retry-After`; string, required) — Seconds to wait before retrying

Body:

- `errors` (`deleteWatermark.response.503.errors`; array of object, required)
  - `code` (`deleteWatermark.response.503.errors.code`; number, required)
  - `message` (`deleteWatermark.response.503.errors.message`; string, required)
- `success` (`deleteWatermark.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser/watermarks/methods/delete/index.md
