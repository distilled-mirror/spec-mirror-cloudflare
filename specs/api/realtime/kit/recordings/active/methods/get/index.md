---
title: "Fetch active recording"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch active recording

Path: API Reference › Realtime › Kit › Recordings › Active

`GET /accounts/{account_id}/realtime/kit/{app_id}/recordings/active-recording/{meeting_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/recordings/active-recording/{meeting_id}`

Returns the active recording details for the given meeting ID.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_active_recording.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get_active_recording.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`get_active_recording.path.meeting_id`; string, required) — ID of the meeting

## Code samples

### cf CLI

```cf
cf realtime kit recordings active get <meeting-id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/recordings/active-recording/$MEETING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.recordings.getActiveRecordings('meeting_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
});

console.log(response.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.recordings.get_active_recordings(
    meeting_id="meeting_id",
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
  response, err := client.RealtimeKit.Recordings.GetActiveRecordings(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "meeting_id",
    realtime_kit.RecordingGetActiveRecordingsParams{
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

Success response

#### Example

```json
{
  "data": {
    "audio_download_url": "http://example.com",
    "download_url": "http://example.com",
    "download_url_expiry": "2019-08-24T14:15:22Z",
    "file_size": 0,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "invoked_time": "2019-08-24T14:15:22Z",
    "output_file_name": "string",
    "recording_duration": 0,
    "session_id": "1ffd059c-17ea-40a8-8aef-70fd0307db82",
    "started_time": "2019-08-24T14:15:22Z",
    "status": "INVOKED",
    "stopped_time": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `data` (`get_active_recording.response.200.data`; object, required)
  - `audio_download_url` (`get_active_recording.response.200.data.audio_download_url`; string, required, nullable) — If the audio_config is passed, the URL for downloading the audio recording is returned.
    - format: `uri`
  - `download_url` (`get_active_recording.response.200.data.download_url`; string, required, nullable) — URL where the recording can be downloaded.
    - format: `uri`
  - `download_url_expiry` (`get_active_recording.response.200.data.download_url_expiry`; string, required, nullable) — Timestamp when the download URL expires.
    - format: `date-time`
  - `file_size` (`get_active_recording.response.200.data.file_size`; number, required, nullable) — File size of the recording, in bytes.
  - `id` (`get_active_recording.response.200.data.id`; string, required) — ID of the recording
    - format: `uuid`
  - `invoked_time` (`get_active_recording.response.200.data.invoked_time`; string, required) — Timestamp when this recording was invoked.
    - format: `date-time`
  - `output_file_name` (`get_active_recording.response.200.data.output_file_name`; string, required) — File name of the recording.
  - `session_id` (`get_active_recording.response.200.data.session_id`; string, required, nullable) — ID of the meeting session this recording is for.
    - format: `uuid`
  - `started_time` (`get_active_recording.response.200.data.started_time`; string, required, nullable) — Timestamp when this recording actually started after being invoked. Usually a few seconds after `invoked_time`.
    - format: `date-time`
  - `status` (`get_active_recording.response.200.data.status`; string, required) — Current status of the recording.
    - one of `"INVOKED"`, `"RECORDING"`, `"UPLOADING"`, `"UPLOADED"`, `"ERRORED"`, `"PAUSED"`
  - `stopped_time` (`get_active_recording.response.200.data.stopped_time`; string, required, nullable) — Timestamp when this recording was stopped. Optional; is present only when the recording has actually been stopped.
    - format: `date-time`
  - `recording_duration` (`get_active_recording.response.200.data.recording_duration`; integer, optional) — Total recording time in seconds.
- `success` (`get_active_recording.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`

### 404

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

- `error` (`get_active_recording.response.404.error`; object, required)
  - `code` (`get_active_recording.response.404.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get_active_recording.response.404.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get_active_recording.response.404.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get_active_recording.response.404.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get_active_recording.response.404.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get_active_recording.response.404.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get_active_recording.response.404.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get_active_recording.response.404.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get_active_recording.response.404.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/recordings/active/methods/get/index.md
