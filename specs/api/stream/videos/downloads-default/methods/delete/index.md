---
title: "Delete downloads"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete downloads

> **Deprecated.**

Path: API Reference › Stream › Videos › Downloads Default

`DELETE /accounts/{account_id}/stream/{identifier}/downloads`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/downloads`

Delete the downloads for a video. Use `/downloads/{download_type}` instead for type-specific downloads. Available types are `default` and `audio`.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`stream-mp4-downloads-delete-downloads.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`stream-mp4-downloads-delete-downloads.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/downloads \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const download = await client.stream.downloads.delete('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(download);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
download = client.stream.downloads.delete(
    identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(download)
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
  download, err := client.Stream.Downloads.Delete(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    stream.DownloadDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", download)
}

```

### Terraform

```terraform
resource "cloudflare_stream_download" "example_stream_download" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  identifier = "ea95132c15732412d22c1476fa83f27a"
}
```

## Responses

### 200

Delete downloads response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "ok"
}
```

- `errors` (`stream-mp4-downloads-delete-downloads.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-mp4-downloads-delete-downloads.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-mp4-downloads-delete-downloads.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-mp4-downloads-delete-downloads.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-mp4-downloads-delete-downloads.response.200.errors.source`; object, optional)
    - `pointer` (`stream-mp4-downloads-delete-downloads.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-mp4-downloads-delete-downloads.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-mp4-downloads-delete-downloads.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-mp4-downloads-delete-downloads.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-mp4-downloads-delete-downloads.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-mp4-downloads-delete-downloads.response.200.messages.source`; object, optional)
    - `pointer` (`stream-mp4-downloads-delete-downloads.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-mp4-downloads-delete-downloads.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-mp4-downloads-delete-downloads.response.200.result`; string, optional)
  - example: `"ok"`

### 4XX

Delete downloads response failure.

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

- `errors` (`stream-mp4-downloads-delete-downloads.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-mp4-downloads-delete-downloads.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-mp4-downloads-delete-downloads.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-mp4-downloads-delete-downloads.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/downloads-default/methods/delete/index.md
