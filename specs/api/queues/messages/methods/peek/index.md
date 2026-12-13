---
title: "Peek Queue Messages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Peek Queue Messages

Path: API Reference › Queues › Messages

`POST /accounts/{account_id}/queues/{queue_id}/messages/peek`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/messages/peek`

Peek messages from a Queue without leasing them. Each message includes a ref that can be passed to the purge endpoint, and remains available for subsequent peek or pull operations until it is purged.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Queues Write`, `Queues Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-peek-messages.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-peek-messages.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `batch_size` (`queues-peek-messages.batch_size`; number, optional) — The maximum number of messages to include in a batch.
  - example: `50`

## Example request

```json
{
  "batch_size": 50
}
```

## Code samples

### cf CLI

```cf
cf queues messages peek <queue-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/messages/peek \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"batch_size":50}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.queues.messages.peek('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.messages);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.queues.messages.peek(
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.messages)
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
  response, err := client.Queues.Messages.Peek(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.MessagePeekParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Messages)
}

```

## Responses

### 200

A batch of peeked messages from the Queue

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
    "messages": [
      {
        "attempts": 1,
        "body": "hello world",
        "id": "b01b5594f784d0165c2985833f5660dd",
        "metadata": {
          "CF-Content-Type": "text",
          "CF-sourceMessageSource": "dash"
        },
        "ref": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0",
        "timestamp_ms": 1710950954154
      }
    ]
  }
}
```

- `errors` (`queues-peek-messages.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-peek-messages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-peek-messages.response.200.errors.message`; string, required)
- `messages` (`queues-peek-messages.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-peek-messages.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-peek-messages.response.200.result`; object, optional)
  - `messages` (`queues-peek-messages.response.200.result.messages`; array of object, optional)
    - `attempts` (`queues-peek-messages.response.200.result.messages.attempts`; number, optional)
      - example: `1`
    - `body` (`queues-peek-messages.response.200.result.messages.body`; string, optional)
      - example: `"hello world"`
    - `id` (`queues-peek-messages.response.200.result.messages.id`; string, optional)
      - example: `"b01b5594f784d0165c2985833f5660dd"`
    - `metadata` (`queues-peek-messages.response.200.result.messages.metadata`; object, optional)
      - example: `{"CF-Content-Type":"text","CF-sourceMessageSource":"dash"}`
    - `ref` (`queues-peek-messages.response.200.result.messages.ref`; string, optional) — An opaque reference to a peeked message. You must hold on to this value and use it to purge the message.
      - example: `"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"`
    - `timestamp_ms` (`queues-peek-messages.response.200.result.messages.timestamp_ms`; number, optional)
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

- `errors` (`queues-peek-messages.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-peek-messages.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-peek-messages.response.4XX.errors.message`; string, required)
- `messages` (`queues-peek-messages.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-peek-messages.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/messages/methods/peek/index.md
