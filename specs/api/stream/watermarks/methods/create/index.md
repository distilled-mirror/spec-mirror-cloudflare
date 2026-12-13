---
title: "Create watermark profiles via basic upload"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create watermark profiles via basic upload

Path: API Reference › Stream › Watermarks

`POST /accounts/{account_id}/stream/watermarks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/watermarks`

Creates watermark profiles using a single `HTTP POST multipart/form-data` request.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body (application/json)

_Required._

- `name` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.name`; string, optional) — A short description of the watermark profile.
  - default: `""` · example: `"Marketing Videos"`
- `opacity` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.opacity`; number, optional) — The translucency of the image. A value of `0.0` makes the image completely transparent, and `1.0` makes the image completely opaque. Note that if the image is already semi-transparent, setting this to `1.0` will not make the image completely opaque.
  - maximum: `1` · minimum: `0` · default: `1` · example: `0.75`
- `padding` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.padding`; number, optional) — The whitespace between the adjacent edges (determined by position) of the video and the image. `0.0` indicates no padding, and `1.0` indicates a fully padded video width or length, as determined by the algorithm.
  - maximum: `1` · minimum: `0` · default: `0.05` · example: `0.1`
- `position` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.position`; string, optional) — The location of the image. Valid positions are: `upperRight`, `upperLeft`, `lowerLeft`, `lowerRight`, and `center`. Note that `center` ignores the `padding` parameter.
  - default: `"upperRight"` · example: `"center"`
- `scale` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.scale`; number, optional) — The size of the image relative to the overall size of the video. This parameter will adapt to horizontal and vertical videos automatically. `0.0` indicates no scaling (use the size of the image as-is), and `1.0 `fills the entire video.
  - maximum: `1` · minimum: `0` · default: `0.15` · example: `0.1`
- `url` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.url`; string, optional) — URL of the watermark image to copy.
  - format: `uri`

## Example request

```json
{
  "name": "Marketing Videos",
  "opacity": 0.75,
  "padding": 0.1,
  "position": "center",
  "scale": 0.1,
  "url": "http://example.com"
}
```

## Request body (multipart/form-data)

- `file` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.multipart-form-data.file`; string, required) — The image file to upload.
  - example: `"@/Users/rchen/Downloads/watermark.png"`
- `name` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.multipart-form-data.name`; string, optional) — A short description of the watermark profile.
  - default: `""` · example: `"Marketing Videos"`
- `opacity` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.multipart-form-data.opacity`; number, optional) — The translucency of the image. A value of `0.0` makes the image completely transparent, and `1.0` makes the image completely opaque. Note that if the image is already semi-transparent, setting this to `1.0` will not make the image completely opaque.
  - maximum: `1` · minimum: `0` · default: `1` · example: `0.75`
- `padding` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.multipart-form-data.padding`; number, optional) — The whitespace between the adjacent edges (determined by position) of the video and the image. `0.0` indicates no padding, and `1.0` indicates a fully padded video width or length, as determined by the algorithm.
  - maximum: `1` · minimum: `0` · default: `0.05` · example: `0.1`
- `position` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.multipart-form-data.position`; string, optional) — The location of the image. Valid positions are: `upperRight`, `upperLeft`, `lowerLeft`, `lowerRight`, and `center`. Note that `center` ignores the `padding` parameter.
  - default: `"upperRight"` · example: `"center"`
- `scale` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.multipart-form-data.scale`; number, optional) — The size of the image relative to the overall size of the video. This parameter will adapt to horizontal and vertical videos automatically. `0.0` indicates no scaling (use the size of the image as-is), and `1.0 `fills the entire video.
  - maximum: `1` · minimum: `0` · default: `0.15` · example: `0.1`

### Example

```text
{
  "file": "@/Users/rchen/Downloads/watermark.png",
  "name": "Marketing Videos",
  "opacity": 0.75,
  "padding": 0.1,
  "position": "center",
  "scale": 0.1
}
```

## Code samples

### cf CLI

```cf
cf stream watermarks create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/watermarks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Marketing Videos","opacity":0.75,"padding":0.1,"position":"center","scale":0.1}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const watermark = await client.stream.watermarks.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(watermark.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
watermark = client.stream.watermarks.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(watermark.uid)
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
  watermark, err := client.Stream.Watermarks.New(context.TODO(), stream.WatermarkNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", watermark.UID)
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

Create watermark profiles via basic upload response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2014-01-02T02:20:00Z",
    "downloadedFrom": "https://company.com/logo.png",
    "height": 0,
    "name": "Marketing Videos",
    "opacity": 0.75,
    "padding": 0.1,
    "position": "center",
    "scale": 0.1,
    "size": 29472,
    "uid": "ea95132c15732412d22c1476fa83f27a",
    "width": 0
  }
}
```

- `errors` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.errors.source`; object, optional)
    - `pointer` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.messages.source`; object, optional)
    - `pointer` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result`; object, optional)
  - `created` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.created`; string, optional) — The date and a time a watermark profile was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `downloadedFrom` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.downloadedFrom`; string, optional) — The source URL for a downloaded image. If the watermark profile was created via direct upload, this field is null.
    - example: `"https://company.com/logo.png"`
  - `height` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.height`; integer, optional) — The height of the image in pixels.
  - `name` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.name`; string, optional) — A short description of the watermark profile.
    - default: `""` · example: `"Marketing Videos"`
  - `opacity` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.opacity`; number, optional) — The translucency of the image. A value of `0.0` makes the image completely transparent, and `1.0` makes the image completely opaque. Note that if the image is already semi-transparent, setting this to `1.0` will not make the image completely opaque.
    - maximum: `1` · minimum: `0` · default: `1` · example: `0.75`
  - `padding` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.padding`; number, optional) — The whitespace between the adjacent edges (determined by position) of the video and the image. `0.0` indicates no padding, and `1.0` indicates a fully padded video width or length, as determined by the algorithm.
    - maximum: `1` · minimum: `0` · default: `0.05` · example: `0.1`
  - `position` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.position`; string, optional) — The location of the image. Valid positions are: `upperRight`, `upperLeft`, `lowerLeft`, `lowerRight`, and `center`. Note that `center` ignores the `padding` parameter.
    - default: `"upperRight"` · example: `"center"`
  - `scale` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.scale`; number, optional) — The size of the image relative to the overall size of the video. This parameter will adapt to horizontal and vertical videos automatically. `0.0` indicates no scaling (use the size of the image as-is), and `1.0 `fills the entire video.
    - maximum: `1` · minimum: `0` · default: `0.15` · example: `0.1`
  - `size` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.size`; number, optional) — The size of the image in bytes.
    - example: `29472`
  - `uid` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.uid`; string, optional) — The unique identifier for a watermark profile.
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
  - `width` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.200.result.width`; integer, optional) — The width of the image in pixels.

### 4XX

Create watermark profiles via basic upload response failure.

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

- `errors` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-watermark-profile-create-watermark-profiles-via-basic-upload.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/watermarks/methods/create/index.md
