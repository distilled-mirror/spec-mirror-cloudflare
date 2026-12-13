---
title: "Create a live input"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a live input

Path: API Reference › Stream › Live Inputs

`POST /accounts/{account_id}/stream/live_inputs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/live_inputs`

Creates a live input, and returns credentials that you or your users can use to stream live video to Cloudflare Stream.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-live-inputs-create-a-live-input.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `Idempotency-Key` (`stream-live-inputs-create-a-live-input.header.Idempotency-Key`; string, optional) — Prevents duplicate live inputs from being created when retrying this request. The key is scoped to the account, may contain up to 255 bytes, and expires six hours after the live input is created. Reusing a key for a deleted input before expiry returns a 409 Conflict response.
  - maxLength: `255`

## Request body

_Required._

- `defaultCreator` (`stream-live-inputs-create-a-live-input.defaultCreator`; string, optional, nullable) — Sets the creator ID asssociated with this live input.
- `deleteRecordingAfterDays` (`stream-live-inputs-create-a-live-input.deleteRecordingAfterDays`; number, optional, nullable) — Indicates the number of days after which the live inputs recordings will be deleted. When a stream completes and the recording is ready, the value is used to calculate a scheduled deletion date for that recording. Omit the field to indicate no change, or include with a `null` value to remove an existing scheduled deletion.
  - minimum: `30` · example: `45`
- `enabled` (`stream-live-inputs-create-a-live-input.enabled`; boolean, optional) — Indicates whether the live input is enabled and can accept streams.
  - default: `true` · example: `true`
- `meta` (`stream-live-inputs-create-a-live-input.meta`; object, optional) — A user modifiable key-value store used to reference other systems of record for managing live inputs.
  - example: `{"name":"test stream 1"}`
- `preferLowLatency` (`stream-live-inputs-create-a-live-input.preferLowLatency`; boolean, optional) — When enabled, the live stream is delivered using Low-Latency HLS (LL-HLS), reducing glass-to-glass latency for viewers at the cost of reduced player compatibility.
  - default: `false` · example: `true`
- `recording` (`stream-live-inputs-create-a-live-input.recording`; object, optional) — Records the input to a Cloudflare Stream video. Behavior depends on the mode. In most cases, the video will initially be viewable as a live video and transition to on-demand after a condition is satisfied.
  - example: `{"hideLiveViewerCount":false,"mode":"off","requireSignedURLs":false,"timeoutSeconds":0}`
  - `allowedOrigins` (`stream-live-inputs-create-a-live-input.recording.allowedOrigins`; array of string, optional) — Lists the origins allowed to display videos created with this input. Enter allowed origin domains in an array and use `*` for wildcard subdomains. An empty array allows videos to be viewed on any origin.
    - example: `["example.com"]`
  - `hideLiveViewerCount` (`stream-live-inputs-create-a-live-input.recording.hideLiveViewerCount`; boolean, optional) — Disables reporting the number of live viewers when this property is set to `true`.
    - default: `false` · example: `true`
  - `mode` (`stream-live-inputs-create-a-live-input.recording.mode`; string, optional) — Specifies the recording behavior for the live input. Set this value to `off` to prevent a recording. Set the value to `automatic` to begin a recording and transition to on-demand after Stream Live stops receiving input.
    - one of `"off"`, `"automatic"` · default: `"off"` · example: `"automatic"`
  - `requireSignedURLs` (`stream-live-inputs-create-a-live-input.recording.requireSignedURLs`; boolean, optional) — Indicates if a video using the live input has the `requireSignedURLs` property set. Also enforces access controls on any video recording of the livestream with the live input.
    - default: `false` · example: `true`
  - `timeoutSeconds` (`stream-live-inputs-create-a-live-input.recording.timeoutSeconds`; integer, optional) — Determines the amount of time a live input configured in `automatic` mode should wait before a recording transitions from live to on-demand. `0` is recommended for most use cases and indicates the platform default should be used.
    - default: `0`

## Example request

```json
{
  "defaultCreator": "string",
  "deleteRecordingAfterDays": 45,
  "enabled": true,
  "meta": {
    "name": "test stream 1"
  },
  "preferLowLatency": true,
  "recording": {
    "hideLiveViewerCount": false,
    "mode": "off",
    "requireSignedURLs": false,
    "timeoutSeconds": 0
  }
}
```

## Code samples

### cf CLI

