---
title: "Extend Message Leases"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Extend Message Leases

Path: API Reference › Queues › Messages

`POST /accounts/{account_id}/queues/{queue_id}/messages/extend`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/messages/extend`

Extends message leases without incrementing the messages' `attempts` counters. Each message receives a new lease identifier.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-extend-messages.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-extend-messages.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `extend` (`queues-extend-messages.extend`; array of object, optional)
  - `lease_id` (`queues-extend-messages.extend.lease_id`; string, optional) — An ID that represents an "in-flight" message that has been pulled from a Queue. You must hold on to this ID and use it to acknowledge this message.
    - example: `"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"`
- `visibility_timeout_ms` (`queues-extend-messages.visibility_timeout_ms`; number, optional) — The number of milliseconds that a message is exclusively leased. After the timeout, the message becomes available for another attempt.
  - example: `6000`

## Example request

```json
{
  "extend": [
    {
      "lease_id": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"
    }
  ],
  "visibility_timeout_ms": 6000
}
```

## Code samples

### cf CLI

```cf
cf queues messages extend-leases <queue-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/messages/extend \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"visibility_timeout_ms":6000}'
```

## Responses

### 200

New lease IDs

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
    "extendCount": 5,
    "warnings": {
      "property1": "string",
      "property2": "string"
    }
  }
}
```

- `errors` (`queues-extend-messages.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-extend-messages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-extend-messages.response.200.errors.message`; string, required)
- `messages` (`queues-extend-messages.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-extend-messages.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-extend-messages.response.200.result`; object, optional)
  - `extendCount` (`queues-extend-messages.response.200.result.extendCount`; number, optional) — The number of message leases that were succesfully extended.
    - example: `5`
  - `warnings` (`queues-extend-messages.response.200.result.warnings`; map of string, optional) — Map of lease IDs to warning messages encountered during extensions.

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

- `errors` (`queues-extend-messages.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-extend-messages.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-extend-messages.response.4XX.errors.message`; string, required)
- `messages` (`queues-extend-messages.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-extend-messages.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/messages/methods/extend-leases/index.md
