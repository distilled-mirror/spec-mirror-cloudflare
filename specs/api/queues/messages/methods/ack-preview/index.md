---
title: "Delete Previewed Queue Messages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Previewed Queue Messages

> **Deprecated.**

Path: API Reference › Queues › Messages

`POST /accounts/{account_id}/queues/{queue_id}/messages/preview/ack`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/messages/preview/ack`

Delete messages returned by the legacy preview endpoint. This deprecated route is retained for compatibility; use the peek and purge endpoints for new integrations. Deleting messages this way does not count as delivery and does not affect metrics.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-ack-preview-messages.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-ack-preview-messages.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `acks` (`queues-ack-preview-messages.acks`; array of object, optional)
  - `lease_id` (`queues-ack-preview-messages.acks.lease_id`; string, optional) — An ID that represents an "in-flight" message that has been pulled from a Queue. You must hold on to this ID and use it to acknowledge this message.
    - example: `"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"`
- `retries` (`queues-ack-preview-messages.retries`; array of object, optional)
  - `delay_seconds` (`queues-ack-preview-messages.retries.delay_seconds`; number, optional) — The number of seconds to delay before making the message available for another attempt.
    - example: `10`
  - `lease_id` (`queues-ack-preview-messages.retries.lease_id`; string, optional) — An ID that represents an "in-flight" message that has been pulled from a Queue. You must hold on to this ID and use it to acknowledge this message.
    - example: `"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"`

## Example request

```json
{
  "acks": [
    {
      "lease_id": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"
    }
  ],
  "retries": [
    {
      "delay_seconds": 10,
      "lease_id": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/messages/preview/ack \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Result of acknowledging previewed messages

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": true,
  "result": {
    "warnings": {
      "property1": "string",
      "property2": "string"
    }
  }
}
```

- `errors` (`queues-ack-preview-messages.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-ack-preview-messages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-ack-preview-messages.response.200.errors.message`; string, required)
- `messages` (`queues-ack-preview-messages.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-ack-preview-messages.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-ack-preview-messages.response.200.result`; object, optional)
  - `warnings` (`queues-ack-preview-messages.response.200.result.warnings`; map of string, optional) — Map of lease IDs to warning messages encountered during acknowledgement.

### 4XX

Failure response

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`queues-ack-preview-messages.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-ack-preview-messages.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-ack-preview-messages.response.4XX.errors.message`; string, required)
- `messages` (`queues-ack-preview-messages.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-ack-preview-messages.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/messages/methods/ack-preview/index.md
