---
title: "List videos"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List videos

Path: API Reference › Stream › Videos

`GET /accounts/{account_id}/stream`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream`

Lists up to 1000 videos from a single request. For a specific range, refer to the optional parameters.

Accepted token permissions (at least one required): `Stream Metadata Read`, `AI Search Index Engine`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-videos-list-videos.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `status` (`stream-videos-list-videos.query.status`; string, optional) — Specifies the processing status for all quality levels for a video.
  - one of `"pendingupload"`, `"downloading"`, `"queued"`, `"inprogress"`, `"ready"`, `"error"`, `"live-inprogress"` · example: `"inprogress"`
- `creator` (`stream-videos-list-videos.query.creator`; string, optional) — A user-defined identifier for the media creator.
  - maxLength: `64` · example: `"creator-id_abcde12345"`
- `type` (`stream-videos-list-videos.query.type`; string, optional) — Specifies whether the video is `vod` or `live`.
  - example: `"live"`
- `asc` (`stream-videos-list-videos.query.asc`; boolean, optional) — Lists videos in ascending order of creation.
  - default: `false` · example: `true`
- `video_name` (`stream-videos-list-videos.query.video_name`; string, optional) — Provides a fast, exact string match on the `name` key in the `meta` field.
  - example: `"puppy.mp4"`
- `search` (`stream-videos-list-videos.query.search`; string, optional) — Provides a partial word match of the `name` key in the `meta` field. Slow for medium to large video libraries. May be unavailable for very large libraries.
  - example: `"puppy.mp4"`
- `start` (`stream-videos-list-videos.query.start`; string, optional) — Lists videos created after the specified date.
  - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
- `end` (`stream-videos-list-videos.query.end`; string, optional) — Lists videos created before the specified date.
  - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
- `include_counts` (`stream-videos-list-videos.query.include_counts`; boolean, optional) — Includes the total number of videos associated with the submitted query parameters.
  - default: `false` · example: `true`
- `id` (`stream-videos-list-videos.query.id`; string, optional) — Filter by video ID(s). Can be a single ID or a comma-separated list of IDs.
  - example: `"ea95132c15732412d22c1476fa83f27a"`
- `name` (`stream-videos-list-videos.query.name`; string, optional) — Filter by video name/UID(s). Can be a single name or a comma-separated list.
- `live_input_id` (`stream-videos-list-videos.query.live_input_id`; string, optional) — Filter by live input ID to find videos associated with a specific live stream.
- `before` (`stream-videos-list-videos.query.before`; string, optional) — Alias for 'end'. Returns videos created before this date/time (RFC 3339 format).
  - format: `date-time`
- `after` (`stream-videos-list-videos.query.after`; string, optional) — Alias for 'start'. Returns videos created after this date/time (RFC 3339 format).
  - format: `date-time`
- `limit` (`stream-videos-list-videos.query.limit`; integer, optional) — Maximum number of videos to return (default 1000, max 1000).
  - maximum: `1000` · minimum: `1`

## Code samples

### cf CLI

```cf
cf stream videos list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const video of client.stream.list({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' })) {
  console.log(video.uid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.stream.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.uid)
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
  page, err := client.Stream.List(context.TODO(), stream.StreamListParams{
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
data "cloudflare_streams" "example_streams" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "ea95132c15732412d22c1476fa83f27a"
  after = "2019-12-27T18:11:19.117Z"
  before = "2019-12-27T18:11:19.117Z"
  creator = "creator-id_abcde12345"
  end = "2014-01-02T02:20:00Z"
  limit = 1
  live_input_id = "live_input_id"
  name = "name"
  search = "puppy.mp4"
  start = "2014-01-02T02:20:00Z"
  status = "inprogress"
  type = "live"
  video_name = "puppy.mp4"
}
```

## Responses

### 200

List videos response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "allowedOrigins": [
        "example.com"
      ],
      "clippedFrom": "ea95132c15732412d22c1476fa83f27a",
      "created": "2014-01-02T02:20:00Z",
      "creator": "creator-id_abcde12345",
      "customerCode": "3rq1kvg6vb54mjjs",
      "duration": 0,
      "encodingMode": "default",
      "input": {
        "height": 0,
        "width": 0
      },
      "liveInput": "fc0a8dc887b16759bfd9ad922230a014",
      "maxDurationSeconds": 1,
      "maxSizeBytes": 0,
      "meta": {
        "name": "video12345.mp4"
      },
      "modified": "2014-01-02T02:20:00Z",
      "playback": {
        "dash": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/manifest/video.mpd",
        "hls": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/manifest/video.m3u8"
      },
      "preview": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/watch",
      "previewStatus": "pending",
      "publicDetails": {
        "channel_link": "string",
        "logo": "string",
        "media_id": 0,
        "share_link": "string",
        "title": "string"
      },
      "readyToStream": true,
      "readyToStreamAt": "2014-01-02T02:20:00Z",
      "requireSignedURLs": true,
      "scheduledDeletion": "2014-01-02T02:20:00Z",
      "size": 4190963,
      "status": {
        "errorReasonCode": "ERR_NON_VIDEO",
        "errorReasonText": "The file was not recognized as a valid video file.",
        "pctComplete": "45",
        "state": "inprogress"
      },
      "thumbnail": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/thumbnails/thumbnail.jpg",
      "thumbnailTimestampPct": 0.529241,
      "uid": "ea95132c15732412d22c1476fa83f27a",
      "uploadExpiry": "2014-01-02T02:20:00Z",
      "uploaded": "2014-01-02T02:20:00Z",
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
  ],
  "range": 1000,
  "total": 35586
}
```

- `errors` (`stream-videos-list-videos.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-videos-list-videos.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-videos-list-videos.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-videos-list-videos.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-videos-list-videos.response.200.errors.source`; object, optional)
    - `pointer` (`stream-videos-list-videos.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-videos-list-videos.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-videos-list-videos.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-videos-list-videos.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-videos-list-videos.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-videos-list-videos.response.200.messages.source`; object, optional)
    - `pointer` (`stream-videos-list-videos.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-videos-list-videos.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-videos-list-videos.response.200.result`; array of object, optional)
  - `allowedOrigins` (`stream-videos-list-videos.response.200.result.allowedOrigins`; array of string, optional) — Lists the origins allowed to display the video. Enter allowed origin domains in an array and use `*` for wildcard subdomains. Empty arrays allow the video to be viewed on any origin.
    - example: `["example.com"]`
  - `clippedFrom` (`stream-videos-list-videos.response.200.result.clippedFrom`; string, optional) — The unique identifier of the source video this video was clipped from.
    - example: `"ea95132c15732412d22c1476fa83f27a"`
  - `created` (`stream-videos-list-videos.response.200.result.created`; string, optional) — The date and time the media item was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `creator` (`stream-videos-list-videos.response.200.result.creator`; string, optional) — A user-defined identifier for the media creator.
    - maxLength: `64` · example: `"creator-id_abcde12345"`
  - `customerCode` (`stream-videos-list-videos.response.200.result.customerCode`; string, optional) — The account's unique customer code.
    - example: `"3rq1kvg6vb54mjjs"`
  - `duration` (`stream-videos-list-videos.response.200.result.duration`; number, optional) — The duration of the video in seconds. A value of `-1` means the duration is unknown. The duration becomes available after the upload and before the video is ready.
  - `encodingMode` (`stream-videos-list-videos.response.200.result.encodingMode`; string, optional) — Specifies whether to generate a preview rendition before the standard encoding ladder. `default` generates only the standard encoding ladder. `previewFirst` generates a preview rendition first.
    - one of `"default"`, `"previewFirst"` · default: `"default"`
  - `input` (`stream-videos-list-videos.response.200.result.input`; object, optional)
    - `height` (`stream-videos-list-videos.response.200.result.input.height`; integer, optional) — The video height in pixels. A value of `-1` means the height is unknown. The value becomes available after the upload and before the video is ready.
    - `width` (`stream-videos-list-videos.response.200.result.input.width`; integer, optional) — The video width in pixels. A value of `-1` means the width is unknown. The value becomes available after the upload and before the video is ready.
  - `liveInput` (`stream-videos-list-videos.response.200.result.liveInput`; string, optional) — The live input ID used to upload a video with Stream Live.
    - maxLength: `32` · example: `"fc0a8dc887b16759bfd9ad922230a014"`
  - `maxDurationSeconds` (`stream-videos-list-videos.response.200.result.maxDurationSeconds`; integer, optional) — The maximum duration in seconds for a video upload. Can be set for a video that is not yet uploaded to limit its duration. Uploads that exceed the specified duration will fail during processing. A value of `-1` means the value is unknown.
    - maximum: `36000` · minimum: `1`
  - `maxSizeBytes` (`stream-videos-list-videos.response.200.result.maxSizeBytes`; integer, optional) — The maximum size in bytes for the video upload.
    - format: `int64`
  - `meta` (`stream-videos-list-videos.response.200.result.meta`; object, optional) — A user modifiable key-value store used to reference other systems of record for managing videos.
    - example: `{"name":"video12345.mp4"}`
  - `modified` (`stream-videos-list-videos.response.200.result.modified`; string, optional) — The date and time the media item was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `playback` (`stream-videos-list-videos.response.200.result.playback`; object, optional)
    - `dash` (`stream-videos-list-videos.response.200.result.playback.dash`; string, optional) — DASH Media Presentation Description for the video.
      - example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/manifest/video.mpd"`
    - `hls` (`stream-videos-list-videos.response.200.result.playback.hls`; string, optional) — The HLS manifest for the video.
      - example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/manifest/video.m3u8"`
  - `preview` (`stream-videos-list-videos.response.200.result.preview`; string, optional) — The video's preview page URI. This field is omitted until encoding is complete.
    - format: `uri` · example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/watch"`
  - `previewStatus` (`stream-videos-list-videos.response.200.result.previewStatus`; string, optional, nullable) — Reports the current status of preview generation. This value is `null` when `encodingMode` is `default`.
    - one of `"pending"`, `"ready"`, `"error"`, `"not-eligible-container"`, `"not-eligible-video-codec"`, `"not-eligible-audio-codec"`, `"not-eligible-resolution"`, `"not-eligible-bitrate"`, `"not-eligible-gop"`, `"not-eligible-pixel-format"`, `"not-eligible-edit-list"`
  - `publicDetails` (`stream-videos-list-videos.response.200.result.publicDetails`; object, optional) — Public details for the video including title, share link, channel link, and logo.
    - `channel_link` (`stream-videos-list-videos.response.200.result.publicDetails.channel_link`; string, optional, nullable)
    - `logo` (`stream-videos-list-videos.response.200.result.publicDetails.logo`; string, optional, nullable)
    - `media_id` (`stream-videos-list-videos.response.200.result.publicDetails.media_id`; integer, optional)
    - `share_link` (`stream-videos-list-videos.response.200.result.publicDetails.share_link`; string, optional, nullable)
    - `title` (`stream-videos-list-videos.response.200.result.publicDetails.title`; string, optional, nullable)
  - `readyToStream` (`stream-videos-list-videos.response.200.result.readyToStream`; boolean, optional) — Indicates whether the video is playable. The field is empty if the video is not ready for viewing or the live stream is still in progress.
    - example: `true`
  - `readyToStreamAt` (`stream-videos-list-videos.response.200.result.readyToStreamAt`; string, optional) — Indicates the time at which the video became playable. The field is empty if the video is not ready for viewing or the live stream is still in progress.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `requireSignedURLs` (`stream-videos-list-videos.response.200.result.requireSignedURLs`; boolean, optional) — Indicates whether the video can be a accessed using the UID. When set to `true`, a signed token must be generated with a signing key to view the video.
    - default: `false` · example: `true`
  - `scheduledDeletion` (`stream-videos-list-videos.response.200.result.scheduledDeletion`; string, optional, nullable) — Indicates the date and time at which the video will be deleted. Omit the field to indicate no change, or include with a `null` value to remove an existing scheduled deletion. If specified, must be at least 30 days from upload time.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `size` (`stream-videos-list-videos.response.200.result.size`; number, optional) — The size of the media item in bytes.
    - example: `4190963`
  - `status` (`stream-videos-list-videos.response.200.result.status`; object, optional) — Specifies a detailed status for a video. If the `state` is `inprogress` or `error`, the `step` field returns `encoding` or `manifest`. If the `state` is `inprogress`, `pctComplete` returns a number between 0 and 100 to indicate the approximate percent of completion. If the `state` is `error`, `errorReasonCode` and `errorReasonText` provide additional details.
    - `errorReasonCode` (`stream-videos-list-videos.response.200.result.status.errorReasonCode`; string, optional) — Specifies why the video failed to encode. This field is empty if the video is not in an `error` state. Preferred for programmatic use.
      - example: `"ERR_NON_VIDEO"`
    - `errorReasonText` (`stream-videos-list-videos.response.200.result.status.errorReasonText`; string, optional) — Specifies why the video failed to encode using a human readable error message in English. This field is empty if the video is not in an `error` state.
      - example: `"The file was not recognized as a valid video file."`
    - `pctComplete` (`stream-videos-list-videos.response.200.result.status.pctComplete`; string, optional) — Indicates the progress as a percentage between 0 and 100.
      - example: `"45"`
    - `state` (`stream-videos-list-videos.response.200.result.status.state`; string, optional) — Specifies the processing status for all quality levels for a video.
      - one of `"pendingupload"`, `"downloading"`, `"queued"`, `"inprogress"`, `"ready"`, `"error"`, `"live-inprogress"` · example: `"inprogress"`
  - `thumbnail` (`stream-videos-list-videos.response.200.result.thumbnail`; string, optional) — The media item's thumbnail URI. This field is omitted until encoding is complete.
    - format: `uri` · example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/thumbnails/thumbnail.jpg"`
  - `thumbnailTimestampPct` (`stream-videos-list-videos.response.200.result.thumbnailTimestampPct`; number, optional) — The timestamp for a thumbnail image calculated as a percentage value of the video's duration. To convert from a second-wise timestamp to a percentage, divide the desired timestamp by the total duration of the video. If this value is not set, the default thumbnail image is taken from 0s of the video.
    - maximum: `1` · minimum: `0` · default: `0` · example: `0.529241`
  - `uid` (`stream-videos-list-videos.response.200.result.uid`; string, optional) — A Cloudflare-generated unique identifier for a media item.
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
  - `uploadExpiry` (`stream-videos-list-videos.response.200.result.uploadExpiry`; string, optional) — The date and time when the video upload URL is no longer valid for direct user uploads.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `uploaded` (`stream-videos-list-videos.response.200.result.uploaded`; string, optional) — The date and time the media item was uploaded.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `watermark` (`stream-videos-list-videos.response.200.result.watermark`; object, optional)
    - `created` (`stream-videos-list-videos.response.200.result.watermark.created`; string, optional) — The date and a time a watermark profile was created.
      - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
    - `downloadedFrom` (`stream-videos-list-videos.response.200.result.watermark.downloadedFrom`; string, optional) — The source URL for a downloaded image. If the watermark profile was created via direct upload, this field is null.
      - example: `"https://company.com/logo.png"`
    - `height` (`stream-videos-list-videos.response.200.result.watermark.height`; integer, optional) — The height of the image in pixels.
    - `name` (`stream-videos-list-videos.response.200.result.watermark.name`; string, optional) — A short description of the watermark profile.
      - default: `""` · example: `"Marketing Videos"`
    - `opacity` (`stream-videos-list-videos.response.200.result.watermark.opacity`; number, optional) — The translucency of the image. A value of `0.0` makes the image completely transparent, and `1.0` makes the image completely opaque. Note that if the image is already semi-transparent, setting this to `1.0` will not make the image completely opaque.
      - maximum: `1` · minimum: `0` · default: `1` · example: `0.75`
    - `padding` (`stream-videos-list-videos.response.200.result.watermark.padding`; number, optional) — The whitespace between the adjacent edges (determined by position) of the video and the image. `0.0` indicates no padding, and `1.0` indicates a fully padded video width or length, as determined by the algorithm.
      - maximum: `1` · minimum: `0` · default: `0.05` · example: `0.1`
    - `position` (`stream-videos-list-videos.response.200.result.watermark.position`; string, optional) — The location of the image. Valid positions are: `upperRight`, `upperLeft`, `lowerLeft`, `lowerRight`, and `center`. Note that `center` ignores the `padding` parameter.
      - default: `"upperRight"` · example: `"center"`
    - `scale` (`stream-videos-list-videos.response.200.result.watermark.scale`; number, optional) — The size of the image relative to the overall size of the video. This parameter will adapt to horizontal and vertical videos automatically. `0.0` indicates no scaling (use the size of the image as-is), and `1.0 `fills the entire video.
      - maximum: `1` · minimum: `0` · default: `0.15` · example: `0.1`
    - `size` (`stream-videos-list-videos.response.200.result.watermark.size`; number, optional) — The size of the image in bytes.
      - example: `29472`
    - `uid` (`stream-videos-list-videos.response.200.result.watermark.uid`; string, optional) — The unique identifier for a watermark profile.
      - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
    - `width` (`stream-videos-list-videos.response.200.result.watermark.width`; integer, optional) — The width of the image in pixels.
- `range` (`stream-videos-list-videos.response.200.range`; integer, optional) — The total number of remaining videos based on cursor position.
  - example: `1000`
- `total` (`stream-videos-list-videos.response.200.total`; integer, optional) — The total number of videos that match the provided filters.
  - example: `35586`

### 4XX

List videos response failure.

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

- `errors` (`stream-videos-list-videos.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-videos-list-videos.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-videos-list-videos.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-videos-list-videos.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/methods/list/index.md
