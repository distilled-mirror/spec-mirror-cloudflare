---
title: "Pull Queue Messages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Pull Queue Messages

Path: API Reference › Queues › Messages

`POST /accounts/{account_id}/queues/{queue_id}/messages/pull`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/messages/pull`

Pulls a batch of messages from a Queue for an HTTP pull consumer.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-pull-messages.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-pull-messages.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `batch_size` (`queues-pull-messages.batch_size`; number, optional) — The maximum number of messages to include in a batch.
  - example: `50`
- `visibility_timeout_ms` (`queues-pull-messages.visibility_timeout_ms`; number, optional) — The number of milliseconds that a message is exclusively leased. After the timeout, the message becomes available for another attempt.
  - example: `6000`

## Example request

```json
{
  "batch_size": 50,
  "visibility_timeout_ms": 6000
}
```

## Code samples

### cf CLI

```cf
cf queues messages pull <queue-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/messages/pull \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"batch_size":50,"visibility_timeout_ms":6000}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.queues.messages.pull('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.message_backlog_count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.queues.messages.pull(
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.message_backlog_count)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/queues"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Queues.Messages.Pull(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.MessagePullParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.MessageBacklogCount)
}

```

## Responses

### 200

A batch of messages in the Queue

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
    "message_backlog_count": 5,
    "messages": [
      {
        "attempts": 1,
        "body": "hello world",
        "id": "b01b5594f784d0165c2985833f5660dd",
        "lease_id": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0",
        "metadata": {
          "CF-Content-Type": "text",
          "CF-sourceMessageSource": "dash"
        },
        "timestamp_ms": 1710950954154
      }
    ],
    "metadata": {
      "metrics": {
        "backlog_bytes": 1024,
        "backlog_count": 5,
        "oldest_message_timestamp_ms": 1710950954154
      }
    }
  }
}
```

- `errors` (`queues-pull-messages.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-pull-messages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-pull-messages.response.200.errors.message`; string, required)
- `messages` (`queues-pull-messages.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-pull-messages.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-pull-messages.response.200.result`; object, optional)
  - `message_backlog_count` (`queues-pull-messages.response.200.result.message_backlog_count`; number, optional) — The number of unacknowledged messages in the queue.
    - example: `5`
  - `messages` (`queues-pull-messages.response.200.result.messages`; array of object, optional)
    - `attempts` (`queues-pull-messages.response.200.result.messages.attempts`; number, optional)
      - example: `1`
    - `body` (`queues-pull-messages.response.200.result.messages.body`; string, optional)
      - example: `"hello world"`
    - `id` (`queues-pull-messages.response.200.result.messages.id`; string, optional)
      - example: `"b01b5594f784d0165c2985833f5660dd"`
    - `lease_id` (`queues-pull-messages.response.200.result.messages.lease_id`; string, optional) — An ID that represents an "in-flight" message that has been pulled from a Queue. You must hold on to this ID and use it to acknowledge this message.
      - example: `"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"`
    - `metadata` (`queues-pull-messages.response.200.result.messages.metadata`; object, optional)
      - example: `{"CF-Content-Type":"text","CF-sourceMessageSource":"dash"}`
    - `timestamp_ms` (`queues-pull-messages.response.200.result.messages.timestamp_ms`; number, optional)
      - example: `1710950954154`
  - `metadata` (`queues-pull-messages.response.200.result.metadata`; object, optional)
    - `metrics` (`queues-pull-messages.response.200.result.metadata.metrics`; object, optional) — Best-effort metrics for the queue. Values may be approximate due to the distributed nature of queues.
      - `backlog_bytes` (`queues-pull-messages.response.200.result.metadata.metrics.backlog_bytes`; number, required) — The size in bytes of unacknowledged messages in the queue.
        - example: `1024`
      - `backlog_count` (`queues-pull-messages.response.200.result.metadata.metrics.backlog_count`; number, required) — The number of unacknowledged messages in the queue.
        - example: `5`
      - `oldest_message_timestamp_ms` (`queues-pull-messages.response.200.result.metadata.metrics.oldest_message_timestamp_ms`; number, required) — Unix timestamp in milliseconds of the oldest unacknowledged message in the queue. Returns 0 if unknown.
        - example: `1710950954154`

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

- `errors` (`queues-pull-messages.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-pull-messages.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-pull-messages.response.4XX.errors.message`; string, required)
- `messages` (`queues-pull-messages.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-pull-messages.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/messages/methods/pull/index.md
