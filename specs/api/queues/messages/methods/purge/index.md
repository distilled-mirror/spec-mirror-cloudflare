---
title: "Purge Peeked Queue Messages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Purge Peeked Queue Messages

Path: API Reference › Queues › Messages

`POST /accounts/{account_id}/queues/{queue_id}/messages/purge`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/messages/purge`

Delete messages from a Queue by using refs returned by the peek endpoint. Purging messages does not count as delivery and does not affect metrics.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-purge-messages.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-purge-messages.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `refs` (`queues-purge-messages.refs`; array of object, required)
  - `ref` (`queues-purge-messages.refs.ref`; string, required) — An opaque reference to a peeked message. You must hold on to this value and use it to purge the message.
    - example: `"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"`

## Example request

```json
{
  "refs": [
    {
      "ref": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf queues messages purge <queue-id> \
    --refs <refs>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/messages/purge \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"refs":[{"ref":"eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.queues.messages.purge('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  refs: [
    {
      ref: 'eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0',
    },
  ],
});

console.log(response.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.queues.messages.purge(
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    refs=[{
        "ref": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"
    }],
)
print(response.errors)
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
  response, err := client.Queues.Messages.Purge(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.MessagePurgeParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Refs: cloudflare.F([]queues.MessagePurgeParamsRef{queues.MessagePurgeParamsRef{
        Ref: cloudflare.F("eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2Q0JDLUhTNTEyIn0..Q8p21d7dceR6vUfwftONdQ.JVqZgAS-Zk7MqmqccYtTHeeMElNHaOMigeWdb8LyMOg.T2_HV99CYzGaQuhTyW8RsgbnpTRZHRM6N7UoSaAKeK0"),
      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
}

```

## Responses

### 200

Result of purging peeked messages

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
    "errors": [
      {
        "message": "string"
      }
    ],
    "warnings": {
      "property1": "string",
      "property2": "string"
    }
  }
}
```

- `errors` (`queues-purge-messages.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-purge-messages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-purge-messages.response.200.errors.message`; string, required)
- `messages` (`queues-purge-messages.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-purge-messages.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-purge-messages.response.200.result`; object, optional)
  - `errors` (`queues-purge-messages.response.200.result.errors`; array of object, optional) — Errors encountered while purging messages.
    - `message` (`queues-purge-messages.response.200.result.errors.message`; string, optional)
  - `warnings` (`queues-purge-messages.response.200.result.warnings`; map of string, optional) — Map of refs to warning messages encountered during purge.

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

- `errors` (`queues-purge-messages.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-purge-messages.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-purge-messages.response.4XX.errors.message`; string, required)
- `messages` (`queues-purge-messages.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-purge-messages.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/messages/methods/purge/index.md
