---
title: "Start recording a meeting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Start recording a meeting

Path: API Reference › Realtime › Kit › Recordings

`POST /accounts/{account_id}/realtime/kit/{app_id}/recordings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/recordings`

Starts recording a meeting. The meeting can be started by an App admin directly, or a participant with permissions to start a recording, based on the type of authorization used.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`start_recording.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`start_recording.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Request body

_Required._

- `meeting_id` (`start_recording.meeting_id`; string, required) — ID of the meeting to record.
  - format: `uuid`
- `allow_multiple_recordings` (`start_recording.allow_multiple_recordings`; boolean, optional) — By default, a meeting allows only one recording to run at a time. Enabling the `allow_multiple_recordings` parameter to true allows you to initiate multiple recordings concurrently in the same meeting. This allows you to record separate videos of the same meeting with different configurations, such as portrait mode or landscape mode.
  - default: `false`
- `audio_config` (`start_recording.audio_config`; object, optional) — Object containing configuration regarding the audio that is being recorded.
  - `channel` (`start_recording.audio_config.channel`; string, optional) — Audio signal pathway within an audio file that carries a specific sound source.
    - one of `"mono"`, `"stereo"` · default: `"stereo"`
  - `codec` (`start_recording.audio_config.codec`; string, optional) — Codec using which the recording will be encoded. If VP8/VP9 is selected for videoConfig, changing audioConfig is not allowed. In this case, the codec in the audioConfig is automatically set to vorbis.
    - one of `"MP3"`, `"AAC"` · default: `"AAC"`
  - `export_file` (`start_recording.audio_config.export_file`; boolean, optional) — Controls whether to export audio file seperately
    - default: `true`
- `file_name_prefix` (`start_recording.file_name_prefix`; string, optional) — Update the recording file name.
- `interactive_config` (`start_recording.interactive_config`; object, optional) — Allows you to add timed metadata to your recordings, which are digital markers inserted into a video file to provide contextual information at specific points in the content range. The ID3 tags containing this information are available to clients on the playback timeline in HLS format. The output files are generated in a compressed .tar format.
  - `type` (`start_recording.interactive_config.type`; string, optional) — The metadata is presented in the form of ID3 tags.
    - one of `"ID3"`
- `max_seconds` (`start_recording.max_seconds`; integer, optional) — Specifies the maximum duration for recording in seconds, ranging from a minimum of 60 seconds to a maximum of 24 hours.
  - maximum: `86400` · minimum: `60`
- `realtimekit_bucket_config` (`start_recording.realtimekit_bucket_config`; object, optional)
  - `enabled` (`start_recording.realtimekit_bucket_config.enabled`; boolean, required) — Controls whether recordings are uploaded to RealtimeKit's bucket. If set to false, `download_url`, `audio_download_url`, `download_url_expiry` won't be generated for a recording.
- `rtmp_out_config` (`start_recording.rtmp_out_config`; object, optional)
  - `rtmp_url` (`start_recording.rtmp_out_config.rtmp_url`; string, optional) — RTMP URL to stream to
    - format: `uri` · example: `"rtmp://a.rtmp.youtube.com/live2"`
