---
title: "Acknowledge + Retry Queue Messages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Acknowledge + Retry Queue Messages

Path: API Reference › Queues › Messages

`POST /accounts/{account_id}/queues/{queue_id}/messages/ack`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/messages/ack`

Acknowledges successfully processed Queue messages and retries messages that were not processed successfully.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-ack-messages.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-ack-messages.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `acks` (`queues-ack-messages.acks`; array of object, optional)
  - `lease_id` (`queues-ack-messages.acks.lease_id`; string, optional) — An ID that represents an "in-flight" message that has been pulled from a Queue. You must hold on to this ID and use it to acknowledge this message.
    - example: `"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"`
- `retries` (`queues-ack-messages.retries`; array of object, optional)
  - `delay_seconds` (`queues-ack-messages.retries.delay_seconds`; number, optional) — The number of seconds to delay before making the message available for another attempt.
    - example: `10`
  - `lease_id` (`queues-ack-messages.retries.lease_id`; string, optional) — An ID that represents an "in-flight" message that has been pulled from a Queue. You must hold on to this ID and use it to acknowledge this message.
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

### cf CLI

```cf
cf queues messages ack <queue-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/messages/ack \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.queues.messages.ack('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.ackCount);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.queues.messages.ack(
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.ack_count)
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
  response, err := client.Queues.Messages.Ack(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.MessageAckParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.AckCount)
}

```

## Responses

### 200

Details of ACKs and retries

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
    "ackCount": 5,
    "retryCount": 5,
    "warnings": {
      "property1": "string",
      "property2": "string"
    }
  }
}
```

- `errors` (`queues-ack-messages.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-ack-messages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-ack-messages.response.200.errors.message`; string, required)
- `messages` (`queues-ack-messages.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-ack-messages.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-ack-messages.response.200.result`; object, optional)
  - `ackCount` (`queues-ack-messages.response.200.result.ackCount`; number, optional) — The number of messages that were succesfully acknowledged.
    - example: `5`
  - `retryCount` (`queues-ack-messages.response.200.result.retryCount`; number, optional) — The number of messages that were succesfully retried.
    - example: `5`
  - `warnings` (`queues-ack-messages.response.200.result.warnings`; map of string, optional) — Map of lease IDs to warning messages encountered during acknowledgement.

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

- `errors` (`queues-ack-messages.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-ack-messages.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-ack-messages.response.4XX.errors.message`; string, required)
- `messages` (`queues-ack-messages.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-ack-messages.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/messages/methods/ack/index.md
