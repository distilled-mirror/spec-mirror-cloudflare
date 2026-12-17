---
title: "Upload videos via direct upload URLs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload videos via direct upload URLs

Path: API Reference › Stream › Videos › Direct Upload

`POST /accounts/{account_id}/stream/direct_upload`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/direct_upload`

Creates a direct upload endpoint that allows an end-user to upload a video without an API key. `encodingMode` is fixed when the upload URL is created and cannot be changed when the generated URL is used.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-videos-upload-videos-via-direct-upload-ur-ls.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `Upload-Creator` (`stream-videos-upload-videos-via-direct-upload-ur-ls.header.Upload-Creator`; string, optional) — A user-defined identifier for the media creator.
  - maxLength: `64` · example: `"creator-id_abcde12345"`

## Request body

_Required._

- `maxDurationSeconds` (`stream-videos-upload-videos-via-direct-upload-ur-ls.maxDurationSeconds`; integer, required) — The maximum duration in seconds for a video upload. Can be set for a video that is not yet uploaded to limit its duration. Uploads that exceed the specified duration will fail during processing. A value of `-1` means the value is unknown.
  - maximum: `36000` · minimum: `1`
- `allowedOrigins` (`stream-videos-upload-videos-via-direct-upload-ur-ls.allowedOrigins`; array of string, optional) — Lists the origins allowed to display the video. Enter allowed origin domains in an array and use `*` for wildcard subdomains. Empty arrays allow the video to be viewed on any origin.
  - example: `["example.com"]`
- `creator` (`stream-videos-upload-videos-via-direct-upload-ur-ls.creator`; string, optional) — A user-defined identifier for the media creator.
  - maxLength: `64` · example: `"creator-id_abcde12345"`
- `encodingMode` (`stream-videos-upload-videos-via-direct-upload-ur-ls.encodingMode`; string, optional) — Specifies whether to generate a preview rendition before the standard encoding ladder. `default` generates only the standard encoding ladder. `previewFirst` generates a preview rendition first.
  - one of `"default"`, `"previewFirst"` · default: `"default"`
- `expiry` (`stream-videos-upload-videos-via-direct-upload-ur-ls.expiry`; string, optional) — The date and time after upload when videos will not be accepted. Defaults to 30 minutes from creation.
  - format: `date-time` · example: `"2021-01-02T02:20:00Z"`
- `meta` (`stream-videos-upload-videos-via-direct-upload-ur-ls.meta`; object, optional) — A user modifiable key-value store used to reference other systems of record for managing videos.
  - example: `{"name":"video12345.mp4"}`
- `requireSignedURLs` (`stream-videos-upload-videos-via-direct-upload-ur-ls.requireSignedURLs`; boolean, optional) — Indicates whether the video can be a accessed using the UID. When set to `true`, a signed token must be generated with a signing key to view the video.
  - default: `false` · example: `true`
- `scheduledDeletion` (`stream-videos-upload-videos-via-direct-upload-ur-ls.scheduledDeletion`; string, optional, nullable) — Indicates the date and time at which the video will be deleted. Omit the field to indicate no change, or include with a `null` value to remove an existing scheduled deletion. If specified, must be at least 30 days from upload time.
  - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
- `thumbnailTimestampPct` (`stream-videos-upload-videos-via-direct-upload-ur-ls.thumbnailTimestampPct`; number, optional) — The timestamp for a thumbnail image calculated as a percentage value of the video's duration. To convert from a second-wise timestamp to a percentage, divide the desired timestamp by the total duration of the video. If this value is not set, the default thumbnail image is taken from 0s of the video.
  - maximum: `1` · minimum: `0` · default: `0` · example: `0.529241`
- `watermark` (`stream-videos-upload-videos-via-direct-upload-ur-ls.watermark`; object, optional)
  - `uid` (`stream-videos-upload-videos-via-direct-upload-ur-ls.watermark.uid`; string, optional) — The unique identifier for the watermark profile.
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

## Example request

```json
{
  "allowedOrigins": [
    "example.com"
  ],
  "creator": "creator-id_abcde12345",
  "encodingMode": "default",
  "expiry": "2021-01-02T02:20:00Z",
  "maxDurationSeconds": 1,
  "meta": {
    "name": "video12345.mp4"
  },
  "requireSignedURLs": true,
  "scheduledDeletion": "2014-01-02T02:20:00Z",
  "thumbnailTimestampPct": 0.529241,
  "watermark": {
    "uid": "ea95132c15732412d22c1476fa83f27a"
  }
}
```

## Code samples

### cf CLI

```cf
cf stream videos direct-upload create \
    --max-duration-seconds <max-duration-seconds>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/direct_upload \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"maxDurationSeconds":0}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const directUpload = await client.stream.directUpload.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  maxDurationSeconds: 1,
});

