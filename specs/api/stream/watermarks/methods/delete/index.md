---
title: "Delete watermark profiles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete watermark profiles

Path: API Reference › Stream › Watermarks

`DELETE /accounts/{account_id}/stream/watermarks/{identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/watermarks/{identifier}`

Deletes a watermark profile.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`stream-watermark-profile-delete-watermark-profiles.path.identifier`; string, required) — The unique identifier for a watermark profile.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`stream-watermark-profile-delete-watermark-profiles.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf stream watermarks delete <identifier>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/watermarks/$IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const watermark = await client.stream.watermarks.delete('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(watermark);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
watermark = client.stream.watermarks.delete(
    identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(watermark)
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
  watermark, err := client.Stream.Watermarks.Delete(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    stream.WatermarkDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", watermark)
}

```

### Terraform

```terraform
resource "cloudflare_stream_watermark" "example_stream_watermark" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "Marketing Videos"
  opacity = 0.75
  padding = 0.1
  position = "center"
  scale = 0.1
  url = "https://example.com"
}
```

## Responses

### 200

Delete watermark profiles response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": ""
}
```

- `errors` (`stream-watermark-profile-delete-watermark-profiles.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-watermark-profile-delete-watermark-profiles.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-watermark-profile-delete-watermark-profiles.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-watermark-profile-delete-watermark-profiles.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-watermark-profile-delete-watermark-profiles.response.200.errors.source`; object, optional)
    - `pointer` (`stream-watermark-profile-delete-watermark-profiles.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-watermark-profile-delete-watermark-profiles.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-watermark-profile-delete-watermark-profiles.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-watermark-profile-delete-watermark-profiles.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-watermark-profile-delete-watermark-profiles.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-watermark-profile-delete-watermark-profiles.response.200.messages.source`; object, optional)
    - `pointer` (`stream-watermark-profile-delete-watermark-profiles.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-watermark-profile-delete-watermark-profiles.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-watermark-profile-delete-watermark-profiles.response.200.result`; string, optional)
  - example: `""`

### 4XX

Delete watermark profiles response failure.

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

- `errors` (`stream-watermark-profile-delete-watermark-profiles.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-watermark-profile-delete-watermark-profiles.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-watermark-profile-delete-watermark-profiles.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-watermark-profile-delete-watermark-profiles.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/watermarks/methods/delete/index.md
