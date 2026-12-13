---
title: "Fetch all recordings for an App"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch all recordings for an App

Path: API Reference › Realtime › Kit › Recordings

`GET /accounts/{account_id}/realtime/kit/{app_id}/recordings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/recordings`

Returns all recordings for an App. If the `meeting_id` parameter is passed, returns all recordings for the given meeting ID.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_all_recordings.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get_all_recordings.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Query parameters

- `meeting_id` (`get_all_recordings.query.meeting_id`; string, optional) — ID of a meeting. Optional. Will limit results to only this meeting if passed.
  - format: `uuid`
- `page_no` (`get_all_recordings.query.page_no`; number, optional) — The page number from which you want your page search results to be displayed.
  - minimum: `0`
- `per_page` (`get_all_recordings.query.per_page`; number, optional) — Number of results per page
  - minimum: `0`
- `expired` (`get_all_recordings.query.expired`; boolean, optional) — If passed, only shows expired/non-expired recordings on RealtimeKit's bucket
- `search` (`get_all_recordings.query.search`; string, optional) — The search query string. You can search using the meeting ID or title.
- `sort_by` (`get_all_recordings.query.sort_by`; string, optional)
  - one of `"invokedTime"`
- `sort_order` (`get_all_recordings.query.sort_order`; string, optional)
  - one of `"ASC"`, `"DESC"`
- `start_time` (`get_all_recordings.query.start_time`; string, optional) — The start time range for which you want to retrieve the meetings. The time must be specified in ISO format.
  - format: `date-time`
- `end_time` (`get_all_recordings.query.end_time`; string, optional) — The end time range for which you want to retrieve the meetings. The time must be specified in ISO format.
  - format: `date-time`
- `status` (`get_all_recordings.query.status`; array of string, optional) — Filter by one or more recording status

## Code samples

### cf CLI

```cf
cf realtime kit recordings list \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/recordings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.recordings.getRecordings(
  '14a396e7-ca44-4937-bf1f-050a69118543',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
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
response = client.realtime_kit.recordings.get_recordings(
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  response, err := client.RealtimeKit.Recordings.GetRecordings(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.RecordingGetRecordingsParams{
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
  "data": [
    {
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
      },
      "meeting": {
        "created_at": "2019-08-24T14:15:22Z",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "live_stream_on_start": true,
        "persist_chat": true,
        "record_on_start": true,
        "recording_config": {
          "audio_config": {
            "channel": "mono",
            "codec": "MP3",
            "export_file": true
          },
          "file_name_prefix": "string",
          "live_streaming_config": {
            "rtmp_url": "rtmp://a.rtmp.youtube.com/live2"
          },
          "max_seconds": 60,
          "realtimekit_bucket_config": {
            "enabled": true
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
          },
          "video_config": {
            "codec": "H264",
            "export_file": true,
            "height": 720,
            "watermark": {
              "position": "left top",
              "size": {},
              "url": "http://example.com"
            },
            "width": 1280
          }
        },
        "session_keep_alive_time_in_secs": 60,
        "sip": {
          "password": "string",
          "sip_uri": "string",
          "username": "string"
        },
        "status": "ACTIVE",
        "summarize_on_end": true,
        "title": "string",
        "transcribe_on_end": true,
        "updated_at": "2019-08-24T14:15:22Z"
      }
    }
  ],
  "paging": {
    "end_offset": 30,
    "start_offset": 1,
    "total_count": 30
  },
  "success": true
}
```