```cf
cf stream live-inputs create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/live_inputs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"deleteRecordingAfterDays":45,"enabled":true,"meta":{"name":"test stream 1"},"preferLowLatency":true,"recording":{"hideLiveViewerCount":false,"mode":"off","requireSignedURLs":false,"timeoutSeconds":0}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const liveInput = await client.stream.liveInputs.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(liveInput.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
live_input = client.stream.live_inputs.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(live_input.uid)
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
  liveInput, err := client.Stream.LiveInputs.New(context.TODO(), stream.LiveInputNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", liveInput.UID)
}

```

### Terraform

```terraform
resource "cloudflare_stream_live_input" "example_stream_live_input" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  default_creator = "defaultCreator"
  delete_recording_after_days = 45
  enabled = true
  meta = jsonencode({
    name = "test stream 1"
  })
  prefer_low_latency = true
  recording = {
    allowed_origins = ["example.com"]
    hide_live_viewer_count = false
    mode = "off"
    require_signed_urls = false
    timeout_seconds = 0
  }
}
```

## Responses

### 200

Create a live input response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2014-01-02T02:20:00Z",
    "deleteRecordingAfterDays": 45,
    "enabled": true,
    "keysRotatedAt": "2014-01-02T02:20:00Z",
    "meta": {
      "name": "test stream 1"
    },
    "modified": "2014-01-02T02:20:00Z",
    "playback": {
      "dash": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/66be4bf738797e01e1fca35a7bdecdcd/manifest/video.mpd",
      "hls": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/66be4bf738797e01e1fca35a7bdecdcd/manifest/video.m3u8"
    },
    "preferLowLatency": true,
    "recording": {
      "hideLiveViewerCount": false,
      "mode": "off",
      "requireSignedURLs": false,
      "timeoutSeconds": 0
    },
    "rtmps": {
      "streamKey": "2fb3cb9f17e68a2568d6ebed8d5505eak3ceaf8c9b1f395e1b76b79332497cada",
      "url": "rtmps://live.cloudflare.com:443/live/"
    },
    "rtmpsPlayback": {
      "streamKey": "2fb3cb9f17e68a2568d6ebed8d5505eak3ceaf8c9b1f395e1b76b79332497cada",
      "url": "rtmps://live.cloudflare.com:443/live/"
    },
    "srt": {
      "passphrase": "2fb3cb9f17e68a2568d6ebed8d5505eak3ceaf8c9b1f395e1b76b79332497cada",
      "streamId": "f256e6ea9341d51eea64c9454659e576",
      "url": "srt://live.cloudflare.com:778"
    },
    "srtPlayback": {
      "passphrase": "2fb3cb9f17e68a2568d6ebed8d5505eak3ceaf8c9b1f395e1b76b79332497cada",
      "streamId": "f256e6ea9341d51eea64c9454659e576",
      "url": "rtmps://live.cloudflare.com:443/live/"
    },
    "status": null,
    "uid": "66be4bf738797e01e1fca35a7bdecdcd",
    "webRTC": {
      "url": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/b236bde30eb07b9d01318940e5fc3edake34a3efb3896e18f2dc277ce6cc993ad/webRTC/publish"
    },
    "webRTCPlayback": {
      "url": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/b236bde30eb07b9d01318940e5fc3edake34a3efb3896e18f2dc277ce6cc993ad/webRTC/play"
    }
  }
}
```

- `errors` (`stream-live-inputs-create-a-live-input.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-live-inputs-create-a-live-input.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-live-inputs-create-a-live-input.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-live-inputs-create-a-live-input.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-live-inputs-create-a-live-input.response.200.errors.source`; object, optional)
    - `pointer` (`stream-live-inputs-create-a-live-input.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-live-inputs-create-a-live-input.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-live-inputs-create-a-live-input.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-live-inputs-create-a-live-input.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-live-inputs-create-a-live-input.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-live-inputs-create-a-live-input.response.200.messages.source`; object, optional)
    - `pointer` (`stream-live-inputs-create-a-live-input.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-live-inputs-create-a-live-input.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-live-inputs-create-a-live-input.response.200.result`; object, optional) — Details about a live input.
  - `created` (`stream-live-inputs-create-a-live-input.response.200.result.created`; string, optional) — The date and time the live input was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `deleteRecordingAfterDays` (`stream-live-inputs-create-a-live-input.response.200.result.deleteRecordingAfterDays`; number, optional, nullable) — Indicates the number of days after which the live inputs recordings will be deleted. When a stream completes and the recording is ready, the value is used to calculate a scheduled deletion date for that recording. Omit the field to indicate no change, or include with a `null` value to remove an existing scheduled deletion.
    - minimum: `30` · example: `45`
  - `enabled` (`stream-live-inputs-create-a-live-input.response.200.result.enabled`; boolean, optional) — Indicates whether the live input is enabled and can accept streams.
    - default: `true` · example: `true`
  - `keysRotatedAt` (`stream-live-inputs-create-a-live-input.response.200.result.keysRotatedAt`; string, optional, nullable) — The date and time the live input keys were last rotated. Omitted for live inputs that have never had their keys rotated.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `meta` (`stream-live-inputs-create-a-live-input.response.200.result.meta`; object, optional) — A user modifiable key-value store used to reference other systems of record for managing live inputs.
    - example: `{"name":"test stream 1"}`
  - `modified` (`stream-live-inputs-create-a-live-input.response.200.result.modified`; string, optional) — The date and time the live input was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `playback` (`stream-live-inputs-create-a-live-input.response.200.result.playback`; object, optional) — Details for playing a live input's broadcast using the HLS or DASH manifests. URLs reference the live input ID.
    - `dash` (`stream-live-inputs-create-a-live-input.response.200.result.playback.dash`; string, required) — The DASH manifest URL used to play live video, referencing the live input ID.
      - example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/66be4bf738797e01e1fca35a7bdecdcd/manifest/video.mpd"`
    - `hls` (`stream-live-inputs-create-a-live-input.response.200.result.playback.hls`; string, required) — The HLS manifest URL used to play live video, referencing the live input ID.
      - example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/66be4bf738797e01e1fca35a7bdecdcd/manifest/video.m3u8"`
  - `preferLowLatency` (`stream-live-inputs-create-a-live-input.response.200.result.preferLowLatency`; boolean, optional) — When enabled, the live stream is delivered using Low-Latency HLS (LL-HLS), reducing glass-to-glass latency for viewers at the cost of reduced player compatibility.
    - default: `false` · example: `true`
  - `recording` (`stream-live-inputs-create-a-live-input.response.200.result.recording`; object, optional) — Records the input to a Cloudflare Stream video. Behavior depends on the mode. In most cases, the video will initially be viewable as a live video and transition to on-demand after a condition is satisfied.
    - example: `{"hideLiveViewerCount":false,"mode":"off","requireSignedURLs":false,"timeoutSeconds":0}`
    - `allowedOrigins` (`stream-live-inputs-create-a-live-input.response.200.result.recording.allowedOrigins`; array of string, optional) — Lists the origins allowed to display videos created with this input. Enter allowed origin domains in an array and use `*` for wildcard subdomains. An empty array allows videos to be viewed on any origin.
      - example: `["example.com"]`
    - `hideLiveViewerCount` (`stream-live-inputs-create-a-live-input.response.200.result.recording.hideLiveViewerCount`; boolean, optional) — Disables reporting the number of live viewers when this property is set to `true`.
      - default: `false` · example: `true`
    - `mode` (`stream-live-inputs-create-a-live-input.response.200.result.recording.mode`; string, optional) — Specifies the recording behavior for the live input. Set this value to `off` to prevent a recording. Set the value to `automatic` to begin a recording and transition to on-demand after Stream Live stops receiving input.
      - one of `"off"`, `"automatic"` · default: `"off"` · example: `"automatic"`
    - `requireSignedURLs` (`stream-live-inputs-create-a-live-input.response.200.result.recording.requireSignedURLs`; boolean, optional) — Indicates if a video using the live input has the `requireSignedURLs` property set. Also enforces access controls on any video recording of the livestream with the live input.
      - default: `false` · example: `true`
    - `timeoutSeconds` (`stream-live-inputs-create-a-live-input.response.200.result.recording.timeoutSeconds`; integer, optional) — Determines the amount of time a live input configured in `automatic` mode should wait before a recording transitions from live to on-demand. `0` is recommended for most use cases and indicates the platform default should be used.
      - default: `0`
  - `rtmps` (`stream-live-inputs-create-a-live-input.response.200.result.rtmps`; object, optional) — Details for streaming to an live input using RTMPS.
    - `streamKey` (`stream-live-inputs-create-a-live-input.response.200.result.rtmps.streamKey`; string, optional) — The secret key to use when streaming via RTMPS to a live input.
      - example: `"2fb3cb9f17e68a2568d6ebed8d5505eak3ceaf8c9b1f395e1b76b79332497cada"`
    - `url` (`stream-live-inputs-create-a-live-input.response.200.result.rtmps.url`; string, optional) — The RTMPS URL you provide to the broadcaster, which they stream live video to.
      - example: `"rtmps://live.cloudflare.com:443/live/"`
  - `rtmpsPlayback` (`stream-live-inputs-create-a-live-input.response.200.result.rtmpsPlayback`; object, optional) — Details for playback from an live input using RTMPS.
    - `streamKey` (`stream-live-inputs-create-a-live-input.response.200.result.rtmpsPlayback.streamKey`; string, optional) — The secret key to use for playback via RTMPS.
      - example: `"2fb3cb9f17e68a2568d6ebed8d5505eak3ceaf8c9b1f395e1b76b79332497cada"`
    - `url` (`stream-live-inputs-create-a-live-input.response.200.result.rtmpsPlayback.url`; string, optional) — The URL used to play live video over RTMPS.
      - example: `"rtmps://live.cloudflare.com:443/live/"`
  - `srt` (`stream-live-inputs-create-a-live-input.response.200.result.srt`; object, optional) — Details for streaming to a live input using SRT.
    - `passphrase` (`stream-live-inputs-create-a-live-input.response.200.result.srt.passphrase`; string, optional) — The secret key to use when streaming via SRT to a live input.
      - example: `"2fb3cb9f17e68a2568d6ebed8d5505eak3ceaf8c9b1f395e1b76b79332497cada"`
    - `streamId` (`stream-live-inputs-create-a-live-input.response.200.result.srt.streamId`; string, optional) — The identifier of the live input to use when streaming via SRT.
      - example: `"f256e6ea9341d51eea64c9454659e576"`
    - `url` (`stream-live-inputs-create-a-live-input.response.200.result.srt.url`; string, optional) — The SRT URL you provide to the broadcaster, which they stream live video to.
      - example: `"srt://live.cloudflare.com:778"`
  - `srtPlayback` (`stream-live-inputs-create-a-live-input.response.200.result.srtPlayback`; object, optional) — Details for playback from an live input using SRT.
    - `passphrase` (`stream-live-inputs-create-a-live-input.response.200.result.srtPlayback.passphrase`; string, optional) — The secret key to use for playback via SRT.
      - example: `"2fb3cb9f17e68a2568d6ebed8d5505eak3ceaf8c9b1f395e1b76b79332497cada"`
    - `streamId` (`stream-live-inputs-create-a-live-input.response.200.result.srtPlayback.streamId`; string, optional) — The identifier of the live input to use for playback via SRT.
      - example: `"f256e6ea9341d51eea64c9454659e576"`
    - `url` (`stream-live-inputs-create-a-live-input.response.200.result.srtPlayback.url`; string, optional) — The URL used to play live video over SRT.
      - example: `"rtmps://live.cloudflare.com:443/live/"`
  - `status` (`stream-live-inputs-create-a-live-input.response.200.result.status`; string, optional, nullable) — The connection status of a live input.
    - one of `null`, `"connected"`, `"reconnected"`, `"reconnecting"`, `"client_disconnect"`, `"ttl_exceeded"`, `"failed_to_connect"`, `"failed_to_reconnect"`, `"new_configuration_accepted"`
  - `uid` (`stream-live-inputs-create-a-live-input.response.200.result.uid`; string, optional) — A unique identifier for a live input.
    - maxLength: `32` · example: `"66be4bf738797e01e1fca35a7bdecdcd"`
  - `webRTC` (`stream-live-inputs-create-a-live-input.response.200.result.webRTC`; object, optional) — Details for streaming to a live input using WebRTC.
    - `url` (`stream-live-inputs-create-a-live-input.response.200.result.webRTC.url`; string, optional) — The WebRTC URL you provide to the broadcaster, which they stream live video to.
      - example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/b236bde30eb07b9d01318940e5fc3edake34a3efb3896e18f2dc277ce6cc993ad/webRTC/publish"`
  - `webRTCPlayback` (`stream-live-inputs-create-a-live-input.response.200.result.webRTCPlayback`; object, optional) — Details for playback from a live input using WebRTC.
    - `url` (`stream-live-inputs-create-a-live-input.response.200.result.webRTCPlayback.url`; string, optional) — The URL used to play live video over WebRTC.
      - example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/b236bde30eb07b9d01318940e5fc3edake34a3efb3896e18f2dc277ce6cc993ad/webRTC/play"`

### 4XX

Create a live input response failure.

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

- `errors` (`stream-live-inputs-create-a-live-input.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-live-inputs-create-a-live-input.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-live-inputs-create-a-live-input.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-live-inputs-create-a-live-input.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/live-inputs/methods/create/index.md