- `storage_config` (`start_recording.storage_config`; realtimekit\_StorageConfig, optional, nullable)
  - `bucket` (`start_recording.storage_config.bucket`; string, required) — Name of the storage medium's bucket.
  - `type` (`start_recording.storage_config.type`; string, required) — Type of storage media.
    - one of `"aws"`, `"azure"`, `"digitalocean"`, `"gcs"`, `"sftp"`, `"cloudflare"`
  - `access_key` (`start_recording.storage_config.access_key`; string, optional) — Access key of the storage medium. Access key is not required for the `gcs` storage media type. Note that this field is not readable by clients, only writeable.
  - `account_id` (`start_recording.storage_config.account_id`; string, optional) — Cloudflare account ID, a 32-character hexadecimal string. Required for `cloudflare` storage.
  - `auth_method` (`start_recording.storage_config.auth_method`; string, optional) — Authentication method used for "sftp" type storage medium
    - one of `"KEY"`, `"PASSWORD"`
  - `host` (`start_recording.storage_config.host`; string, optional) — SSH destination server host for SFTP type storage medium
  - `password` (`start_recording.storage_config.password`; string, optional) — SSH destination server password for SFTP type storage medium when auth_method is "PASSWORD". If auth_method is "KEY", this specifies the password for the ssh private key.
  - `path` (`start_recording.storage_config.path`; string, optional) — Path relative to the bucket root at which the recording will be placed.
  - `port` (`start_recording.storage_config.port`; number, optional) — SSH destination server port for SFTP type storage medium
  - `private_key` (`start_recording.storage_config.private_key`; string, optional) — Private key used to login to destination SSH server for SFTP type storage medium, when auth_method used is "KEY"
  - `region` (`start_recording.storage_config.region`; string, optional) — Region of the storage medium.
    - example: `"us-east-1"`
  - `secret` (`start_recording.storage_config.secret`; string, optional) — Secret key of the storage medium. Required for `aws` storage. Similar to `access_key`, it is only writeable by clients, not readable.
  - `username` (`start_recording.storage_config.username`; string, optional) — SSH destination server username for SFTP type storage medium
  - and one of the following:
    - `object`
      - `type` (`start_recording.storage_config.1.type`; unknown, optional)
        - one of `"gcs"`
    - `object`
      - `access_key` (`start_recording.storage_config.2.access_key`; unknown, required)
        - minLength: `1`
      - `region` (`start_recording.storage_config.2.region`; unknown, required)
        - minLength: `1`
      - `secret` (`start_recording.storage_config.2.secret`; unknown, required)
        - minLength: `1`
      - `type` (`start_recording.storage_config.2.type`; unknown, optional)
        - one of `"aws"`
    - `object`
      - `access_key` (`start_recording.storage_config.3.access_key`; unknown, required)
        - minLength: `1`
      - `region` (`start_recording.storage_config.3.region`; unknown, required)
        - minLength: `1`
      - `type` (`start_recording.storage_config.3.type`; unknown, optional)
        - one of `"azure"`, `"digitalocean"`
    - `Option 4`
      - `access_key` (`start_recording.storage_config.4.access_key`; unknown, required)
        - minLength: `1`
      - `region` (`start_recording.storage_config.4.region`; unknown, required)
        - minLength: `1`
      - `type` (`start_recording.storage_config.4.type`; unknown, optional)
        - one of `"sftp"`
      - and one of the following:
        - `object`
          - `auth_method` (`start_recording.storage_config.4.1.auth_method`; unknown, optional)
            - one of `"KEY"`
        - `object`
          - `auth_method` (`start_recording.storage_config.4.2.auth_method`; unknown, optional)
            - one of `"PASSWORD"`
    - `object`
      - `type` (`start_recording.storage_config.5.type`; string, optional)
        - one of `"cloudflare"`
- `url` (`start_recording.url`; string, optional) — Pass a custom url to record arbitary screen
  - format: `uri`
- `video_config` (`start_recording.video_config`; object, optional)
  - `codec` (`start_recording.video_config.codec`; string, optional) — Codec using which the recording will be encoded.
    - one of `"H264"`, `"VP8"`, `"VP9"` · default: `"H264"`
  - `export_file` (`start_recording.video_config.export_file`; boolean, optional) — Controls whether to export video file seperately
    - default: `true`
  - `height` (`start_recording.video_config.height`; integer, optional) — Height of the recording video in pixels
    - maximum: `1920` · minimum: `1` · default: `720` · example: `720`
  - `watermark` (`start_recording.video_config.watermark`; object, optional) — Watermark to be added to the recording
    - `position` (`start_recording.video_config.watermark.position`; string, optional) — Position of the watermark
      - one of `"left top"`, `"right top"`, `"left bottom"`, `"right bottom"` · default: `"left top"`
    - `size` (`start_recording.video_config.watermark.size`; object, optional) — Size of the watermark
      - `height` (`start_recording.video_config.watermark.size.height`; integer, optional) — Height of the watermark in px
        - minimum: `1`
      - `width` (`start_recording.video_config.watermark.size.width`; integer, optional) — Width of the watermark in px
        - minimum: `1`
    - `url` (`start_recording.video_config.watermark.url`; string, optional) — URL of the watermark image
      - format: `uri`
  - `width` (`start_recording.video_config.width`; integer, optional) — Width of the recording video in pixels
    - maximum: `1920` · minimum: `1` · default: `1280` · example: `1280`

