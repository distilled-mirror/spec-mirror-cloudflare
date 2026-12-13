---
title: "Get subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get subscription

Path: API Reference › K2 › Data › Consume › Subscriptions

`GET /subscriptions/{subscription_id}`

URL: `https://api.cloudflare.com/client/v4/subscriptions/{subscription_id}`

Send to the stream's `endpoint`, `https://<stream_id>.k2.cloudflarestorage.com`. Get a subscription. Requires an API token with K2 consume permission.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `subscription_id` (`getK2SubscriptionsBySubscription_id.path.subscription_id`; string, required) — Specifies the ID of the subscription.
  - pattern: `^[a-f0-9]{32}$` · example: `"7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/subscriptions/$SUBSCRIPTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Indicates the subscription.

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
    "created_at": "2019-08-24T14:15:22Z",
    "id": "7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c",
    "modified_at": "2019-08-24T14:15:22Z",
    "name": "string",
    "start_at": {
      "type": "earliest"
    }
  },
  "success": true
}
```

- `errors` (`getK2SubscriptionsBySubscription_id.response.200.errors`; array of object, required)
  - `message` (`getK2SubscriptionsBySubscription_id.response.200.errors.message`; string, required)
  - `code` (`getK2SubscriptionsBySubscription_id.response.200.errors.code`; integer, optional)
- `messages` (`getK2SubscriptionsBySubscription_id.response.200.messages`; array of object, required)
  - `message` (`getK2SubscriptionsBySubscription_id.response.200.messages.message`; string, required)
  - `code` (`getK2SubscriptionsBySubscription_id.response.200.messages.code`; integer, optional)
- `result` (`getK2SubscriptionsBySubscription_id.response.200.result`; object, required)
  - `created_at` (`getK2SubscriptionsBySubscription_id.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`getK2SubscriptionsBySubscription_id.response.200.result.id`; string, required) — Specifies the ID of the subscription.
    - pattern: `^[a-f0-9]{32}$` · example: `"7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"`
  - `modified_at` (`getK2SubscriptionsBySubscription_id.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`getK2SubscriptionsBySubscription_id.response.200.result.name`; string, required)
  - `start_at` (`getK2SubscriptionsBySubscription_id.response.200.result.start_at`; object, required)
    - `type` (`getK2SubscriptionsBySubscription_id.response.200.result.start_at.type`; string, required)
      - one of `"earliest"`, `"latest"`
- `success` (`getK2SubscriptionsBySubscription_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates a missing stream or subscription, or failed authorization.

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

- `errors` (`getK2SubscriptionsBySubscription_id.response.4XX.errors`; array of object, required)
  - `message` (`getK2SubscriptionsBySubscription_id.response.4XX.errors.message`; string, required)
  - `code` (`getK2SubscriptionsBySubscription_id.response.4XX.errors.code`; integer, optional)
- `messages` (`getK2SubscriptionsBySubscription_id.response.4XX.messages`; array of object, required)
  - `message` (`getK2SubscriptionsBySubscription_id.response.4XX.messages.message`; string, required)
  - `code` (`getK2SubscriptionsBySubscription_id.response.4XX.messages.code`; integer, optional)
- `result` (`getK2SubscriptionsBySubscription_id.response.4XX.result`; object, required, nullable)
- `success` (`getK2SubscriptionsBySubscription_id.response.4XX.success`; boolean, required)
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

- `errors` (`getK2SubscriptionsBySubscription_id.response.5XX.errors`; array of object, required)
  - `message` (`getK2SubscriptionsBySubscription_id.response.5XX.errors.message`; string, required)
  - `code` (`getK2SubscriptionsBySubscription_id.response.5XX.errors.code`; integer, optional)
- `messages` (`getK2SubscriptionsBySubscription_id.response.5XX.messages`; array of object, required)
  - `message` (`getK2SubscriptionsBySubscription_id.response.5XX.messages.message`; string, required)
  - `code` (`getK2SubscriptionsBySubscription_id.response.5XX.messages.code`; integer, optional)
- `result` (`getK2SubscriptionsBySubscription_id.response.5XX.result`; object, required, nullable)
- `success` (`getK2SubscriptionsBySubscription_id.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/k2/data/consume/subscriptions/methods/get/index.md
