---
title: "Get event count"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get event count

Path: API Reference › Observability

`GET /accounts/{account_id}/workers/observability/usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/usage`

Event counts and sizes broken down by dataset and service, bucketed by day, for up to 90 days. The top-level events field is the sum of all breakdown counts.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`usage.get.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `from` (`usage.get.query.from`; string, required) — Unix timestamp in milliseconds for the start of the range.
  - minLength: `1`
- `to` (`usage.get.query.to`; string, required) — Unix timestamp in milliseconds for the end of the range.
  - minLength: `1`
- `tz` (`usage.get.query.tz`; string, optional) — IANA timezone used to align daily bins to local midnight (e.g. 'America/Chicago'). Defaults to UTC.
  - maxLength: `64` · minLength: `1` · example: `"America/Chicago"`
- `includeZoneNames` (`usage.get.query.includeZoneNames`; string, optional) — Group Cloudflare Traces by zone and return available zone names.
  - one of `"true"`, `"false"`

## Code samples

### cf CLI

```cf
cf o11y usage \
    --from <from> \
    --to <to>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "from=$FROM" \
    --url-query "to=$TO"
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
    "breakdown": [
      {
        "bin": "string",
        "count": 0,
        "dataset": "string",
        "eventSize": 0,
        "resourceType": "zone",
        "service": "string"
      }
    ],
    "events": 0
  },
  "success": true
}
```

- `errors` (`usage.get.response.200.errors`; array of object, required)
  - `message` (`usage.get.response.200.errors.message`; string, required)
- `messages` (`usage.get.response.200.messages`; array of object, required)
  - `message` (`usage.get.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`usage.get.response.200.result`; object, required)
  - `breakdown` (`usage.get.response.200.result.breakdown`; array of object, required) — Event counts and sizes grouped by dataset and service, bucketed by day.
    - `bin` (`usage.get.response.200.result.breakdown.bin`; string, required) — UTC timestamp for the start of the bucket. Bucket boundaries follow the requested tz.
    - `count` (`usage.get.response.200.result.breakdown.count`; number, required) — ABR-adjusted event count for this bucket.
    - `dataset` (`usage.get.response.200.result.breakdown.dataset`; string, required) — Dataset name (e.g. 'workers', 'queues').
    - `eventSize` (`usage.get.response.200.result.breakdown.eventSize`; number, required) — ABR-adjusted total event size in bytes for this bucket.
    - `service` (`usage.get.response.200.result.breakdown.service`; string, required) — Worker, service or zone name. Empty when the name is unavailable.
    - `resourceType` (`usage.get.response.200.result.breakdown.resourceType`; string, optional)
      - one of `"zone"`
  - `events` (`usage.get.response.200.result.events`; number, required) — Total ABR-adjusted event count for the period — sum of all breakdown bins.
- `success` (`usage.get.response.200.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Bad Request"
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

- `errors` (`usage.get.response.400.errors`; array of object, required)
  - `message` (`usage.get.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`usage.get.response.400.errors.detail`; string, optional)
- `messages` (`usage.get.response.400.messages`; array of object, required)
  - `message` (`usage.get.response.400.messages.message`; string, required)
- `success` (`usage.get.response.400.success`; boolean, required)
  - one of `false`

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

- `errors` (`usage.get.response.401.errors`; array of object, required)
  - `message` (`usage.get.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`usage.get.response.401.errors.detail`; string, optional)
- `messages` (`usage.get.response.401.messages`; array of object, required)
  - `message` (`usage.get.response.401.messages.message`; string, required)
- `success` (`usage.get.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Forbidden"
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

- `errors` (`usage.get.response.403.errors`; array of object, required)
  - `message` (`usage.get.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`usage.get.response.403.errors.detail`; string, optional)
- `messages` (`usage.get.response.403.messages`; array of object, required)
  - `message` (`usage.get.response.403.messages.message`; string, required)
- `success` (`usage.get.response.403.success`; boolean, required)
  - one of `false`

### 429

Too many requests

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Too many requests"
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

- `errors` (`usage.get.response.429.errors`; array of object, required)
  - `message` (`usage.get.response.429.errors.message`; string, required)
    - one of `"Too many requests"`
  - `detail` (`usage.get.response.429.errors.detail`; string, optional)
- `messages` (`usage.get.response.429.messages`; array of object, required)
  - `message` (`usage.get.response.429.messages.message`; string, required)
- `success` (`usage.get.response.429.success`; boolean, required)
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

- `errors` (`usage.get.response.500.errors`; array of object, required)
  - `message` (`usage.get.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`usage.get.response.500.errors.detail`; string, optional)
- `messages` (`usage.get.response.500.messages`; array of object, required)
  - `message` (`usage.get.response.500.messages.message`; string, required)
- `success` (`usage.get.response.500.success`; boolean, required)
  - one of `false`

### 504

Gateway timeout

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Gateway timeout"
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

- `errors` (`usage.get.response.504.errors`; array of object, required)
  - `message` (`usage.get.response.504.errors.message`; string, required)
    - one of `"Gateway timeout"`
  - `detail` (`usage.get.response.504.errors.detail`; string, optional)
- `messages` (`usage.get.response.504.messages`; array of object, required)
  - `message` (`usage.get.response.504.messages.message`; string, required)
- `success` (`usage.get.response.504.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/methods/usage/index.md
