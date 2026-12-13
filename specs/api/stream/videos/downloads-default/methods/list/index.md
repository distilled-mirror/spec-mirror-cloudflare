---
title: "List downloads"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List downloads

> **Deprecated.**

Path: API Reference › Stream › Videos › Downloads Default

`GET /accounts/{account_id}/stream/{identifier}/downloads`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/downloads`

Lists the downloads created for a video.

Accepted token permissions (at least one required): `Stream Metadata Read`, `AI Search Index Engine`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`stream-mp4-downloads-list-downloads.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`stream-mp4-downloads-list-downloads.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/downloads \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const download = await client.stream.downloads.get('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(download.audio);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
download = client.stream.downloads.get(
    identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(download.audio)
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
  download, err := client.Stream.Downloads.Get(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    stream.DownloadGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", download.Audio)
}

```

### Terraform

```terraform
resource "cloudflare_stream_download" "example_stream_download" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  identifier = "ea95132c15732412d22c1476fa83f27a"
}

data "cloudflare_stream_download" "example_stream_download" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  identifier = "ea95132c15732412d22c1476fa83f27a"
}
```

## Responses

### 200

List downloads response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "audio": {
      "percentComplete": 100,
      "status": "ready",
      "url": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/downloads/default.mp4"
    },
    "default": {
      "percentComplete": 100,
      "status": "ready",
      "url": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/downloads/default.mp4"
    }
  }
}
```

- `errors` (`stream-mp4-downloads-list-downloads.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-mp4-downloads-list-downloads.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-mp4-downloads-list-downloads.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-mp4-downloads-list-downloads.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-mp4-downloads-list-downloads.response.200.errors.source`; object, optional)
    - `pointer` (`stream-mp4-downloads-list-downloads.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-mp4-downloads-list-downloads.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-mp4-downloads-list-downloads.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-mp4-downloads-list-downloads.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-mp4-downloads-list-downloads.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-mp4-downloads-list-downloads.response.200.messages.source`; object, optional)
    - `pointer` (`stream-mp4-downloads-list-downloads.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-mp4-downloads-list-downloads.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-mp4-downloads-list-downloads.response.200.result`; object, optional) — An object with download type keys. Each key is optional and only present if that download type has been created.
  - `audio` (`stream-mp4-downloads-list-downloads.response.200.result.audio`; object, optional) — The audio-only download. Only present if this download type has been created.
    - `percentComplete` (`stream-mp4-downloads-list-downloads.response.200.result.audio.percentComplete`; number, required) — Indicates the progress as a percentage between 0 and 100.
      - maximum: `100` · minimum: `0`
    - `status` (`stream-mp4-downloads-list-downloads.response.200.result.audio.status`; string, required) — The status of a generated download.
      - one of `"ready"`, `"inprogress"`, `"error"`
    - `url` (`stream-mp4-downloads-list-downloads.response.200.result.audio.url`; string, optional) — The URL to access the generated download.
      - format: `uri` · example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/downloads/default.mp4"`
  - `default` (`stream-mp4-downloads-list-downloads.response.200.result.default`; object, optional) — The default video download. Only present if this download type has been created.
    - `percentComplete` (`stream-mp4-downloads-list-downloads.response.200.result.default.percentComplete`; number, required) — Indicates the progress as a percentage between 0 and 100.
      - maximum: `100` · minimum: `0`
    - `status` (`stream-mp4-downloads-list-downloads.response.200.result.default.status`; string, required) — The status of a generated download.
      - one of `"ready"`, `"inprogress"`, `"error"`
    - `url` (`stream-mp4-downloads-list-downloads.response.200.result.default.url`; string, optional) — The URL to access the generated download.
      - format: `uri` · example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/downloads/default.mp4"`

### 4XX

List downloads response failure.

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

- `errors` (`stream-mp4-downloads-list-downloads.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-mp4-downloads-list-downloads.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-mp4-downloads-list-downloads.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-mp4-downloads-list-downloads.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/downloads-default/methods/list/index.md
