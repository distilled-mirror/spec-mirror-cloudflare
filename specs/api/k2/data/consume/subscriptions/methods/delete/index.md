---
title: "Delete subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete subscription

Path: API Reference › K2 › Data › Consume › Subscriptions

`DELETE /subscriptions/{subscription_id}`

URL: `https://api.cloudflare.com/client/v4/subscriptions/{subscription_id}`

Send to the stream's `endpoint`, `https://<stream_id>.k2.cloudflarestorage.com`. Delete a subscription and its position in the stream. Requires an API token with K2 consume permission.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `subscription_id` (`deleteK2SubscriptionsBySubscription_id.path.subscription_id`; string, required) — Specifies the ID of the subscription.
  - pattern: `^[a-f0-9]{32}$` · example: `"7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/subscriptions/$SUBSCRIPTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Indicates the deleted subscription.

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

- `errors` (`deleteK2SubscriptionsBySubscription_id.response.200.errors`; array of object, required)
  - `message` (`deleteK2SubscriptionsBySubscription_id.response.200.errors.message`; string, required)
  - `code` (`deleteK2SubscriptionsBySubscription_id.response.200.errors.code`; integer, optional)
- `messages` (`deleteK2SubscriptionsBySubscription_id.response.200.messages`; array of object, required)
  - `message` (`deleteK2SubscriptionsBySubscription_id.response.200.messages.message`; string, required)
  - `code` (`deleteK2SubscriptionsBySubscription_id.response.200.messages.code`; integer, optional)
- `result` (`deleteK2SubscriptionsBySubscription_id.response.200.result`; object, required)
  - `id` (`deleteK2SubscriptionsBySubscription_id.response.200.result.id`; string, required) — Specifies the ID of the subscription.
    - pattern: `^[a-f0-9]{32}$` · example: `"7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"`
- `success` (`deleteK2SubscriptionsBySubscription_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`deleteK2SubscriptionsBySubscription_id.response.4XX.errors`; array of object, required)
  - `message` (`deleteK2SubscriptionsBySubscription_id.response.4XX.errors.message`; string, required)
  - `code` (`deleteK2SubscriptionsBySubscription_id.response.4XX.errors.code`; integer, optional)
- `messages` (`deleteK2SubscriptionsBySubscription_id.response.4XX.messages`; array of object, required)
  - `message` (`deleteK2SubscriptionsBySubscription_id.response.4XX.messages.message`; string, required)
  - `code` (`deleteK2SubscriptionsBySubscription_id.response.4XX.messages.code`; integer, optional)
- `result` (`deleteK2SubscriptionsBySubscription_id.response.4XX.result`; object, required, nullable)
- `success` (`deleteK2SubscriptionsBySubscription_id.response.4XX.success`; boolean, required)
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

- `errors` (`deleteK2SubscriptionsBySubscription_id.response.5XX.errors`; array of object, required)
  - `message` (`deleteK2SubscriptionsBySubscription_id.response.5XX.errors.message`; string, required)
  - `code` (`deleteK2SubscriptionsBySubscription_id.response.5XX.errors.code`; integer, optional)
- `messages` (`deleteK2SubscriptionsBySubscription_id.response.5XX.messages`; array of object, required)
  - `message` (`deleteK2SubscriptionsBySubscription_id.response.5XX.messages.message`; string, required)
  - `code` (`deleteK2SubscriptionsBySubscription_id.response.5XX.messages.code`; integer, optional)
- `result` (`deleteK2SubscriptionsBySubscription_id.response.5XX.result`; object, required, nullable)
- `success` (`deleteK2SubscriptionsBySubscription_id.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/k2/data/consume/subscriptions/methods/delete/index.md
