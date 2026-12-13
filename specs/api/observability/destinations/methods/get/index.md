---
title: "Get Destination"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Destination

Path: API Reference › Observability › Destinations

`GET /accounts/{account_id}/workers/observability/destinations/{slug}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/destinations/{slug}`

Get a Workers Observability Telemetry Destination.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`destination.get.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `slug` (`destination.get.path.slug`; string, required) — The destination's slug, which is its name.

## Code samples

### cf CLI

```cf
cf o11y destinations get <slug>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/destinations/$SLUG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "Successful request"
    }
  ],
  "result": {
    "configuration": {
      "headers": {
        "property1": "string",
        "property2": "string"
      },
      "jobStatus": {
        "error_message": "string",
        "last_complete": "string",
        "last_error": "string"
      },
      "logpushDataset": "opentelemetry-traces",
      "type": "logpush",
      "url": "string"
    },
    "enabled": true,
    "name": "string",
    "scripts": [
      "string"
    ],
    "slug": "string"
  },
  "success": true
}
```

- `errors` (`destination.get.response.200.errors`; array of object, required)
  - `message` (`destination.get.response.200.errors.message`; string, required)
- `messages` (`destination.get.response.200.messages`; array of object, required)
  - `message` (`destination.get.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`destination.get.response.200.result`; object, required)
  - `configuration` (`destination.get.response.200.result.configuration`; object, required)
    - `headers` (`destination.get.response.200.result.configuration.headers`; map of string, required)
    - `jobStatus` (`destination.get.response.200.result.configuration.jobStatus`; object, required)
      - `error_message` (`destination.get.response.200.result.configuration.jobStatus.error_message`; string, required)
      - `last_complete` (`destination.get.response.200.result.configuration.jobStatus.last_complete`; string, required)
      - `last_error` (`destination.get.response.200.result.configuration.jobStatus.last_error`; string, required)
    - `logpushDataset` (`destination.get.response.200.result.configuration.logpushDataset`; any of, required)
      - any of the following:
        - `string`: one of `"opentelemetry-traces"`
        - `string`: one of `"opentelemetry-logs"`
        - `string`: one of `"opentelemetry-metrics"`
    - `type` (`destination.get.response.200.result.configuration.type`; string, required)
      - one of `"logpush"`
    - `url` (`destination.get.response.200.result.configuration.url`; string, required)
  - `enabled` (`destination.get.response.200.result.enabled`; boolean, required)
  - `name` (`destination.get.response.200.result.name`; string, required)
    - pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]$`
  - `scripts` (`destination.get.response.200.result.scripts`; array of string, required)
  - `slug` (`destination.get.response.200.result.slug`; string, required)
- `success` (`destination.get.response.200.success`; boolean, required)
  - one of `true`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Unauthorized"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`destination.get.response.401.errors`; array of object, required)
  - `message` (`destination.get.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`destination.get.response.401.errors.detail`; string, optional)
- `messages` (`destination.get.response.401.messages`; array of object, required)
  - `message` (`destination.get.response.401.messages.message`; string, required)
- `success` (`destination.get.response.401.success`; boolean, required)
  - one of `false`

### 404

Not found

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Not found"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`destination.get.response.404.errors`; array of object, required)
  - `message` (`destination.get.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`destination.get.response.404.errors.detail`; string, optional)
- `messages` (`destination.get.response.404.messages`; array of object, required)
  - `message` (`destination.get.response.404.messages.message`; string, required)
- `success` (`destination.get.response.404.success`; boolean, required)
  - one of `false`

### 500

Internal error

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Internal error"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`destination.get.response.500.errors`; array of object, required)
  - `message` (`destination.get.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`destination.get.response.500.errors.detail`; string, optional)
- `messages` (`destination.get.response.500.messages`; array of object, required)
  - `message` (`destination.get.response.500.messages.message`; string, required)
- `success` (`destination.get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/destinations/methods/get/index.md
