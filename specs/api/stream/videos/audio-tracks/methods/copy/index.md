---
title: "Add audio tracks to a video"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add audio tracks to a video

Path: API Reference › Stream › Videos › Audio Tracks

`POST /accounts/{account_id}/stream/{identifier}/audio/copy`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/audio/copy`

Adds an additional audio track to a video using the provided audio track URL.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`add-audio-track.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `identifier` (`add-audio-track.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

## Request body

_Required._

- `label` (`add-audio-track.label`; string, required) — A string to uniquely identify the track amongst other audio track labels for the specified video.
  - example: `"director commentary"`
- `url` (`add-audio-track.url`; string, optional) — An audio track URL. The server must be publicly routable and support `HTTP HEAD` requests and `HTTP GET` range requests. The server should respond to `HTTP HEAD` requests with a `content-range` header that includes the size of the file.
  - format: `uri` · example: `"https://www.examplestorage.com/audio_file.mp3"`

## Example request

```json
{
  "label": "director commentary",
  "url": "https://www.examplestorage.com/audio_file.mp3"
}
```

## Code samples

### cf CLI

```cf
cf stream videos audio-tracks copy <identifier> \
    --label <label>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/audio/copy \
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

const audio = await client.stream.audioTracks.copy('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  label: 'director commentary',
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
audio = client.stream.audio_tracks.copy(
    identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    label="director commentary",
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
  audio, err := client.Stream.AudioTracks.Copy(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    stream.AudioTrackCopyParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Label: cloudflare.F("director commentary"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", audio.UID)
}

```

## Responses

### 200

Add audio tracks to a video.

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

- `errors` (`add-audio-track.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`add-audio-track.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`add-audio-track.response.200.errors.message`; string, required)
  - `documentation_url` (`add-audio-track.response.200.errors.documentation_url`; string, optional)
  - `source` (`add-audio-track.response.200.errors.source`; object, optional)
    - `pointer` (`add-audio-track.response.200.errors.source.pointer`; string, optional)
- `messages` (`add-audio-track.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`add-audio-track.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`add-audio-track.response.200.messages.message`; string, required)
  - `documentation_url` (`add-audio-track.response.200.messages.documentation_url`; string, optional)
  - `source` (`add-audio-track.response.200.messages.source`; object, optional)
    - `pointer` (`add-audio-track.response.200.messages.source.pointer`; string, optional)
- `success` (`add-audio-track.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`add-audio-track.response.200.result`; object, optional)
  - `default` (`add-audio-track.response.200.result.default`; boolean, optional) — Denotes whether the audio track will be played by default in a player.
    - default: `false`
  - `label` (`add-audio-track.response.200.result.label`; string, optional) — A string to uniquely identify the track amongst other audio track labels for the specified video.
    - example: `"director commentary"`
  - `status` (`add-audio-track.response.200.result.status`; string, optional) — Specifies the processing status of the video.
    - one of `"queued"`, `"ready"`, `"error"`
  - `uid` (`add-audio-track.response.200.result.uid`; string, optional) — A Cloudflare-generated unique identifier for a media item.
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

### 4XX

Add audio tracks to a video response failure.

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

- `errors` (`add-audio-track.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`add-audio-track.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`add-audio-track.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`add-audio-track.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/audio-tracks/methods/copy/index.md
