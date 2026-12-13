---
title: "Pause/Resume/Stop recording"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Pause/Resume/Stop recording

Path: API Reference › Realtime › Kit › Recordings

`PUT /accounts/{account_id}/realtime/kit/{app_id}/recordings/{recording_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/recordings/{recording_id}`

Pause/Resume/Stop a given recording ID. A recording can stay paused for a maximum of 12 hours. After that, it automatically resumes and finishes.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pause_resume_stop_recording.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`pause_resume_stop_recording.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `recording_id` (`pause_resume_stop_recording.path.recording_id`; string, required) — ID of the recording
  - format: `uuid`

## Request body

_Required._

- `action` (`pause_resume_stop_recording.action`; string, required)
  - one of `"stop"`, `"pause"`, `"resume"`

## Example request

```json
{
  "action": "stop"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit recordings control <recording-id> \
    --app-id <app-id> \
    --action <action>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/recordings/$RECORDING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"stop"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.recordings.pauseResumeStopRecording(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
    action: 'stop',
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
response = client.realtime_kit.recordings.pause_resume_stop_recording(
    recording_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    action="stop",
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
  response, err := client.RealtimeKit.Recordings.PauseResumeStopRecording(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.RecordingPauseResumeStopRecordingParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Action: cloudflare.F(realtime_kit.RecordingPauseResumeStopRecordingParamsActionStop),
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
    "stopped_time": "2019-08-24T14:15:22Z",
    "start_reason": {
      "caller": {
        "name": "RealtimeKit_test",
        "type": "ORGANIZATION",
        "user_Id": "d61f6956-e68f-4375-bf10-c38a704d1bec"
      },
      "reason": "API_CALL"
    },
    "stop_reason": {
      "caller": {
        "name": "RealtimeKit_test",
        "type": "ORGANIZATION",
        "user_Id": "d61f6956-e68f-4375-bf10-c38a704d1bec"
      },
      "reason": "API_CALL"
    },
    "storage_config": {
      "account_id": "string",
      "auth_method": "KEY",
      "bucket": "string",
      "host": "string",
      "path": "string",
      "port": 0,
      "region": "us-east-1",
      "type": "gcs",
      "username": "string"
    }
  },
  "success": true
}
```

- `success` (`pause_resume_stop_recording.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`
- `data` (`pause_resume_stop_recording.response.200.data`; object, optional)
  - `audio_download_url` (`pause_resume_stop_recording.response.200.data.audio_download_url`; string, required, nullable) — If the audio_config is passed, the URL for downloading the audio recording is returned.
    - format: `uri`
  - `download_url` (`pause_resume_stop_recording.response.200.data.download_url`; string, required, nullable) — URL where the recording can be downloaded.
    - format: `uri`
  - `download_url_expiry` (`pause_resume_stop_recording.response.200.data.download_url_expiry`; string, required, nullable) — Timestamp when the download URL expires.
    - format: `date-time`
  - `file_size` (`pause_resume_stop_recording.response.200.data.file_size`; number, required, nullable) — File size of the recording, in bytes.
  - `id` (`pause_resume_stop_recording.response.200.data.id`; string, required) — ID of the recording
    - format: `uuid`
  - `invoked_time` (`pause_resume_stop_recording.response.200.data.invoked_time`; string, required) — Timestamp when this recording was invoked.
    - format: `date-time`
  - `output_file_name` (`pause_resume_stop_recording.response.200.data.output_file_name`; string, required) — File name of the recording.
  - `session_id` (`pause_resume_stop_recording.response.200.data.session_id`; string, required, nullable) — ID of the meeting session this recording is for.
    - format: `uuid`
  - `started_time` (`pause_resume_stop_recording.response.200.data.started_time`; string, required, nullable) — Timestamp when this recording actually started after being invoked. Usually a few seconds after `invoked_time`.
    - format: `date-time`
  - `status` (`pause_resume_stop_recording.response.200.data.status`; string, required) — Current status of the recording.
    - one of `"INVOKED"`, `"RECORDING"`, `"UPLOADING"`, `"UPLOADED"`, `"ERRORED"`, `"PAUSED"`
  - `stopped_time` (`pause_resume_stop_recording.response.200.data.stopped_time`; string, required, nullable) — Timestamp when this recording was stopped. Optional; is present only when the recording has actually been stopped.
    - format: `date-time`
  - `recording_duration` (`pause_resume_stop_recording.response.200.data.recording_duration`; integer, optional) — Total recording time in seconds.
  - `start_reason` (`pause_resume_stop_recording.response.200.data.start_reason`; object, optional)
    - `caller` (`pause_resume_stop_recording.response.200.data.start_reason.caller`; object, optional)
      - `name` (`pause_resume_stop_recording.response.200.data.start_reason.caller.name`; string, optional) — Name of the user who started the recording.
        - example: `"RealtimeKit_test"`
      - `type` (`pause_resume_stop_recording.response.200.data.start_reason.caller.type`; string, optional) — The type can be an App or a user. If the type is `user`, then only the `user_Id` and `name` are returned.
        - one of `"ORGANIZATION"`, `"USER"`
      - `user_Id` (`pause_resume_stop_recording.response.200.data.start_reason.caller.user_Id`; string, optional) — The user ID of the person who started the recording.
        - format: `uuid` · example: `"d61f6956-e68f-4375-bf10-c38a704d1bec"`
    - `reason` (`pause_resume_stop_recording.response.200.data.start_reason.reason`; string, optional) — Specifies if the recording was started using the "Start a Recording"API or using the parameter RECORD_ON_START in the "Create a meeting" API. If the recording is initiated using the "RECORD_ON_START" parameter, the user details will not be populated.
      - one of `"API_CALL"`, `"RECORD_ON_START"`
  - `stop_reason` (`pause_resume_stop_recording.response.200.data.stop_reason`; object, optional)
    - `caller` (`pause_resume_stop_recording.response.200.data.stop_reason.caller`; object, optional)
      - `name` (`pause_resume_stop_recording.response.200.data.stop_reason.caller.name`; string, optional) — Name of the user who stopped the recording.
        - example: `"RealtimeKit_test"`
      - `type` (`pause_resume_stop_recording.response.200.data.stop_reason.caller.type`; string, optional) — The type can be an App or a user. If the type is `user`, then only the `user_Id` and `name` are returned.
        - one of `"ORGANIZATION"`, `"USER"`
      - `user_Id` (`pause_resume_stop_recording.response.200.data.stop_reason.caller.user_Id`; string, optional) — The user ID of the person who stopped the recording.
        - format: `uuid` · example: `"d61f6956-e68f-4375-bf10-c38a704d1bec"`
    - `reason` (`pause_resume_stop_recording.response.200.data.stop_reason.reason`; string, optional) — Specifies the reason why the recording stopped.
      - one of `"API_CALL"`, `"INTERNAL_ERROR"`, `"ALL_PEERS_LEFT"`
  - `storage_config` (`pause_resume_stop_recording.response.200.data.storage_config`; realtimekit\_StorageConfig, optional, nullable)
    - `bucket` (`pause_resume_stop_recording.response.200.data.storage_config.bucket`; string, required) — Name of the storage medium's bucket.
    - `type` (`pause_resume_stop_recording.response.200.data.storage_config.type`; string, required) — Type of storage media.
      - one of `"aws"`, `"azure"`, `"digitalocean"`, `"gcs"`, `"sftp"`, `"cloudflare"`
    - `account_id` (`pause_resume_stop_recording.response.200.data.storage_config.account_id`; string, optional) — Cloudflare account ID, a 32-character hexadecimal string. Required for `cloudflare` storage.
    - `auth_method` (`pause_resume_stop_recording.response.200.data.storage_config.auth_method`; string, optional) — Authentication method used for "sftp" type storage medium
      - one of `"KEY"`, `"PASSWORD"`
    - `host` (`pause_resume_stop_recording.response.200.data.storage_config.host`; string, optional) — SSH destination server host for SFTP type storage medium
    - `path` (`pause_resume_stop_recording.response.200.data.storage_config.path`; string, optional) — Path relative to the bucket root at which the recording will be placed.
    - `port` (`pause_resume_stop_recording.response.200.data.storage_config.port`; number, optional) — SSH destination server port for SFTP type storage medium
    - `region` (`pause_resume_stop_recording.response.200.data.storage_config.region`; string, optional) — Region of the storage medium.
      - example: `"us-east-1"`
    - `username` (`pause_resume_stop_recording.response.200.data.storage_config.username`; string, optional) — SSH destination server username for SFTP type storage medium
    - and one of the following:
      - `object`
        - `type` (`pause_resume_stop_recording.response.200.data.storage_config.1.type`; unknown, optional)
          - one of `"gcs"`
      - `object`
        - `access_key` (`pause_resume_stop_recording.response.200.data.storage_config.2.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`pause_resume_stop_recording.response.200.data.storage_config.2.region`; unknown, required)
          - minLength: `1`
        - `secret` (`pause_resume_stop_recording.response.200.data.storage_config.2.secret`; unknown, required)
          - minLength: `1`
        - `type` (`pause_resume_stop_recording.response.200.data.storage_config.2.type`; unknown, optional)
          - one of `"aws"`
      - `object`
        - `access_key` (`pause_resume_stop_recording.response.200.data.storage_config.3.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`pause_resume_stop_recording.response.200.data.storage_config.3.region`; unknown, required)
          - minLength: `1`
        - `type` (`pause_resume_stop_recording.response.200.data.storage_config.3.type`; unknown, optional)
          - one of `"azure"`, `"digitalocean"`
      - `Option 4`
        - `access_key` (`pause_resume_stop_recording.response.200.data.storage_config.4.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`pause_resume_stop_recording.response.200.data.storage_config.4.region`; unknown, required)
          - minLength: `1`
        - `type` (`pause_resume_stop_recording.response.200.data.storage_config.4.type`; unknown, optional)
          - one of `"sftp"`
        - and one of the following:
          - `object`
            - `auth_method` (`pause_resume_stop_recording.response.200.data.storage_config.4.1.auth_method`; unknown, optional)
              - one of `"KEY"`
          - `object`
            - `auth_method` (`pause_resume_stop_recording.response.200.data.storage_config.4.2.auth_method`; unknown, optional)
              - one of `"PASSWORD"`
      - `object`
        - `type` (`pause_resume_stop_recording.response.200.data.storage_config.5.type`; string, optional)
          - one of `"cloudflare"`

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

- `error` (`pause_resume_stop_recording.response.4XX.error`; object, required)
  - `code` (`pause_resume_stop_recording.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`pause_resume_stop_recording.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`pause_resume_stop_recording.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`pause_resume_stop_recording.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`pause_resume_stop_recording.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`pause_resume_stop_recording.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`pause_resume_stop_recording.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`pause_resume_stop_recording.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`pause_resume_stop_recording.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/recordings/methods/control/index.md