## Example requests

### Example 1

```json
{
  "allow_multiple_recordings": false,
  "audio_config": {
    "channel": "stereo",
    "codec": "AAC",
    "export_file": true
  },
  "file_name_prefix": "string",
  "interactive_config": {
    "type": "ID3"
  },
  "max_seconds": 60,
  "meeting_id": "97440c6a-140b-40a9-9499-b23fd7a3868a",
  "realtimekit_bucket_config": {
    "enabled": true
  },
  "video_config": {
    "codec": "H264",
    "export_file": true,
    "height": 720,
    "watermark": {
      "position": "left top",
      "size": {
        "height": 1,
        "width": 1
      },
      "url": "http://example.com"
    },
    "width": 1280
  }
}
```

## Code samples

### cf CLI

```cf
cf realtime kit recordings start <app-id> \
    --meeting-id <meeting-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/recordings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"allow_multiple_recordings":false,"audio_config":{"channel":"stereo","codec":"AAC","export_file":true},"file_name_prefix":"string","interactive_config":{"type":"ID3"},"max_seconds":60,"meeting_id":"97440c6a-140b-40a9-9499-b23fd7a3868a","realtimekit_bucket_config":{"enabled":true},"video_config":{"codec":"H264","export_file":true,"height":720,"watermark":{"position":"left top","size":{"height":1,"width":1},"url":"http://example.com"},"width":1280}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.recordings.startRecordings(
  '14a396e7-ca44-4937-bf1f-050a69118543',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    meeting_id: '97440c6a-140b-40a9-9499-b23fd7a3868a',
    audio_config: {
      channel: 'stereo',
      codec: 'AAC',
      export_file: true,
    },
    file_name_prefix: 'string',
    interactive_config: { type: 'ID3' },
    max_seconds: 60,
    realtimekit_bucket_config: { enabled: true },
    video_config: {
      codec: 'H264',
      export_file: true,
      height: 720,
      watermark: {
        position: 'left top',
        size: { height: 1, width: 1 },
        url: 'http://example.com',
      },
      width: 1280,
    },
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
response = client.realtime_kit.recordings.start_recordings(
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    meeting_id="97440c6a-140b-40a9-9499-b23fd7a3868a",
    allow_multiple_recordings=False,
    audio_config={
        "channel": "stereo",
        "codec": "AAC",
        "export_file": True,
    },
    file_name_prefix="string",
    interactive_config={
        "type": "ID3"
    },
    max_seconds=60,
    realtimekit_bucket_config={
        "enabled": True
    },
    video_config={
        "codec": "H264",
        "export_file": True,
        "height": 720,
        "watermark": {
            "position": "left top",
            "size": {
                "height": 1,
                "width": 1,
            },
            "url": "http://example.com",
        },
        "width": 1280,
    },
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
  response, err := client.RealtimeKit.Recordings.StartRecordings(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.RecordingStartRecordingsParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      MeetingID: cloudflare.F("97440c6a-140b-40a9-9499-b23fd7a3868a"),
      AudioConfig: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsAudioConfig{
        Channel: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsAudioConfigChannelStereo),
        Codec: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsAudioConfigCodecAac),
        ExportFile: cloudflare.F(true),
      }),
      FileNamePrefix: cloudflare.F("string"),
      InteractiveConfig: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsInteractiveConfig{
        Type: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsInteractiveConfigTypeId3),
      }),
      MaxSeconds: cloudflare.F(int64(60)),
      RealtimekitBucketConfig: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsRealtimekitBucketConfig{
        Enabled: cloudflare.F(true),
      }),
      VideoConfig: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsVideoConfig{
        Codec: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsVideoConfigCodecH264),
        ExportFile: cloudflare.F(true),
        Height: cloudflare.F(int64(720)),
        Watermark: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsVideoConfigWatermark{
          Position: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsVideoConfigWatermarkPositionLeftTop),
          Size: cloudflare.F(realtime_kit.RecordingStartRecordingsParamsVideoConfigWatermarkSize{
            Height: cloudflare.F(int64(1)),
            Width: cloudflare.F(int64(1)),
          }),
          URL: cloudflare.F("http://example.com"),
        }),
        Width: cloudflare.F(int64(1280)),
      }),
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

- `success` (`start_recording.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`
- `data` (`start_recording.response.200.data`; object, optional)
  - `audio_download_url` (`start_recording.response.200.data.audio_download_url`; string, required, nullable) — If the audio_config is passed, the URL for downloading the audio recording is returned.
    - format: `uri`
  - `download_url` (`start_recording.response.200.data.download_url`; string, required, nullable) — URL where the recording can be downloaded.
    - format: `uri`
  - `download_url_expiry` (`start_recording.response.200.data.download_url_expiry`; string, required, nullable) — Timestamp when the download URL expires.
    - format: `date-time`
  - `file_size` (`start_recording.response.200.data.file_size`; number, required, nullable) — File size of the recording, in bytes.
  - `id` (`start_recording.response.200.data.id`; string, required) — ID of the recording
    - format: `uuid`
  - `invoked_time` (`start_recording.response.200.data.invoked_time`; string, required) — Timestamp when this recording was invoked.
    - format: `date-time`
  - `output_file_name` (`start_recording.response.200.data.output_file_name`; string, required) — File name of the recording.
  - `session_id` (`start_recording.response.200.data.session_id`; string, required, nullable) — ID of the meeting session this recording is for.
    - format: `uuid`
  - `started_time` (`start_recording.response.200.data.started_time`; string, required, nullable) — Timestamp when this recording actually started after being invoked. Usually a few seconds after `invoked_time`.
    - format: `date-time`
  - `status` (`start_recording.response.200.data.status`; string, required) — Current status of the recording.
    - one of `"INVOKED"`, `"RECORDING"`, `"UPLOADING"`, `"UPLOADED"`, `"ERRORED"`, `"PAUSED"`
  - `stopped_time` (`start_recording.response.200.data.stopped_time`; string, required, nullable) — Timestamp when this recording was stopped. Optional; is present only when the recording has actually been stopped.
    - format: `date-time`
  - `recording_duration` (`start_recording.response.200.data.recording_duration`; integer, optional) — Total recording time in seconds.
  - `start_reason` (`start_recording.response.200.data.start_reason`; object, optional)
    - `caller` (`start_recording.response.200.data.start_reason.caller`; object, optional)
      - `name` (`start_recording.response.200.data.start_reason.caller.name`; string, optional) — Name of the user who started the recording.
        - example: `"RealtimeKit_test"`
      - `type` (`start_recording.response.200.data.start_reason.caller.type`; string, optional) — The type can be an App or a user. If the type is `user`, then only the `user_Id` and `name` are returned.
        - one of `"ORGANIZATION"`, `"USER"`
      - `user_Id` (`start_recording.response.200.data.start_reason.caller.user_Id`; string, optional) — The user ID of the person who started the recording.
        - format: `uuid` · example: `"d61f6956-e68f-4375-bf10-c38a704d1bec"`
    - `reason` (`start_recording.response.200.data.start_reason.reason`; string, optional) — Specifies if the recording was started using the "Start a Recording"API or using the parameter RECORD_ON_START in the "Create a meeting" API. If the recording is initiated using the "RECORD_ON_START" parameter, the user details will not be populated.
      - one of `"API_CALL"`, `"RECORD_ON_START"`
  - `stop_reason` (`start_recording.response.200.data.stop_reason`; object, optional)
    - `caller` (`start_recording.response.200.data.stop_reason.caller`; object, optional)
      - `name` (`start_recording.response.200.data.stop_reason.caller.name`; string, optional) — Name of the user who stopped the recording.
        - example: `"RealtimeKit_test"`
      - `type` (`start_recording.response.200.data.stop_reason.caller.type`; string, optional) — The type can be an App or a user. If the type is `user`, then only the `user_Id` and `name` are returned.
        - one of `"ORGANIZATION"`, `"USER"`
      - `user_Id` (`start_recording.response.200.data.stop_reason.caller.user_Id`; string, optional) — The user ID of the person who stopped the recording.
        - format: `uuid` · example: `"d61f6956-e68f-4375-bf10-c38a704d1bec"`
    - `reason` (`start_recording.response.200.data.stop_reason.reason`; string, optional) — Specifies the reason why the recording stopped.
      - one of `"API_CALL"`, `"INTERNAL_ERROR"`, `"ALL_PEERS_LEFT"`
  - `storage_config` (`start_recording.response.200.data.storage_config`; realtimekit\_StorageConfig, optional, nullable)
    - `bucket` (`start_recording.response.200.data.storage_config.bucket`; string, required) — Name of the storage medium's bucket.
    - `type` (`start_recording.response.200.data.storage_config.type`; string, required) — Type of storage media.
      - one of `"aws"`, `"azure"`, `"digitalocean"`, `"gcs"`, `"sftp"`, `"cloudflare"`
    - `account_id` (`start_recording.response.200.data.storage_config.account_id`; string, optional) — Cloudflare account ID, a 32-character hexadecimal string. Required for `cloudflare` storage.
    - `auth_method` (`start_recording.response.200.data.storage_config.auth_method`; string, optional) — Authentication method used for "sftp" type storage medium
      - one of `"KEY"`, `"PASSWORD"`
    - `host` (`start_recording.response.200.data.storage_config.host`; string, optional) — SSH destination server host for SFTP type storage medium
    - `path` (`start_recording.response.200.data.storage_config.path`; string, optional) — Path relative to the bucket root at which the recording will be placed.
    - `port` (`start_recording.response.200.data.storage_config.port`; number, optional) — SSH destination server port for SFTP type storage medium
    - `region` (`start_recording.response.200.data.storage_config.region`; string, optional) — Region of the storage medium.
      - example: `"us-east-1"`
    - `username` (`start_recording.response.200.data.storage_config.username`; string, optional) — SSH destination server username for SFTP type storage medium
    - and one of the following:
      - `object`
        - `type` (`start_recording.response.200.data.storage_config.1.type`; unknown, optional)
          - one of `"gcs"`
      - `object`
        - `access_key` (`start_recording.response.200.data.storage_config.2.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`start_recording.response.200.data.storage_config.2.region`; unknown, required)
          - minLength: `1`
        - `secret` (`start_recording.response.200.data.storage_config.2.secret`; unknown, required)
          - minLength: `1`
        - `type` (`start_recording.response.200.data.storage_config.2.type`; unknown, optional)
          - one of `"aws"`
      - `object`
        - `access_key` (`start_recording.response.200.data.storage_config.3.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`start_recording.response.200.data.storage_config.3.region`; unknown, required)
          - minLength: `1`
        - `type` (`start_recording.response.200.data.storage_config.3.type`; unknown, optional)
          - one of `"azure"`, `"digitalocean"`
      - `Option 4`
        - `access_key` (`start_recording.response.200.data.storage_config.4.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`start_recording.response.200.data.storage_config.4.region`; unknown, required)
          - minLength: `1`
        - `type` (`start_recording.response.200.data.storage_config.4.type`; unknown, optional)
          - one of `"sftp"`
        - and one of the following:
          - `object`
            - `auth_method` (`start_recording.response.200.data.storage_config.4.1.auth_method`; unknown, optional)
              - one of `"KEY"`
          - `object`
            - `auth_method` (`start_recording.response.200.data.storage_config.4.2.auth_method`; unknown, optional)
              - one of `"PASSWORD"`
      - `object`
        - `type` (`start_recording.response.200.data.storage_config.5.type`; string, optional)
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

- `error` (`start_recording.response.4XX.error`; object, required)
  - `code` (`start_recording.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`start_recording.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`start_recording.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`start_recording.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`start_recording.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`start_recording.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`start_recording.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`start_recording.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`start_recording.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/recordings/methods/start/index.md
