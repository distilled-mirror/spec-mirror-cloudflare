---
title: "List signing keys"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List signing keys

Path: API Reference › Stream › Keys

`GET /accounts/{account_id}/stream/keys`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/keys`

Lists the video ID and creation date and time when a signing key was created.

Accepted token permissions (at least one required): `Stream Metadata Read`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-signing-keys-list-signing-keys.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf stream keys list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/keys \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const keyGetResponse of client.stream.keys.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(keyGetResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.stream.keys.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/stream"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Stream.Keys.Get(context.TODO(), stream.KeyGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_stream_key" "example_stream_key" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

# Import an existing cloudflare_stream_key:
# terraform import cloudflare_stream_key.example '<account_id>'

data "cloudflare_stream_key" "example_stream_key" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List signing keys response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created": "2014-01-02T02:20:00Z",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "key_id": "e9db990a82666dd571c77f944a5c5c8d"
    }
  ]
}
```

- `errors` (`stream-signing-keys-list-signing-keys.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-signing-keys-list-signing-keys.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-signing-keys-list-signing-keys.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-signing-keys-list-signing-keys.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-signing-keys-list-signing-keys.response.200.errors.source`; object, optional)
    - `pointer` (`stream-signing-keys-list-signing-keys.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-signing-keys-list-signing-keys.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-signing-keys-list-signing-keys.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-signing-keys-list-signing-keys.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-signing-keys-list-signing-keys.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-signing-keys-list-signing-keys.response.200.messages.source`; object, optional)
    - `pointer` (`stream-signing-keys-list-signing-keys.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-signing-keys-list-signing-keys.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-signing-keys-list-signing-keys.response.200.result`; array of object, optional)
  - `created` (`stream-signing-keys-list-signing-keys.response.200.result.created`; string, optional) — The date and time a signing key was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `id` (`stream-signing-keys-list-signing-keys.response.200.result.id`; string, optional) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `key_id` (`stream-signing-keys-list-signing-keys.response.200.result.key_id`; string, optional) — The unique identifier for the signing key.
    - example: `"e9db990a82666dd571c77f944a5c5c8d"`

### 4XX

List signing keys response failure.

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
  "result": null,
  "success": false
}
```

- `errors` (`stream-signing-keys-list-signing-keys.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-signing-keys-list-signing-keys.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-signing-keys-list-signing-keys.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-signing-keys-list-signing-keys.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/keys/methods/list/index.md
