---
title: "Fetch livestream details using livestream ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch livestream details using livestream ID

Path: API Reference › Realtime › Kit › Livestreams

`GET /accounts/{account_id}/realtime/kit/{app_id}/livestreams/{livestream_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/livestreams/{livestream_id}`

Returns details of a livestream with sessions for the given livestream ID. Retreive the livestream ID using the `Start livestreaming a meeting` API.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get-v2-livestream-session-livestream-id.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get-v2-livestream-session-livestream-id.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `livestream_id` (`get-v2-livestream-session-livestream-id.path.livestream_id`; string, required)

## Query parameters

- `page_no` (`get-v2-livestream-session-livestream-id.query.page_no`; integer, optional) — The page number from which you want your page search results to be displayed.
- `per_page` (`get-v2-livestream-session-livestream-id.query.per_page`; integer, optional) — Number of results per page.
  - minimum: `1`

## Code samples

### cf CLI

```cf
cf realtime kit livestreams get <livestream-id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/livestreams/$LIVESTREAM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.livestreams.getLivestreamSessionForLivestreamID(
  'livestream_id',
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
response = client.realtime_kit.livestreams.get_livestream_session_for_livestream_id(
    livestream_id="livestream_id",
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
  response, err := client.RealtimeKit.Livestreams.GetLivestreamSessionForLivestreamID(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "livestream_id",
    realtime_kit.LivestreamGetLivestreamSessionForLivestreamIDParams{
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
    "livestream": {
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
    "sessions": [
      {
        "created_at": "2023-07-15T07:08:40.742Z",
        "err_message": null,
        "id": "cf55a850-c3fd-46b5-b5d2-25b3b9aa1686",
        "ingest_seconds": 600,
        "invoked_time": "2023-07-15T07:08:26.634Z",
        "livestream_id": "b60ef3da-fbbb-441b-9168-8235b0035248",
        "started_time": "2023-07-15T07:08:39.000Z",
        "stopped_time": "2023-07-15T07:18:39.000Z",
        "updated_at": "2023-07-15T07:18:40.742Z",
        "viewer_seconds": 1200
      }
    ]
  },
  "paging": {
    "end_offset": 1,
    "start_offset": 1,
    "total_count": 1
  },
  "success": true
}
```

- `data` (`get-v2-livestream-session-livestream-id.response.200.data`; object, required)
  - `livestream` (`get-v2-livestream-session-livestream-id.response.200.data.livestream`; object, required)
    - `created_at` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.created_at`; string, required) — Timestamp the livestream was created at, in ISO format.
      - format: `date-time`
    - `disabled` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.disabled`; boolean, required) — Specifies if the livestream is disabled.
    - `external_id` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.external_id`; string, required) — ID of the underlying Cloudflare Stream live input.
    - `id` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.id`; string, required) — ID of the livestream.
      - format: `uuid`
    - `ingest_server` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.ingest_server`; string, required) — The server URL to which the RTMP encoder sends the video and audio data.
    - `manual_ingest` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.manual_ingest`; boolean, required) — Specifies if the livestream is ingested manually by an RTMP encoder.
    - `meeting_id` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.meeting_id`; string, required, nullable) — ID of the meeting being livestreamed, if any.
    - `name` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.name`; string, required, nullable) — Name of the livestream.
    - `playback_url` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.playback_url`; string, required) — The web address that viewers can use to watch the livestream.
    - `status` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.status`; string, required) — Status of the livestream.
      - one of `"LIVE"`, `"IDLE"`, `"ERRORED"`, `"INVOKED"`, `"METRICS_READY"`
    - `stream_key` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.stream_key`; string, required) — Unique key for accessing each livestream. Empty if the livestream is disabled.
    - `updated_at` (`get-v2-livestream-session-livestream-id.response.200.data.livestream.updated_at`; string, required) — Timestamp the livestream was last updated at, in ISO format.
      - format: `date-time`
  - `sessions` (`get-v2-livestream-session-livestream-id.response.200.data.sessions`; array of object, required)
    - `created_at` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.created_at`; string, required) — Timestamp the livestream session was created at, in ISO format.
      - format: `date-time`
    - `err_message` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.err_message`; string, required, nullable) — Error message, if the livestream session failed.
    - `id` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.id`; string, required) — ID of the livestream session.
      - format: `uuid`
    - `ingest_seconds` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.ingest_seconds`; number, required) — The time duration for which the input was given or the meeting was streamed.
    - `invoked_time` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.invoked_time`; string, required, nullable) — Timestamp the livestream session was invoked at, in ISO format.
      - format: `date-time`
    - `livestream_id` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.livestream_id`; string, required) — ID of the livestream.
      - format: `uuid`
    - `started_time` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.started_time`; string, required, nullable) — Timestamp the livestream session started at, in ISO format.
      - format: `date-time`
    - `stopped_time` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.stopped_time`; string, required, nullable) — Timestamp the livestream session stopped at, in ISO format.
      - format: `date-time`
    - `updated_at` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.updated_at`; string, required) — Timestamp the livestream session was last updated at, in ISO format.
      - format: `date-time`
    - `viewer_seconds` (`get-v2-livestream-session-livestream-id.response.200.data.sessions.viewer_seconds`; number, required) — The total view time for which the viewers watched the stream.
- `paging` (`get-v2-livestream-session-livestream-id.response.200.paging`; object, required)
  - `end_offset` (`get-v2-livestream-session-livestream-id.response.200.paging.end_offset`; number, required)
    - example: `30`
  - `start_offset` (`get-v2-livestream-session-livestream-id.response.200.paging.start_offset`; number, required)
    - example: `1`
  - `total_count` (`get-v2-livestream-session-livestream-id.response.200.paging.total_count`; number, required)
    - minimum: `0` · example: `30`
- `success` (`get-v2-livestream-session-livestream-id.response.200.success`; boolean, required)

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

- `error` (`get-v2-livestream-session-livestream-id.response.4XX.error`; object, required)
  - `code` (`get-v2-livestream-session-livestream-id.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get-v2-livestream-session-livestream-id.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get-v2-livestream-session-livestream-id.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get-v2-livestream-session-livestream-id.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get-v2-livestream-session-livestream-id.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get-v2-livestream-session-livestream-id.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get-v2-livestream-session-livestream-id.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get-v2-livestream-session-livestream-id.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get-v2-livestream-session-livestream-id.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/livestreams/methods/get/index.md
