---
title: "Get usage limit status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get usage limit status

Path: API Reference › Observability › Usage Limit

`GET /accounts/{account_id}/observability/usage/limit`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/usage/limit`

Whether Workers Observability is keeping fewer of the account's events, because it passed its daily limit or for another reason, and what that limit is. Daily limits reset at 00:00 UTC; paid accounts are brought back in stages over the following hours.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`observability.usage_limit.get.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf observability usage-limit get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/usage/limit \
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
    "limit": {
      "daily": 0,
      "unit": "events"
    },
    "plan": "free",
    "resets_at": "2026-10-30T00:00:00.000Z",
    "sample_rate": 0.01,
    "status": "normal"
  },
  "success": true
}
```

- `errors` (`observability.usage_limit.get.response.200.errors`; array of object, required)
  - `message` (`observability.usage_limit.get.response.200.errors.message`; string, required)
- `messages` (`observability.usage_limit.get.response.200.messages`; array of object, required)
  - `message` (`observability.usage_limit.get.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`observability.usage_limit.get.response.200.result`; object, required)
  - `limit` (`observability.usage_limit.get.response.200.result.limit`; object, required) — The plan's daily limit.
    - `daily` (`observability.usage_limit.get.response.200.result.limit.daily`; number, required) — The plan's daily limit, in events or bytes as given by unit, counted from 00:00 UTC.
    - `unit` (`observability.usage_limit.get.response.200.result.limit.unit`; string, required) — The unit the daily limit is counted in.
      - one of `"events"`, `"bytes"`
  - `plan` (`observability.usage_limit.get.response.200.result.plan`; string, required) — free: the account has no Workers Paid or Enterprise plan. paid: it has one of them.
    - one of `"free"`, `"paid"`
  - `resets_at` (`observability.usage_limit.get.response.200.result.resets_at`; string, required, nullable) — When a limited free account starts keeping events again, at the daily limit reset. null otherwise, including for paid accounts, which are brought back in stages.
    - format: `date-time` · example: `"2026-10-30T00:00:00.000Z"`
  - `sample_rate` (`observability.usage_limit.get.response.200.result.sample_rate`; number, required) — Share of the account's events being kept, from 0 to 1.
    - maximum: `1` · minimum: `0` · example: `0.01`
  - `status` (`observability.usage_limit.get.response.200.result.status`; string, required) — Whether telemetry is being dropped, and why. More values may be added; treat unknown values like normal. - normal: every event is kept. - limited: the account passed its daily limit and keeps only sample_rate of its events. A free account keeps none until resets_at; a paid one keeps about 10 events a second and is brought back in stages after 00:00 UTC. - restricted: the account keeps only sample_rate of its events for another reason. Contact support.
    - one of `"normal"`, `"limited"`, `"restricted"`
- `success` (`observability.usage_limit.get.response.200.success`; boolean, required)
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

- `errors` (`observability.usage_limit.get.response.401.errors`; array of object, required)
  - `message` (`observability.usage_limit.get.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`observability.usage_limit.get.response.401.errors.detail`; string, optional)
- `messages` (`observability.usage_limit.get.response.401.messages`; array of object, required)
  - `message` (`observability.usage_limit.get.response.401.messages.message`; string, required)
- `success` (`observability.usage_limit.get.response.401.success`; boolean, required)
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

- `errors` (`observability.usage_limit.get.response.403.errors`; array of object, required)
  - `message` (`observability.usage_limit.get.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`observability.usage_limit.get.response.403.errors.detail`; string, optional)
- `messages` (`observability.usage_limit.get.response.403.messages`; array of object, required)
  - `message` (`observability.usage_limit.get.response.403.messages.message`; string, required)
- `success` (`observability.usage_limit.get.response.403.success`; boolean, required)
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

- `errors` (`observability.usage_limit.get.response.429.errors`; array of object, required)
  - `message` (`observability.usage_limit.get.response.429.errors.message`; string, required)
    - one of `"Too many requests"`
  - `detail` (`observability.usage_limit.get.response.429.errors.detail`; string, optional)
- `messages` (`observability.usage_limit.get.response.429.messages`; array of object, required)
  - `message` (`observability.usage_limit.get.response.429.messages.message`; string, required)
- `success` (`observability.usage_limit.get.response.429.success`; boolean, required)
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

- `errors` (`observability.usage_limit.get.response.500.errors`; array of object, required)
  - `message` (`observability.usage_limit.get.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`observability.usage_limit.get.response.500.errors.detail`; string, optional)
- `messages` (`observability.usage_limit.get.response.500.messages`; array of object, required)
  - `message` (`observability.usage_limit.get.response.500.messages.message`; string, required)
- `success` (`observability.usage_limit.get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/usage-limit/methods/get/index.md
