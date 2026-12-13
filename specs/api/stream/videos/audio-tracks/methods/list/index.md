---
title: "List additional audio tracks on a video"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List additional audio tracks on a video

Path: API Reference › Stream › Videos › Audio Tracks

`GET /accounts/{account_id}/stream/{identifier}/audio`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/audio`

Lists additional audio tracks on a video. Note this API will not return information for audio attached to the video upload.

Accepted token permissions (at least one required): `Stream Metadata Read`, `AI Search Index Engine`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-audio-tracks.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `identifier` (`list-audio-tracks.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

## Code samples

### cf CLI

```cf
cf stream videos audio-tracks list \
    --identifier <identifier>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/audio \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const audioTrack = await client.stream.audioTracks.get('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(audioTrack.audio);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
audio_track = client.stream.audio_tracks.get(
    identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(audio_track.audio)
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
  audioTrack, err := client.Stream.AudioTracks.Get(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    stream.AudioTrackGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", audioTrack.Audio)
}

```

### Terraform

```terraform
resource "cloudflare_stream_audio_track" "example_stream_audio_track" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  identifier = "ea95132c15732412d22c1476fa83f27a"
  audio_identifier = "ea95132c15732412d22c1476fa83f27a"
  default = true
  label = "director commentary"
}

data "cloudflare_stream_audio_track" "example_stream_audio_track" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  identifier = "ea95132c15732412d22c1476fa83f27a"
}
```

## Responses

### 200

Lists additional audio tracks on a video.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "audio": [
      {
        "default": false,
        "label": "director commentary",
        "status": "queued",
        "uid": "ea95132c15732412d22c1476fa83f27a"
      }
    ]
  }
}
```

- `errors` (`list-audio-tracks.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`list-audio-tracks.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-audio-tracks.response.200.errors.message`; string, required)
  - `documentation_url` (`list-audio-tracks.response.200.errors.documentation_url`; string, optional)
  - `source` (`list-audio-tracks.response.200.errors.source`; object, optional)
    - `pointer` (`list-audio-tracks.response.200.errors.source.pointer`; string, optional)
- `messages` (`list-audio-tracks.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`list-audio-tracks.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-audio-tracks.response.200.messages.message`; string, required)
  - `documentation_url` (`list-audio-tracks.response.200.messages.documentation_url`; string, optional)
  - `source` (`list-audio-tracks.response.200.messages.source`; object, optional)
    - `pointer` (`list-audio-tracks.response.200.messages.source.pointer`; string, optional)
- `success` (`list-audio-tracks.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`list-audio-tracks.response.200.result`; object, optional)
  - `audio` (`list-audio-tracks.response.200.result.audio`; array of object, optional) — Array of audio tracks for the video.
    - `default` (`list-audio-tracks.response.200.result.audio.default`; boolean, optional) — Denotes whether the audio track will be played by default in a player.
      - default: `false`
    - `label` (`list-audio-tracks.response.200.result.audio.label`; string, optional) — A string to uniquely identify the track amongst other audio track labels for the specified video.
      - example: `"director commentary"`
    - `status` (`list-audio-tracks.response.200.result.audio.status`; string, optional) — Specifies the processing status of the video.
      - one of `"queued"`, `"ready"`, `"error"`
    - `uid` (`list-audio-tracks.response.200.result.audio.uid`; string, optional) — A Cloudflare-generated unique identifier for a media item.
      - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

### 4XX

Lists additional audio tracks on a video response failure.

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

- `errors` (`list-audio-tracks.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`list-audio-tracks.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`list-audio-tracks.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`list-audio-tracks.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/audio-tracks/methods/list/index.md
