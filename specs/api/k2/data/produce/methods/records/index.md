---
title: "Produce records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Produce records

Path: API Reference › K2 › Data › Produce

`POST /produce`

URL: `https://api.cloudflare.com/client/v4/produce`

Send to the stream's `endpoint`, `https://<stream_id>.k2.cloudflarestorage.com`. Appends a batch of records to the stream. The batch is written atomically, so either every record is stored or none are. Requests are limited to 5 MB, compressed and decompressed, and each record to 1 MB. Gzip bodies are accepted when `Content-Encoding` is `gzip`. Requires an API token with K2 produce permission unless the stream's HTTP input sets `authentication` to false. Errors use a `success` and `error` body instead of the `errors` array.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Request body

_Required._

- `records` (`postK2Produce.records`; array of object, required)
  - `content` (`postK2Produce.records.content`; string, required) — The record payload, encoded as standard base64. Empty content is valid.
    - example: `"eyJvcmRlcl9pZCI6MTAwMX0="`
  - `headers` (`postK2Produce.records.headers`; map of string, optional) — Metadata about the record, as string keys and values.
    - example: `{"event-type":"order.created"}`

## Example request

```json
{
  "records": [
    {
      "content": "eyJvcmRlcl9pZCI6MTAwMX0=",
      "headers": {
        "event-type": "order.created"
      }
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/produce \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"records":[{"content":"eyJvcmRlcl9pZCI6MTAwMX0="}]}'
```

## Responses

### 200

Indicates that every record in the batch was stored.

#### Example

```json
{
  "success": true
}
```

- `success` (`postK2Produce.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Indicates an invalid request, a missing stream or HTTP input, or failed authorization. No records were stored.

#### Example

```json
{
  "error": {
    "code": 10211,
    "message": "K2 is temporarily unavailable",
    "retryable": true
  },
  "success": false
}
```

- `error` (`postK2Produce.response.4XX.error`; object, required)
  - `code` (`postK2Produce.response.4XX.error.code`; integer, required)
    - example: `10211`
  - `message` (`postK2Produce.response.4XX.error.message`; string, required)
    - example: `"K2 is temporarily unavailable"`
  - `retryable` (`postK2Produce.response.4XX.error.retryable`; boolean, required) — Indicates whether you can retry the batch with backoff. K2 stored none of its records.
- `success` (`postK2Produce.response.4XX.success`; boolean, required)
  - one of `false`

### 5XX

Indicates a server error. Retry with backoff when the error is retryable.

#### Example

```json
{
  "error": {
    "code": 10211,
    "message": "K2 is temporarily unavailable",
    "retryable": true
  },
  "success": false
}
```

- `error` (`postK2Produce.response.5XX.error`; object, required)
  - `code` (`postK2Produce.response.5XX.error.code`; integer, required)
    - example: `10211`
  - `message` (`postK2Produce.response.5XX.error.message`; string, required)
    - example: `"K2 is temporarily unavailable"`
  - `retryable` (`postK2Produce.response.5XX.error.retryable`; boolean, required) — Indicates whether you can retry the batch with backoff. K2 stored none of its records.
- `success` (`postK2Produce.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/k2/data/produce/methods/records/index.md
