---
title: "Internal route for testing signed URLs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Internal route for testing signed URLs

Path: API Reference › Signed URL

`GET /signed-url`

URL: `https://api.cloudflare.com/client/v4/signed-url`

Internal route for testing signed URLs.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/signed-url \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 400

Bad request.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`getSignedUrl.response.400.code`; integer, optional) — Error code.
- `errors` (`getSignedUrl.response.400.errors`; map of object, optional) — Errors.
- `message` (`getSignedUrl.response.400.message`; string, optional) — Error message.
- `status` (`getSignedUrl.response.400.status`; string, optional) — Error name.

### 403

Forbidden.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`getSignedUrl.response.403.code`; integer, optional) — Error code.
- `errors` (`getSignedUrl.response.403.errors`; map of object, optional) — Errors.
- `message` (`getSignedUrl.response.403.message`; string, optional) — Error message.
- `status` (`getSignedUrl.response.403.status`; string, optional) — Error name.

### 404

Resource not found.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`getSignedUrl.response.404.code`; integer, optional) — Error code.
- `errors` (`getSignedUrl.response.404.errors`; map of object, optional) — Errors.
- `message` (`getSignedUrl.response.404.message`; string, optional) — Error message.
- `status` (`getSignedUrl.response.404.status`; string, optional) — Error name.

### 429

Rate limit exceeded.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`getSignedUrl.response.429.code`; integer, optional) — Error code.
- `errors` (`getSignedUrl.response.429.errors`; map of object, optional) — Errors.
- `message` (`getSignedUrl.response.429.message`; string, optional) — Error message.
- `status` (`getSignedUrl.response.429.status`; string, optional) — Error name.

### 500

Default error response.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`getSignedUrl.response.500.code`; integer, optional) — Error code.
- `errors` (`getSignedUrl.response.500.errors`; map of object, optional) — Errors.
- `message` (`getSignedUrl.response.500.message`; string, optional) — Error message.
- `status` (`getSignedUrl.response.500.status`; string, optional) — Error name.

### 2XX

Successful response.


Source: https://docs.cf-api-docs.workers.dev/api/signed-url/methods/get/index.md
