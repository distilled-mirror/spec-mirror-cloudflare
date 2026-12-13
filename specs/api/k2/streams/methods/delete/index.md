---
title: "Delete K2 stream"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete K2 stream

Path: API Reference › K2 › Streams

`DELETE /accounts/{account_id}/k2/streams/{stream_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/k2/streams/{stream_id}`

Delete a K2 stream in an account. Deleting a stream that does not exist also succeeds.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.path.account_id`; string, required) — Specifies the public ID of the account.
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `stream_id` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.path.stream_id`; string, required) — Specifies the public ID of the K2 stream.
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"053e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf k2 streams delete <stream-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/k2/streams/$STREAM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const stream = await client.k2.streams.delete('053e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
});

console.log(stream);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
stream = client.k2.streams.delete(
    stream_id="053e105f4ecef8ad9ca31a8372d0c353",
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
)
print(stream)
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
  stream, err := client.K2.Streams.Delete(
    context.TODO(),
    "053e105f4ecef8ad9ca31a8372d0c353",
    k2.StreamDeleteParams{
      AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", stream)
}

```

## Responses

### 200

Indicates a successfully deleted K2 stream.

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
  "success": true
}
```

- `errors` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.response.200.errors`; array of object, required)
  - `message` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.response.200.errors.message`; string, required)
  - `code` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.response.200.errors.code`; integer, optional)
- `messages` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.response.200.messages`; array of object, required)
  - `message` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.response.200.messages.message`; string, required)
  - `code` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.response.200.messages.code`; integer, optional)
- `result` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.response.200.result`; object, required)
- `success` (`deleteV4AccountsByAccount_idK2StreamsByStream_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in deleting a K2 stream.

### 5XX

Indicates a server error.


Source: https://docs.cf-api-docs.workers.dev/api/k2/streams/methods/delete/index.md
