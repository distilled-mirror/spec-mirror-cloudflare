---
title: "List subscriptions with consumer lag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List subscriptions with consumer lag

Path: API Reference › K2 › Streams › Subscriptions

`GET /accounts/{account_id}/k2/streams/{stream_id}/subscriptions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/k2/streams/{stream_id}/subscriptions`

Lists every subscription on one stream, oldest first. Lag uses committed positions, not reserved read positions. A failed tail observation preserves subscription metadata and returns unavailable lag.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.path.account_id`; string, required) — Specifies the public ID of the account.
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `stream_id` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.path.stream_id`; string, required) — Specifies the public ID of the K2 stream.
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"053e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf k2 streams subscriptions list \
    --stream-id <stream-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/k2/streams/$STREAM_ID/subscriptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const subscriptionListResponse of client.k2.streams.subscriptions.list(
  '053e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '0123105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(subscriptionListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.k2.streams.subscriptions.list(
    stream_id="053e105f4ecef8ad9ca31a8372d0c353",
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/k2"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.K2.Streams.Subscriptions.List(
    context.TODO(),
    "053e105f4ecef8ad9ca31a8372d0c353",
    k2.StreamSubscriptionListParams{
      AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Every subscription on the K2 stream, with observed committed-position lag.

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
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "id": "string",
      "lag": {
        "records": "string",
        "status": "available"
      },
      "modified_at": "2019-08-24T14:15:22Z",
      "name": "string",
      "start_at": {
        "type": "earliest"
      }
    }
  ],
  "success": true
}
```

- `errors` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.errors`; array of object, required)
  - `message` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.errors.message`; string, required)
  - `code` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.errors.code`; integer, optional)
- `messages` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.messages`; array of object, required)
  - `message` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.messages.message`; string, required)
  - `code` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.messages.code`; integer, optional)
- `result` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result`; array of object, required)
  - `created_at` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.id`; string, required)
    - pattern: `^[a-f0-9]{32}$`
  - `lag` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.lag`; object, required)
    - `records` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.lag.records`; string, required, nullable) — Decimal-string distance from the subscription's committed position to the observed exclusive stream tail, in records. Includes in-flight records and may include expired records or records acknowledged beyond an earlier gap. Null unless status is available.
      - pattern: `^(0|[1-9][0-9]*)$`
    - `status` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.lag.status`; string, required) — Unsupported means the subscription or stream topology cannot be measured; unavailable means a required observation failed or was inconsistent.
      - one of `"available"`, `"unsupported"`, `"unavailable"`
  - `modified_at` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.name`; string, required)
  - `start_at` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.start_at`; object, required)
    - `type` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.result.start_at.type`; string, required)
      - one of `"earliest"`, `"latest"`
- `success` (`getV4AccountsByAccount_idK2StreamsByStream_idSubscriptions.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Missing stream or insufficient K2 read permission.

### 5XX

Indicates a server error.


Source: https://docs.cf-api-docs.workers.dev/api/k2/streams/subscriptions/methods/list/index.md