- `data` (`get_all_recordings.response.200.data`; array of unknown, required)
  - `audio_download_url` (`get_all_recordings.response.200.data.audio_download_url`; string, required, nullable) — If the audio_config is passed, the URL for downloading the audio recording is returned.
    - format: `uri`
  - `download_url` (`get_all_recordings.response.200.data.download_url`; string, required, nullable) — URL where the recording can be downloaded.
    - format: `uri`
  - `download_url_expiry` (`get_all_recordings.response.200.data.download_url_expiry`; string, required, nullable) — Timestamp when the download URL expires.
    - format: `date-time`
  - `file_size` (`get_all_recordings.response.200.data.file_size`; number, required, nullable) — File size of the recording, in bytes.
  - `id` (`get_all_recordings.response.200.data.id`; string, required) — ID of the recording
    - format: `uuid`
  - `invoked_time` (`get_all_recordings.response.200.data.invoked_time`; string, required) — Timestamp when this recording was invoked.
    - format: `date-time`
  - `output_file_name` (`get_all_recordings.response.200.data.output_file_name`; string, required) — File name of the recording.
  - `session_id` (`get_all_recordings.response.200.data.session_id`; string, required, nullable) — ID of the meeting session this recording is for.
    - format: `uuid`
  - `started_time` (`get_all_recordings.response.200.data.started_time`; string, required, nullable) — Timestamp when this recording actually started after being invoked. Usually a few seconds after `invoked_time`.
    - format: `date-time`
  - `status` (`get_all_recordings.response.200.data.status`; string, required) — Current status of the recording.
    - one of `"INVOKED"`, `"RECORDING"`, `"UPLOADING"`, `"UPLOADED"`, `"ERRORED"`, `"PAUSED"`
  - `stopped_time` (`get_all_recordings.response.200.data.stopped_time`; string, required, nullable) — Timestamp when this recording was stopped. Optional; is present only when the recording has actually been stopped.
    - format: `date-time`
  - `recording_duration` (`get_all_recordings.response.200.data.recording_duration`; integer, optional) — Total recording time in seconds.
  - `storage_config` (`get_all_recordings.response.200.data.storage_config`; realtimekit\_StorageConfig, optional, nullable)
    - `bucket` (`get_all_recordings.response.200.data.storage_config.bucket`; string, required) — Name of the storage medium's bucket.
    - `type` (`get_all_recordings.response.200.data.storage_config.type`; string, required) — Type of storage media.
      - one of `"aws"`, `"azure"`, `"digitalocean"`, `"gcs"`, `"sftp"`, `"cloudflare"`
    - `account_id` (`get_all_recordings.response.200.data.storage_config.account_id`; string, optional) — Cloudflare account ID, a 32-character hexadecimal string. Required for `cloudflare` storage.
    - `auth_method` (`get_all_recordings.response.200.data.storage_config.auth_method`; string, optional) — Authentication method used for "sftp" type storage medium
      - one of `"KEY"`, `"PASSWORD"`
    - `host` (`get_all_recordings.response.200.data.storage_config.host`; string, optional) — SSH destination server host for SFTP type storage medium
    - `path` (`get_all_recordings.response.200.data.storage_config.path`; string, optional) — Path relative to the bucket root at which the recording will be placed.
    - `port` (`get_all_recordings.response.200.data.storage_config.port`; number, optional) — SSH destination server port for SFTP type storage medium
    - `region` (`get_all_recordings.response.200.data.storage_config.region`; string, optional) — Region of the storage medium.
      - example: `"us-east-1"`
    - `username` (`get_all_recordings.response.200.data.storage_config.username`; string, optional) — SSH destination server username for SFTP type storage medium
    - and one of the following:
      - `object`
        - `type` (`get_all_recordings.response.200.data.storage_config.1.type`; unknown, optional)
          - one of `"gcs"`
      - `object`
        - `access_key` (`get_all_recordings.response.200.data.storage_config.2.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`get_all_recordings.response.200.data.storage_config.2.region`; unknown, required)
          - minLength: `1`
        - `secret` (`get_all_recordings.response.200.data.storage_config.2.secret`; unknown, required)
          - minLength: `1`
        - `type` (`get_all_recordings.response.200.data.storage_config.2.type`; unknown, optional)
          - one of `"aws"`
      - `object`
        - `access_key` (`get_all_recordings.response.200.data.storage_config.3.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`get_all_recordings.response.200.data.storage_config.3.region`; unknown, required)
          - minLength: `1`
        - `type` (`get_all_recordings.response.200.data.storage_config.3.type`; unknown, optional)
          - one of `"azure"`, `"digitalocean"`
      - `Option 4`
        - `access_key` (`get_all_recordings.response.200.data.storage_config.4.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`get_all_recordings.response.200.data.storage_config.4.region`; unknown, required)
          - minLength: `1`
        - `type` (`get_all_recordings.response.200.data.storage_config.4.type`; unknown, optional)
          - one of `"sftp"`
        - and one of the following:
          - `object`
            - `auth_method` (`get_all_recordings.response.200.data.storage_config.4.1.auth_method`; unknown, optional)
              - one of `"KEY"`
          - `object`
            - `auth_method` (`get_all_recordings.response.200.data.storage_config.4.2.auth_method`; unknown, optional)
              - one of `"PASSWORD"`
      - `object`
        - `type` (`get_all_recordings.response.200.data.storage_config.5.type`; string, optional)
          - one of `"cloudflare"`
  - `meeting` (`get_all_recordings.response.200.data.meeting`; object, optional)
    - `created_at` (`get_all_recordings.response.200.data.meeting.created_at`; string, required) — Timestamp the object was created at. The time is returned in ISO format.
      - format: `date-time`
    - `id` (`get_all_recordings.response.200.data.meeting.id`; string, required) — ID of the meeting.
      - format: `uuid`
    - `updated_at` (`get_all_recordings.response.200.data.meeting.updated_at`; string, required) — Timestamp the object was updated at. The time is returned in ISO format.
      - format: `date-time`
    - `live_stream_on_start` (`get_all_recordings.response.200.data.meeting.live_stream_on_start`; boolean, optional) — Specifies if the meeting should start getting livestreamed on start.
    - `persist_chat` (`get_all_recordings.response.200.data.meeting.persist_chat`; boolean, optional) — Specifies if Chat within a meeting should persist for a week.
    - `record_on_start` (`get_all_recordings.response.200.data.meeting.record_on_start`; boolean, optional) — Specifies if the meeting should start getting recorded as soon as someone joins the meeting.
    - `recording_config` (`get_all_recordings.response.200.data.meeting.recording_config`; object, optional) — Recording Configurations to be used for this meeting. This level of configs takes higher preference over App level configs on the RealtimeKit developer portal.
      - `audio_config` (`get_all_recordings.response.200.data.meeting.recording_config.audio_config`; object, optional) — Object containing configuration regarding the audio that is being recorded.
        - `channel` (`get_all_recordings.response.200.data.meeting.recording_config.audio_config.channel`; string, optional) — Audio signal pathway within an audio file that carries a specific sound source.
          - one of `"mono"`, `"stereo"` · default: `"stereo"`
        - `codec` (`get_all_recordings.response.200.data.meeting.recording_config.audio_config.codec`; string, optional) — Codec using which the recording will be encoded. If VP8/VP9 is selected for videoConfig, changing audioConfig is not allowed. In this case, the codec in the audioConfig is automatically set to vorbis.
          - one of `"MP3"`, `"AAC"` · default: `"AAC"`
        - `export_file` (`get_all_recordings.response.200.data.meeting.recording_config.audio_config.export_file`; boolean, optional) — Controls whether to export audio file seperately
          - default: `true`
      - `file_name_prefix` (`get_all_recordings.response.200.data.meeting.recording_config.file_name_prefix`; string, optional) — Adds a prefix to the beginning of the file name of the recording.
      - `live_streaming_config` (`get_all_recordings.response.200.data.meeting.recording_config.live_streaming_config`; object, optional)
        - `rtmp_url` (`get_all_recordings.response.200.data.meeting.recording_config.live_streaming_config.rtmp_url`; string, optional) — RTMP URL to stream to
          - format: `uri` · example: `"rtmp://a.rtmp.youtube.com/live2"`
      - `max_seconds` (`get_all_recordings.response.200.data.meeting.recording_config.max_seconds`; number, optional) — Specifies the maximum duration for recording in seconds, ranging from a minimum of 60 seconds to a maximum of 24 hours.
        - maximum: `86400` · minimum: `60`
      - `realtimekit_bucket_config` (`get_all_recordings.response.200.data.meeting.recording_config.realtimekit_bucket_config`; object, optional)
        - `enabled` (`get_all_recordings.response.200.data.meeting.recording_config.realtimekit_bucket_config.enabled`; boolean, required) — Controls whether recordings are uploaded to RealtimeKit's bucket. If set to false, `download_url`, `audio_download_url`, `download_url_expiry` won't be generated for a recording.
      - `storage_config` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config`; realtimekit\_StorageConfig, optional, nullable)
        - `bucket` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.bucket`; string, required) — Name of the storage medium's bucket.
        - `type` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.type`; string, required) — Type of storage media.
          - one of `"aws"`, `"azure"`, `"digitalocean"`, `"gcs"`, `"sftp"`, `"cloudflare"`
        - `account_id` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.account_id`; string, optional) — Cloudflare account ID, a 32-character hexadecimal string. Required for `cloudflare` storage.
        - `auth_method` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.auth_method`; string, optional) — Authentication method used for "sftp" type storage medium
          - one of `"KEY"`, `"PASSWORD"`
        - `host` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.host`; string, optional) — SSH destination server host for SFTP type storage medium
        - `path` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.path`; string, optional) — Path relative to the bucket root at which the recording will be placed.
        - `port` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.port`; number, optional) — SSH destination server port for SFTP type storage medium
        - `region` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.region`; string, optional) — Region of the storage medium.
          - example: `"us-east-1"`
        - `username` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.username`; string, optional) — SSH destination server username for SFTP type storage medium
        - and one of the following:
          - `object`
            - `type` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.1.type`; unknown, optional)
              - one of `"gcs"`
          - `object`
            - `access_key` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.2.access_key`; unknown, required)
              - minLength: `1`
            - `region` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.2.region`; unknown, required)
              - minLength: `1`
            - `secret` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.2.secret`; unknown, required)
              - minLength: `1`
            - `type` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.2.type`; unknown, optional)
              - one of `"aws"`
          - `object`
            - `access_key` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.3.access_key`; unknown, required)
              - minLength: `1`
            - `region` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.3.region`; unknown, required)
              - minLength: `1`
            - `type` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.3.type`; unknown, optional)
              - one of `"azure"`, `"digitalocean"`
          - `Option 4`
            - `access_key` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.4.access_key`; unknown, required)
              - minLength: `1`
            - `region` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.4.region`; unknown, required)
              - minLength: `1`
            - `type` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.4.type`; unknown, optional)
              - one of `"sftp"`
            - and one of the following:
              - `object`
                - `auth_method` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.4.1.auth_method`; unknown, optional)
                  - one of `"KEY"`
              - `object`
                - `auth_method` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.4.2.auth_method`; unknown, optional)
                  - one of `"PASSWORD"`
          - `object`
            - `type` (`get_all_recordings.response.200.data.meeting.recording_config.storage_config.5.type`; string, optional)
              - one of `"cloudflare"`
      - `video_config` (`get_all_recordings.response.200.data.meeting.recording_config.video_config`; object, optional)
        - `codec` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.codec`; string, optional) — Codec using which the recording will be encoded.
          - one of `"H264"`, `"VP8"`, `"VP9"` · default: `"H264"`
        - `export_file` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.export_file`; boolean, optional) — Controls whether to export video file seperately
          - default: `true`
        - `height` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.height`; integer, optional) — Height of the recording video in pixels
          - maximum: `1920` · minimum: `1` · default: `720` · example: `720`
        - `watermark` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.watermark`; object, optional) — Watermark to be added to the recording
          - `position` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.watermark.position`; string, optional) — Position of the watermark
            - one of `"left top"`, `"right top"`, `"left bottom"`, `"right bottom"` · default: `"left top"`
          - `size` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.watermark.size`; object, optional) — Size of the watermark
            - `height` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.watermark.size.height`; integer, optional) — Height of the watermark in px
              - minimum: `1`
            - `width` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.watermark.size.width`; integer, optional) — Width of the watermark in px
              - minimum: `1`
          - `url` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.watermark.url`; string, optional) — URL of the watermark image
            - format: `uri`
        - `width` (`get_all_recordings.response.200.data.meeting.recording_config.video_config.width`; integer, optional) — Width of the recording video in pixels
          - maximum: `1920` · minimum: `1` · default: `1280` · example: `1280`
    - `session_keep_alive_time_in_secs` (`get_all_recordings.response.200.data.meeting.session_keep_alive_time_in_secs`; number, optional) — Time in seconds, for which a session remains active, after the last participant has left the meeting.
      - maximum: `600` · minimum: `60` · default: `60`
    - `sip` (`get_all_recordings.response.200.data.meeting.sip`; object, optional, nullable) — SIP dial-in details. `null` if SIP is not enabled for the meeting.
      - `password` (`get_all_recordings.response.200.data.meeting.sip.password`; string, required) — Password for SIP digest authentication. Keep it secret.
      - `sip_uri` (`get_all_recordings.response.200.data.meeting.sip.sip_uri`; string, required) — SIP URI to dial. Configure it in your SIP provider or PBX.
      - `username` (`get_all_recordings.response.200.data.meeting.sip.username`; string, required) — Username for SIP digest authentication.
    - `status` (`get_all_recordings.response.200.data.meeting.status`; string, optional) — Whether the meeting is `ACTIVE` or `INACTIVE`. Users will not be able to join an `INACTIVE` meeting.
      - one of `"ACTIVE"`, `"INACTIVE"`
    - `summarize_on_end` (`get_all_recordings.response.200.data.meeting.summarize_on_end`; boolean, optional) — Automatically generate summary of meetings using transcripts. Requires Transcriptions to be enabled, and can be retrieved via Webhooks or summary API.
    - `title` (`get_all_recordings.response.200.data.meeting.title`; string, optional) — Title of the meeting.
    - `transcribe_on_end` (`get_all_recordings.response.200.data.meeting.transcribe_on_end`; boolean, optional) — Automatically generate transcripts when the meeting ends.
- `paging` (`get_all_recordings.response.200.paging`; object, required)
  - `end_offset` (`get_all_recordings.response.200.paging.end_offset`; number, required)
    - example: `30`
  - `start_offset` (`get_all_recordings.response.200.paging.start_offset`; number, required)
    - example: `1`
  - `total_count` (`get_all_recordings.response.200.paging.total_count`; number, required)
    - minimum: `0` · example: `30`
- `success` (`get_all_recordings.response.200.success`; boolean, required)
  - example: `true`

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

- `error` (`get_all_recordings.response.4XX.error`; object, required)
  - `code` (`get_all_recordings.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get_all_recordings.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get_all_recordings.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get_all_recordings.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get_all_recordings.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get_all_recordings.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get_all_recordings.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get_all_recordings.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get_all_recordings.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/recordings/methods/list/index.md
