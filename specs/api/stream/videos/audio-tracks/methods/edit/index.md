---
title: "Edit additional audio tracks on a video"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit additional audio tracks on a video

Path: API Reference › Stream › Videos › Audio Tracks

`PATCH /accounts/{account_id}/stream/{identifier}/audio/{audio_identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/audio/{audio_identifier}`

Edits additional audio tracks on a video. Editing the default status of an audio track to `true` will mark all other audio tracks on the video default status to `false`.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`edit-audio-tracks.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `identifier` (`edit-audio-tracks.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `audio_identifier` (`edit-audio-tracks.path.audio_identifier`; string, required) — The unique identifier for an additional audio track.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

## Request body

_Required._

- `default` (`edit-audio-tracks.default`; boolean, optional) — Denotes whether the audio track will be played by default in a player.
  - default: `false`
- `label` (`edit-audio-tracks.label`; string, optional) — A string to uniquely identify the track amongst other audio track labels for the specified video.
  - example: `"director commentary"`

## Example request

```json
{
  "default": false,
  "label": "director commentary"
}
```

## Code samples

### cf CLI

```cf
cf stream videos audio-tracks edit <audio-identifier> \
    --identifier <identifier>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/audio/$AUDIO_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"label":"director commentary"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const audio = await client.stream.audioTracks.edit('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  identifier: 'ea95132c15732412d22c1476fa83f27a',
});

console.log(audio.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
audio = client.stream.audio_tracks.edit(
    audio_identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    identifier="ea95132c15732412d22c1476fa83f27a",
)
print(audio.uid)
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
  audio, err := client.Stream.AudioTracks.Edit(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    "ea95132c15732412d22c1476fa83f27a",
    stream.AudioTrackEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", audio.UID)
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
```

## Responses

### 200

Edits additional audio tracks on a video.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "default": false,
    "label": "director commentary",
    "status": "queued",
    "uid": "ea95132c15732412d22c1476fa83f27a"
  }
}
```

- `errors` (`edit-audio-tracks.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`edit-audio-tracks.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`edit-audio-tracks.response.200.errors.message`; string, required)
  - `documentation_url` (`edit-audio-tracks.response.200.errors.documentation_url`; string, optional)
  - `source` (`edit-audio-tracks.response.200.errors.source`; object, optional)
    - `pointer` (`edit-audio-tracks.response.200.errors.source.pointer`; string, optional)
- `messages` (`edit-audio-tracks.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`edit-audio-tracks.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`edit-audio-tracks.response.200.messages.message`; string, required)
  - `documentation_url` (`edit-audio-tracks.response.200.messages.documentation_url`; string, optional)
  - `source` (`edit-audio-tracks.response.200.messages.source`; object, optional)
    - `pointer` (`edit-audio-tracks.response.200.messages.source.pointer`; string, optional)
- `success` (`edit-audio-tracks.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`edit-audio-tracks.response.200.result`; object, optional)
  - `default` (`edit-audio-tracks.response.200.result.default`; boolean, optional) — Denotes whether the audio track will be played by default in a player.
    - default: `false`
  - `label` (`edit-audio-tracks.response.200.result.label`; string, optional) — A string to uniquely identify the track amongst other audio track labels for the specified video.
    - example: `"director commentary"`
  - `status` (`edit-audio-tracks.response.200.result.status`; string, optional) — Specifies the processing status of the video.
    - one of `"queued"`, `"ready"`, `"error"`
  - `uid` (`edit-audio-tracks.response.200.result.uid`; string, optional) — A Cloudflare-generated unique identifier for a media item.
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

### 4XX

Edits additional audio tracks on a video response failure.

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

- `errors` (`edit-audio-tracks.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`edit-audio-tracks.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`edit-audio-tracks.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`edit-audio-tracks.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/audio-tracks/methods/edit/index.md
