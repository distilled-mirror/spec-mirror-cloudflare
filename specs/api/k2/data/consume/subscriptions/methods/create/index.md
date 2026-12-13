---
title: "Create subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create subscription

Path: API Reference › K2 › Data › Consume › Subscriptions

`POST /subscriptions`

URL: `https://api.cloudflare.com/client/v4/subscriptions`

Send to the stream's `endpoint`, `https://<stream_id>.k2.cloudflarestorage.com`. Create a subscription, which reads the stream from its own position. Creating a subscription with an existing name returns the existing subscription. A stream can have up to 100 subscriptions. Requires an API token with K2 consume permission.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Request body

_Required._

- `name` (`postK2Subscriptions.name`; string, required) — Specifies the name of the subscription. Creating a subscription with an existing name returns the existing subscription.
  - pattern: `^[A-Za-z0-9_-]{1,128}$` · example: `"orders_processor"`
- `start_at` (`postK2Subscriptions.start_at`; object, required)
  - `type` (`postK2Subscriptions.start_at.type`; string, required) — Starts at the oldest retained record or at the end of the stream.
    - one of `"earliest"`, `"latest"`

## Example request

```json
{
  "name": "orders_processor",
  "start_at": {
    "type": "earliest"
  }
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/subscriptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"orders_processor","start_at":{"type":"earliest"}}'
```

## Responses

### 200

Indicates the created or existing subscription.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "id": "7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"
  },
  "success": true
}
```

- `errors` (`postK2Subscriptions.response.200.errors`; array of object, required)
  - `message` (`postK2Subscriptions.response.200.errors.message`; string, required)
  - `code` (`postK2Subscriptions.response.200.errors.code`; integer, optional)
- `messages` (`postK2Subscriptions.response.200.messages`; array of object, required)
  - `message` (`postK2Subscriptions.response.200.messages.message`; string, required)
  - `code` (`postK2Subscriptions.response.200.messages.code`; integer, optional)
- `result` (`postK2Subscriptions.response.200.result`; object, required)
  - `id` (`postK2Subscriptions.response.200.result.id`; string, required) — Specifies the ID of the subscription.
    - pattern: `^[a-f0-9]{32}$` · example: `"7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"`
- `success` (`postK2Subscriptions.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an invalid request, a missing stream, the subscription limit, or failed authorization.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`postK2Subscriptions.response.4XX.errors`; array of object, required)
  - `message` (`postK2Subscriptions.response.4XX.errors.message`; string, required)
  - `code` (`postK2Subscriptions.response.4XX.errors.code`; integer, optional)
- `messages` (`postK2Subscriptions.response.4XX.messages`; array of object, required)
  - `message` (`postK2Subscriptions.response.4XX.messages.message`; string, required)
  - `code` (`postK2Subscriptions.response.4XX.messages.code`; integer, optional)
- `result` (`postK2Subscriptions.response.4XX.result`; object, required, nullable)
- `success` (`postK2Subscriptions.response.4XX.success`; boolean, required)
  - one of `false`

### 5XX

Indicates a server error. Retry with backoff when the error is retryable.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`postK2Subscriptions.response.5XX.errors`; array of object, required)
  - `message` (`postK2Subscriptions.response.5XX.errors.message`; string, required)
  - `code` (`postK2Subscriptions.response.5XX.errors.code`; integer, optional)
- `messages` (`postK2Subscriptions.response.5XX.messages`; array of object, required)
  - `message` (`postK2Subscriptions.response.5XX.messages.message`; string, required)
  - `code` (`postK2Subscriptions.response.5XX.messages.code`; integer, optional)
- `result` (`postK2Subscriptions.response.5XX.result`; object, required, nullable)
- `success` (`postK2Subscriptions.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/k2/data/consume/subscriptions/methods/create/index.md
