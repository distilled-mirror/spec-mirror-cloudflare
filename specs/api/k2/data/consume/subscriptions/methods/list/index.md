---
title: "List subscriptions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List subscriptions

Path: API Reference › K2 › Data › Consume › Subscriptions

`GET /subscriptions`

URL: `https://api.cloudflare.com/client/v4/subscriptions`

Send to the stream's `endpoint`, `https://<stream_id>.k2.cloudflarestorage.com`. List the subscriptions on the stream, oldest first. Requires an API token with K2 consume permission. To also see each subscription's consumer lag, use List subscriptions with consumer lag.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Query parameters

- `name` (`getK2Subscriptions.query.name`; string, optional) — Filters by the exact subscription name, so the list has at most one subscription.
  - pattern: `^[A-Za-z0-9_-]{1,128}$`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/subscriptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Indicates the stream's subscriptions, oldest first.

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
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "id": "7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c",
      "modified_at": "2019-08-24T14:15:22Z",
      "name": "string",
      "start_at": {
        "type": "earliest"
      }
    }
  ],
  "success": true
}
```

- `errors` (`getK2Subscriptions.response.200.errors`; array of object, required)
  - `message` (`getK2Subscriptions.response.200.errors.message`; string, required)
  - `code` (`getK2Subscriptions.response.200.errors.code`; integer, optional)
- `messages` (`getK2Subscriptions.response.200.messages`; array of object, required)
  - `message` (`getK2Subscriptions.response.200.messages.message`; string, required)
  - `code` (`getK2Subscriptions.response.200.messages.code`; integer, optional)
- `result` (`getK2Subscriptions.response.200.result`; array of object, required)
  - `created_at` (`getK2Subscriptions.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`getK2Subscriptions.response.200.result.id`; string, required) — Specifies the ID of the subscription.
    - pattern: `^[a-f0-9]{32}$` · example: `"7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"`
  - `modified_at` (`getK2Subscriptions.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`getK2Subscriptions.response.200.result.name`; string, required)
  - `start_at` (`getK2Subscriptions.response.200.result.start_at`; object, required)
    - `type` (`getK2Subscriptions.response.200.result.start_at.type`; string, required)
      - one of `"earliest"`, `"latest"`
- `success` (`getK2Subscriptions.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an invalid name filter, a missing stream, or failed authorization.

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

- `errors` (`getK2Subscriptions.response.4XX.errors`; array of object, required)
  - `message` (`getK2Subscriptions.response.4XX.errors.message`; string, required)
  - `code` (`getK2Subscriptions.response.4XX.errors.code`; integer, optional)
- `messages` (`getK2Subscriptions.response.4XX.messages`; array of object, required)
  - `message` (`getK2Subscriptions.response.4XX.messages.message`; string, required)
  - `code` (`getK2Subscriptions.response.4XX.messages.code`; integer, optional)
- `result` (`getK2Subscriptions.response.4XX.result`; object, required, nullable)
- `success` (`getK2Subscriptions.response.4XX.success`; boolean, required)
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

- `errors` (`getK2Subscriptions.response.5XX.errors`; array of object, required)
  - `message` (`getK2Subscriptions.response.5XX.errors.message`; string, required)
  - `code` (`getK2Subscriptions.response.5XX.errors.code`; integer, optional)
- `messages` (`getK2Subscriptions.response.5XX.messages`; array of object, required)
  - `message` (`getK2Subscriptions.response.5XX.messages.message`; string, required)
  - `code` (`getK2Subscriptions.response.5XX.messages.code`; integer, optional)
- `result` (`getK2Subscriptions.response.5XX.result`; object, required, nullable)
- `success` (`getK2Subscriptions.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/k2/data/consume/subscriptions/methods/list/index.md
