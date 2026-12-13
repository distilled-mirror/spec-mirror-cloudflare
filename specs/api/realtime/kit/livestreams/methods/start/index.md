---
title: "Start livestreaming a meeting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Start livestreaming a meeting

Path: API Reference › Realtime › Kit › Livestreams

`POST /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/livestreams`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/livestreams`

Starts livestream of a meeting associated with the given meeting ID. Retreive the meeting ID using the `Create a meeting` API.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`start-livestreaming.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`start-livestreaming.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`start-livestreaming.path.meeting_id`; string, required) — ID of the meeting
  - format: `uuid`

## Request body

_Required._

- `name` (`start-livestreaming.name`; string, optional, nullable)
  - pattern: `^[a-zA-Z0-9-_]*$`
- `video_config` (`start-livestreaming.video_config`; object, optional)
  - `height` (`start-livestreaming.video_config.height`; integer, optional) — Height of the livestreaming video in pixels
  - `width` (`start-livestreaming.video_config.width`; integer, optional) — Width of the livestreaming video in pixels

## Example requests

### example-1

```json
{
  "name": "prdmmp-xhycsl"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit livestreams start <meeting-id> \
    --app-id <app-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/livestreams \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"prdmmp-xhycsl"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.livestreams.startLivestreamingAMeeting(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
    name: 'prdmmp-xhycsl',
  },
);

console.log(response.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.livestreams.start_livestreaming_a_meeting(
    meeting_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    name="prdmmp-xhycsl",
)
print(response.data)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/realtime_kit"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.RealtimeKit.Livestreams.StartLivestreamingAMeeting(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.LivestreamStartLivestreamingAMeetingParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Name: cloudflare.F("prdmmp-xhycsl"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Data)
}

```

## Responses

### 201

Created

#### Example

```json
{
  "data": {
    "id": "b60ef3da-fbbb-441b-9168-8235b0035248",
    "ingest_server": "rtmps://live.cloudflare.com:443/live/",
    "meeting_id": "bbb87945-df1c-49d9-8159-262a7ae6cfde",
    "name": "test",
    "playback_url": "https://customer-s8oj0c1n5ek8ah1e.cloudflarestream.com/7de6a3fec0f9c05bf1df140950d3a237/manifest/video.m3u8",
    "status": "LIVE",
    "stream_key": "f26566285faca6fbe2e79a73a66rsrrsrrsr3cde23a2bb7dbc6c2c1761b98f4e4"
  },
  "success": true
}
```

- `data` (`start-livestreaming.response.201.data`; object, required)
  - `id` (`start-livestreaming.response.201.data.id`; string, required) — ID of the livestream.
    - format: `uuid`
  - `ingest_server` (`start-livestreaming.response.201.data.ingest_server`; string, required) — The server URL to which the RTMP encoder sends the video and audio data.
  - `meeting_id` (`start-livestreaming.response.201.data.meeting_id`; string, required, nullable) — ID of the meeting being livestreamed, if any.
  - `name` (`start-livestreaming.response.201.data.name`; string, required, nullable) — Name of the livestream.
  - `playback_url` (`start-livestreaming.response.201.data.playback_url`; string, required) — The web address that viewers can use to watch the livestream.
  - `status` (`start-livestreaming.response.201.data.status`; string, required) — Status of the livestream.
    - one of `"LIVE"`, `"IDLE"`, `"ERRORED"`, `"INVOKED"`, `"METRICS_READY"`
  - `stream_key` (`start-livestreaming.response.201.data.stream_key`; string, required) — Unique key for accessing each livestream. Empty if the livestream is disabled.
- `success` (`start-livestreaming.response.201.success`; boolean, required)

### 4XX

Failure response

#### Example

```json
{
  "error": {
    "code": 0,
    "details": [
      {
        "code": "string",
        "field": "string",
        "location": "path",
        "message": "string"
      }
    ],
    "message": "string",
    "reason": "participant_token_expired"
  },
  "success": false
}
```

- `error` (`start-livestreaming.response.4XX.error`; object, required)
  - `code` (`start-livestreaming.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`start-livestreaming.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`start-livestreaming.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`start-livestreaming.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`start-livestreaming.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`start-livestreaming.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`start-livestreaming.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`start-livestreaming.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`start-livestreaming.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/livestreams/methods/start/index.md
