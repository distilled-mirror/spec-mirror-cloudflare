---
title: "Delete additional audio tracks on a video"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete additional audio tracks on a video

Path: API Reference › Stream › Videos › Audio Tracks

`DELETE /accounts/{account_id}/stream/{identifier}/audio/{audio_identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/audio/{audio_identifier}`

Deletes additional audio tracks on a video. Deleting a default audio track is not allowed. You must assign another audio track as default prior to deletion.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete-audio-tracks.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `identifier` (`delete-audio-tracks.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `audio_identifier` (`delete-audio-tracks.path.audio_identifier`; string, required) — The unique identifier for an additional audio track.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

## Code samples

### cf CLI

```cf
cf stream videos audio-tracks delete <audio-identifier> \
    --identifier <identifier>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/audio/$AUDIO_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const audioTrack = await client.stream.audioTracks.delete('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  identifier: 'ea95132c15732412d22c1476fa83f27a',
});

console.log(audioTrack);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
audio_track = client.stream.audio_tracks.delete(
    audio_identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    identifier="ea95132c15732412d22c1476fa83f27a",
)
print(audio_track)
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
  audioTrack, err := client.Stream.AudioTracks.Delete(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    "ea95132c15732412d22c1476fa83f27a",
    stream.AudioTrackDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", audioTrack)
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

Deletes additional audio tracks on a video.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "ok"
}
```

- `errors` (`delete-audio-tracks.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-audio-tracks.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-audio-tracks.response.200.errors.message`; string, required)
  - `documentation_url` (`delete-audio-tracks.response.200.errors.documentation_url`; string, optional)
  - `source` (`delete-audio-tracks.response.200.errors.source`; object, optional)
    - `pointer` (`delete-audio-tracks.response.200.errors.source.pointer`; string, optional)
- `messages` (`delete-audio-tracks.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-audio-tracks.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-audio-tracks.response.200.messages.message`; string, required)
  - `documentation_url` (`delete-audio-tracks.response.200.messages.documentation_url`; string, optional)
  - `source` (`delete-audio-tracks.response.200.messages.source`; object, optional)
    - `pointer` (`delete-audio-tracks.response.200.messages.source.pointer`; string, optional)
- `success` (`delete-audio-tracks.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`delete-audio-tracks.response.200.result`; string, optional)
  - example: `"ok"`

### 4XX

Deletes additional audio tracks on a video response failure.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "ok"
}
```

- `errors` (`delete-audio-tracks.response.4XX.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-audio-tracks.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-audio-tracks.response.4XX.errors.message`; string, required)
  - `documentation_url` (`delete-audio-tracks.response.4XX.errors.documentation_url`; string, optional)
  - `source` (`delete-audio-tracks.response.4XX.errors.source`; object, optional)
    - `pointer` (`delete-audio-tracks.response.4XX.errors.source.pointer`; string, optional)
- `messages` (`delete-audio-tracks.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-audio-tracks.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-audio-tracks.response.4XX.messages.message`; string, required)
  - `documentation_url` (`delete-audio-tracks.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`delete-audio-tracks.response.4XX.messages.source`; object, optional)
    - `pointer` (`delete-audio-tracks.response.4XX.messages.source.pointer`; string, optional)
- `success` (`delete-audio-tracks.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`delete-audio-tracks.response.4XX.result`; string, optional)
  - example: `"ok"`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/audio-tracks/methods/delete/index.md
