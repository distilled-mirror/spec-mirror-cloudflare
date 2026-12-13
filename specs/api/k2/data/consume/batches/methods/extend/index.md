---
title: "Extend batch lease"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Extend batch lease

Path: API Reference › K2 › Data › Consume › Batches

`POST /subscriptions/{subscription_id}/batches/{batch_id}/extend`

URL: `https://api.cloudflare.com/client/v4/subscriptions/{subscription_id}/batches/{batch_id}/extend`

Send to the stream's `endpoint`, `https://<stream_id>.k2.cloudflarestorage.com`. Extend the lease on a batch the worker still holds to 5 minutes from now. Returns 409 with code 10218 when the worker no longer holds the lease; stop processing the batch and call Consume again. Requires an API token with K2 consume permission.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `subscription_id` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.path.subscription_id`; string, required) — Specifies the ID of the subscription.
  - pattern: `^[a-f0-9]{32}$` · example: `"7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"`
- `batch_id` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.path.batch_id`; string, required) — Specifies the ID of a delivered batch, from the Consume response.
  - pattern: `^[a-f0-9]{32}$` · example: `"2f8d4c6b1a3e4f5d8c7b9a0e1d2c3b4a"`

## Request body

_Required._

- `worker_id` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.worker_id`; string, required) — Identifies the consumer process. Each worker holds at most one batch at a time.
  - maxLength: `256` · minLength: `1` · example: `"worker-1"`

## Example request

```json
{
  "worker_id": "worker-1"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/subscriptions/$SUBSCRIPTION_ID/batches/$BATCH_ID/extend \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"worker_id":"worker-1"}'
```

## Responses

### 200

Indicates the new lease expiry.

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
    "leased_until_ms": 1759738200000
  },
  "success": true
}
```

- `errors` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.errors`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.errors.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.errors.code`; integer, optional)
- `messages` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.messages`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.messages.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.messages.code`; integer, optional)
- `result` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.result`; object, required)
  - `leased_until_ms` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.result.leased_until_ms`; integer, required) — Shows the new lease expiry, in epoch milliseconds.
    - example: `1759738200000`
- `success` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an invalid request, a missing stream or subscription, a lost lease, or failed authorization.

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

- `errors` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.4XX.errors`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.4XX.errors.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.4XX.errors.code`; integer, optional)
- `messages` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.4XX.messages`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.4XX.messages.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.4XX.messages.code`; integer, optional)
- `result` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.4XX.result`; object, required, nullable)
- `success` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.4XX.success`; boolean, required)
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

- `errors` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.5XX.errors`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.5XX.errors.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.5XX.errors.code`; integer, optional)
- `messages` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.5XX.messages`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.5XX.messages.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.5XX.messages.code`; integer, optional)
- `result` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.5XX.result`; object, required, nullable)
- `success` (`postK2SubscriptionsBySubscription_idBatchesByBatch_idExtend.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/k2/data/consume/batches/methods/extend/index.md
