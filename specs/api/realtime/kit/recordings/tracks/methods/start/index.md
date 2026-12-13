---
title: "Start recording participant audio tracks"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Start recording participant audio tracks

Path: API Reference › Realtime › Kit › Recordings › Tracks

`POST /accounts/{account_id}/realtime/kit/{app_id}/recordings/track`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/recordings/track`

Starts track recording for a meeting. Track recording currently records separate participant audio tracks as WebM files in the RealtimeKit bucket. Video track recording is in development. For more information, refer to [Track recording](https://docs.cf-api-docs.workers.dev/realtime/realtimekit/recording-guide/track-recording/).

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`startTrackRecordingForAMeeting.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`startTrackRecordingForAMeeting.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Request body

_Required._

Starts audio track recording for an active meeting. Use `layers` only when you need to set a file name prefix. Selective track recording (`user_ids`) is in early beta contact support to use this feature.

- `meeting_id` (`startTrackRecordingForAMeeting.meeting_id`; string, required) — ID of the meeting to record.
  - format: `uuid`
- `layers` (`startTrackRecordingForAMeeting.layers`; map of realtimekit\_TrackConfigLayer, optional) — Optional audio layer configuration. If omitted, RealtimeKit records all participant audio using the default file name prefix.
- `user_ids` (`startTrackRecordingForAMeeting.user_ids`; array of string, optional) — Optional list of participant user IDs to record. Selective track recording (`user_ids`) is in early beta contact support to use this feature.
  - maxLength: `256` · minLength: `1`

## Example requests

### Basic

```json
{
  "meeting_id": "97440c6a-140b-40a9-9499-b23fd7a3868a"
}
```

### With file name prefix

```json
{
  "layers": {
    "default": {
      "file_name_prefix": "speaker",
      "media_kind": "audio"
    }
  },
  "meeting_id": "97440c6a-140b-40a9-9499-b23fd7a3868a"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit recordings tracks start <app-id> \
    --meeting-id <meeting-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/recordings/track \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"meeting_id":"97440c6a-140b-40a9-9499-b23fd7a3868a"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.recordings.startTrackRecording(
  '14a396e7-ca44-4937-bf1f-050a69118543',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    meeting_id: '97440c6a-140b-40a9-9499-b23fd7a3868a',
  },
);

console.log(response.success);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.recordings.start_track_recording(
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    meeting_id="97440c6a-140b-40a9-9499-b23fd7a3868a",
)
print(response.success)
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
  response, err := client.RealtimeKit.Recordings.StartTrackRecording(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.RecordingStartTrackRecordingParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      MeetingID: cloudflare.F("97440c6a-140b-40a9-9499-b23fd7a3868a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Success)
}

```

## Responses

### 200

OK

#### Example

```json
{
  "data": {
    "recording": {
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
    }
  },
  "success": true
}
```

- `success` (`startTrackRecordingForAMeeting.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`
- `data` (`startTrackRecordingForAMeeting.response.200.data`; object, optional)
  - `recording` (`startTrackRecordingForAMeeting.response.200.data.recording`; object, required)
    - `audio_download_url` (`startTrackRecordingForAMeeting.response.200.data.recording.audio_download_url`; string, required, nullable) — If the audio_config is passed, the URL for downloading the audio recording is returned.
      - format: `uri`
    - `download_url` (`startTrackRecordingForAMeeting.response.200.data.recording.download_url`; string, required, nullable) — URL where the recording can be downloaded.
      - format: `uri`
    - `download_url_expiry` (`startTrackRecordingForAMeeting.response.200.data.recording.download_url_expiry`; string, required, nullable) — Timestamp when the download URL expires.
      - format: `date-time`
    - `file_size` (`startTrackRecordingForAMeeting.response.200.data.recording.file_size`; number, required, nullable) — File size of the recording, in bytes.
    - `id` (`startTrackRecordingForAMeeting.response.200.data.recording.id`; string, required) — ID of the recording
      - format: `uuid`
    - `invoked_time` (`startTrackRecordingForAMeeting.response.200.data.recording.invoked_time`; string, required) — Timestamp when this recording was invoked.
      - format: `date-time`
    - `output_file_name` (`startTrackRecordingForAMeeting.response.200.data.recording.output_file_name`; string, required) — File name of the recording.
    - `session_id` (`startTrackRecordingForAMeeting.response.200.data.recording.session_id`; string, required, nullable) — ID of the meeting session this recording is for.
      - format: `uuid`
    - `started_time` (`startTrackRecordingForAMeeting.response.200.data.recording.started_time`; string, required, nullable) — Timestamp when this recording actually started after being invoked. Usually a few seconds after `invoked_time`.
      - format: `date-time`
    - `status` (`startTrackRecordingForAMeeting.response.200.data.recording.status`; string, required) — Current status of the recording.
      - one of `"INVOKED"`, `"RECORDING"`, `"UPLOADING"`, `"UPLOADED"`, `"ERRORED"`, `"PAUSED"`
    - `stopped_time` (`startTrackRecordingForAMeeting.response.200.data.recording.stopped_time`; string, required, nullable) — Timestamp when this recording was stopped. Optional; is present only when the recording has actually been stopped.
      - format: `date-time`
    - `recording_duration` (`startTrackRecordingForAMeeting.response.200.data.recording.recording_duration`; integer, optional) — Total recording time in seconds.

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

- `error` (`startTrackRecordingForAMeeting.response.4XX.error`; object, required)
  - `code` (`startTrackRecordingForAMeeting.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`startTrackRecordingForAMeeting.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`startTrackRecordingForAMeeting.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`startTrackRecordingForAMeeting.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`startTrackRecordingForAMeeting.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`startTrackRecordingForAMeeting.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`startTrackRecordingForAMeeting.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`startTrackRecordingForAMeeting.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`startTrackRecordingForAMeeting.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/recordings/tracks/methods/start/index.md
