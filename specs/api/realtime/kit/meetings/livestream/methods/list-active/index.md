---
title: "Fetch active livestreams for a meeting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch active livestreams for a meeting

Path: API Reference › Realtime › Kit › Meetings › Livestream

`GET /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-livestream`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-livestream`

Returns details of all active livestreams for the given meeting ID.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get-v2-meetings-meetingId-active-livestream.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get-v2-meetings-meetingId-active-livestream.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`get-v2-meetings-meetingId-active-livestream.path.meeting_id`; string, required) — ID of the meeting
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf realtime kit meetings livestream list-active <meeting-id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/active-livestream \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.livestreams.getMeetingActiveLivestreams(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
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
response = client.realtime_kit.livestreams.get_meeting_active_livestreams(
    meeting_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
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
  response, err := client.RealtimeKit.Livestreams.GetMeetingActiveLivestreams(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.LivestreamGetMeetingActiveLivestreamsParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Data)
}

```

## Responses

### 200

OK

#### Example

```json
{
  "data": {
    "created_at": "2023-07-15T07:08:26.634Z",
    "disabled": false,
    "external_id": "7de6a3fec0f9c05bf1df140950d3a237",
    "id": "b60ef3da-fbbb-441b-9168-8235b0035248",
    "ingest_server": "rtmps://live.cloudflare.com:443/live/",
    "manual_ingest": false,
    "meeting_id": "bbb87945-df1c-49d9-8159-262a7ae6cfde",
    "name": "test",
    "playback_url": "https://customer-s8oj0c1n5ek8ah1e.cloudflarestream.com/7de6a3fec0f9c05bf1df140950d3a237/manifest/video.m3u8",
    "status": "LIVE",
    "stream_key": "f26566285faca6fbe2e79a73a66rsrrsrrsr3cde23a2bb7dbc6c2c1761b98f4e4",
    "updated_at": "2023-07-15T07:08:40.726Z"
  },
  "success": true
}
```

- `data` (`get-v2-meetings-meetingId-active-livestream.response.200.data`; object, required)
  - `created_at` (`get-v2-meetings-meetingId-active-livestream.response.200.data.created_at`; string, required) — Timestamp the livestream was created at, in ISO format.
    - format: `date-time`
  - `disabled` (`get-v2-meetings-meetingId-active-livestream.response.200.data.disabled`; boolean, required) — Specifies if the livestream is disabled.
  - `external_id` (`get-v2-meetings-meetingId-active-livestream.response.200.data.external_id`; string, required) — ID of the underlying Cloudflare Stream live input.
  - `id` (`get-v2-meetings-meetingId-active-livestream.response.200.data.id`; string, required) — ID of the livestream.
    - format: `uuid`
  - `ingest_server` (`get-v2-meetings-meetingId-active-livestream.response.200.data.ingest_server`; string, required) — The server URL to which the RTMP encoder sends the video and audio data.
  - `manual_ingest` (`get-v2-meetings-meetingId-active-livestream.response.200.data.manual_ingest`; boolean, required) — Specifies if the livestream is ingested manually by an RTMP encoder.
  - `meeting_id` (`get-v2-meetings-meetingId-active-livestream.response.200.data.meeting_id`; string, required, nullable) — ID of the meeting being livestreamed, if any.
  - `name` (`get-v2-meetings-meetingId-active-livestream.response.200.data.name`; string, required, nullable) — Name of the livestream.
  - `playback_url` (`get-v2-meetings-meetingId-active-livestream.response.200.data.playback_url`; string, required) — The web address that viewers can use to watch the livestream.
  - `status` (`get-v2-meetings-meetingId-active-livestream.response.200.data.status`; string, required) — Status of the livestream.
    - one of `"LIVE"`, `"IDLE"`, `"ERRORED"`, `"INVOKED"`, `"METRICS_READY"`
  - `stream_key` (`get-v2-meetings-meetingId-active-livestream.response.200.data.stream_key`; string, required) — Unique key for accessing each livestream. Empty if the livestream is disabled.
  - `updated_at` (`get-v2-meetings-meetingId-active-livestream.response.200.data.updated_at`; string, required) — Timestamp the livestream was last updated at, in ISO format.
    - format: `date-time`
- `success` (`get-v2-meetings-meetingId-active-livestream.response.200.success`; boolean, required)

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

- `error` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error`; object, required)
  - `code` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get-v2-meetings-meetingId-active-livestream.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get-v2-meetings-meetingId-active-livestream.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/livestream/methods/list-active/index.md
