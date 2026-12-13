---
title: "Consume records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Consume records

Path: API Reference › K2 › Data › Consume

`POST /subscriptions/{subscription_id}/consume`

URL: `https://api.cloudflare.com/client/v4/subscriptions/{subscription_id}/consume`

Send to the stream's `endpoint`, `https://<stream_id>.k2.cloudflarestorage.com`. Returns the next batch of records and leases it to the worker for 5 minutes. ACK the batch after processing it, NACK it to have it redelivered, or extend the lease if processing takes longer. When no records are available, the response has no records and a null `batch_id`. Returns 429 with code 10216 when every parallel read slot for the subscription is leased, and 409 with code 10217 while this worker has a read in progress; retry both. Requires an API token with K2 consume permission.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `subscription_id` (`postK2SubscriptionsBySubscription_idConsume.path.subscription_id`; string, required) — Specifies the ID of the subscription.
  - pattern: `^[a-f0-9]{32}$` · example: `"7c1e9b2a4d6f4e8a9b0c1d2e3f4a5b6c"`

## Request body

_Required._

- `max_records` (`postK2SubscriptionsBySubscription_idConsume.max_records`; integer, required) — Sets the maximum number of records to return.
  - maximum: `10000` · minimum: `1` · example: `100`
- `worker_id` (`postK2SubscriptionsBySubscription_idConsume.worker_id`; string, required) — Identifies the consumer process. Each worker holds at most one batch at a time.
  - maxLength: `256` · minLength: `1` · example: `"worker-1"`

## Example request

```json
{
  "max_records": 100,
  "worker_id": "worker-1"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/subscriptions/$SUBSCRIPTION_ID/consume \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"max_records":100,"worker_id":"worker-1"}'
```

## Responses

### 200

Indicates a leased batch, or no records.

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
    "batch_id": "string",
    "leased_until_ms": 1759737900000,
    "records": [
      {
        "content": "eyJvcmRlcl9pZCI6MTAwMX0=",
        "headers": {
          "property1": "string",
          "property2": "string"
        },
        "timestamp_ms": 1759737600000
      }
    ]
  },
  "success": true
}
```

- `errors` (`postK2SubscriptionsBySubscription_idConsume.response.200.errors`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idConsume.response.200.errors.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idConsume.response.200.errors.code`; integer, optional)
- `messages` (`postK2SubscriptionsBySubscription_idConsume.response.200.messages`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idConsume.response.200.messages.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idConsume.response.200.messages.code`; integer, optional)
- `result` (`postK2SubscriptionsBySubscription_idConsume.response.200.result`; object, required)
  - `batch_id` (`postK2SubscriptionsBySubscription_idConsume.response.200.result.batch_id`; string, required, nullable) — Identifies the delivered batch for ACK, NACK, and extend. Null when the response contains no records.
    - pattern: `^[a-f0-9]{32}$`
  - `leased_until_ms` (`postK2SubscriptionsBySubscription_idConsume.response.200.result.leased_until_ms`; integer, required, nullable) — Shows when the lease on the batch expires, in epoch milliseconds. ACK or NACK the batch before then. Null when the response contains no records.
    - example: `1759737900000`
  - `records` (`postK2SubscriptionsBySubscription_idConsume.response.200.result.records`; array of object, required)
    - `content` (`postK2SubscriptionsBySubscription_idConsume.response.200.result.records.content`; string, required) — The record payload, encoded as standard base64.
      - format: `byte` · example: `"eyJvcmRlcl9pZCI6MTAwMX0="`
    - `timestamp_ms` (`postK2SubscriptionsBySubscription_idConsume.response.200.result.records.timestamp_ms`; integer, required) — Shows when K2 received the record, in epoch milliseconds.
      - example: `1759737600000`
    - `headers` (`postK2SubscriptionsBySubscription_idConsume.response.200.result.records.headers`; map of string, optional) — Lists the metadata the producer attached to the record. Omitted when the record carries none.
- `success` (`postK2SubscriptionsBySubscription_idConsume.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an invalid request, a missing stream or subscription, a busy subscription or worker, or failed authorization.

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

- `errors` (`postK2SubscriptionsBySubscription_idConsume.response.4XX.errors`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idConsume.response.4XX.errors.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idConsume.response.4XX.errors.code`; integer, optional)
- `messages` (`postK2SubscriptionsBySubscription_idConsume.response.4XX.messages`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idConsume.response.4XX.messages.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idConsume.response.4XX.messages.code`; integer, optional)
- `result` (`postK2SubscriptionsBySubscription_idConsume.response.4XX.result`; object, required, nullable)
- `success` (`postK2SubscriptionsBySubscription_idConsume.response.4XX.success`; boolean, required)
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

- `errors` (`postK2SubscriptionsBySubscription_idConsume.response.5XX.errors`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idConsume.response.5XX.errors.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idConsume.response.5XX.errors.code`; integer, optional)
- `messages` (`postK2SubscriptionsBySubscription_idConsume.response.5XX.messages`; array of object, required)
  - `message` (`postK2SubscriptionsBySubscription_idConsume.response.5XX.messages.message`; string, required)
  - `code` (`postK2SubscriptionsBySubscription_idConsume.response.5XX.messages.code`; integer, optional)
- `result` (`postK2SubscriptionsBySubscription_idConsume.response.5XX.result`; object, required, nullable)
- `success` (`postK2SubscriptionsBySubscription_idConsume.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/k2/data/consume/methods/records/index.md