console.log(directUpload.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
direct_upload = client.stream.direct_upload.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    max_duration_seconds=1,
)
print(direct_upload.uid)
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
  directUpload, err := client.Stream.DirectUpload.New(context.TODO(), stream.DirectUploadNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    MaxDurationSeconds: cloudflare.F(int64(1)),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", directUpload.UID)
}

```

## Responses

### 200

Upload videos via direct upload URLs response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "scheduledDeletion": "2014-01-02T02:20:00Z",
    "uid": "ea95132c15732412d22c1476fa83f27a",
    "uploadURL": "www.example.com/samplepath",
    "watermark": {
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
}
```

- `errors` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.errors.source`; object, optional)
    - `pointer` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.messages.source`; object, optional)
    - `pointer` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result`; object, optional)
  - `scheduledDeletion` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.scheduledDeletion`; string, optional, nullable) — Indicates the date and time at which the video will be deleted. Omit the field to indicate no change, or include with a `null` value to remove an existing scheduled deletion. If specified, must be at least 30 days from upload time.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `uid` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.uid`; string, optional) — A Cloudflare-generated unique identifier for a media item.
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
  - `uploadURL` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.uploadURL`; string, optional) — The URL an unauthenticated upload can use for a single `HTTP POST multipart/form-data` request.
    - example: `"www.example.com/samplepath"`
  - `watermark` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark`; object, optional)
    - `created` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.created`; string, optional) — The date and a time a watermark profile was created.
      - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
    - `downloadedFrom` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.downloadedFrom`; string, optional) — The source URL for a downloaded image. If the watermark profile was created via direct upload, this field is null.
      - example: `"https://company.com/logo.png"`
    - `height` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.height`; integer, optional) — The height of the image in pixels.
    - `name` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.name`; string, optional) — A short description of the watermark profile.
      - default: `""` · example: `"Marketing Videos"`
    - `opacity` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.opacity`; number, optional) — The translucency of the image. A value of `0.0` makes the image completely transparent, and `1.0` makes the image completely opaque. Note that if the image is already semi-transparent, setting this to `1.0` will not make the image completely opaque.
      - maximum: `1` · minimum: `0` · default: `1` · example: `0.75`
    - `padding` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.padding`; number, optional) — The whitespace between the adjacent edges (determined by position) of the video and the image. `0.0` indicates no padding, and `1.0` indicates a fully padded video width or length, as determined by the algorithm.
      - maximum: `1` · minimum: `0` · default: `0.05` · example: `0.1`
    - `position` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.position`; string, optional) — The location of the image. Valid positions are: `upperRight`, `upperLeft`, `lowerLeft`, `lowerRight`, and `center`. Note that `center` ignores the `padding` parameter.
      - default: `"upperRight"` · example: `"center"`
    - `scale` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.scale`; number, optional) — The size of the image relative to the overall size of the video. This parameter will adapt to horizontal and vertical videos automatically. `0.0` indicates no scaling (use the size of the image as-is), and `1.0 `fills the entire video.
      - maximum: `1` · minimum: `0` · default: `0.15` · example: `0.1`
    - `size` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.size`; number, optional) — The size of the image in bytes.
      - example: `29472`
    - `uid` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.uid`; string, optional) — The unique identifier for a watermark profile.
      - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
    - `width` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.200.result.watermark.width`; integer, optional) — The width of the image in pixels.

### 4XX

Upload videos via direct upload URLs response failure.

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

- `errors` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-videos-upload-videos-via-direct-upload-ur-ls.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/direct-upload/methods/create/index.md
