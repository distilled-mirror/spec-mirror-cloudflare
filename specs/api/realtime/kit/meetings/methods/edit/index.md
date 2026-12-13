---
title: "Update a meeting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a meeting

Path: API Reference › Realtime › Kit › Meetings

`PATCH /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}`

Updates a meeting in an App for the given meeting ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`update_meeting.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`update_meeting.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`update_meeting.path.meeting_id`; string, required) — ID of the meeting. Fetch the meeting ID using the create a meeting API.
  - format: `uuid`

## Request body

_Required._

Update meeting body

- `ai_config` (`update_meeting.ai_config`; object, optional) — The AI Config allows you to customize the behavior of meeting transcriptions and summaries
  - `summarization` (`update_meeting.ai_config.summarization`; object, optional) — Summary Config
    - `summary_type` (`update_meeting.ai_config.summarization.summary_type`; string, optional) — Defines the style of the summary, such as general, team meeting, or sales call.
      - one of `"general"`, `"team_meeting"`, `"sales_call"`, `"client_check_in"`, `"interview"`, `"daily_standup"`, `"one_on_one_meeting"`, `"lecture"`, `"code_review"` · default: `"general"`
    - `text_format` (`update_meeting.ai_config.summarization.text_format`; string, optional) — Determines the text format of the summary, such as plain text or markdown.
      - one of `"plain_text"`, `"markdown"` · default: `"markdown"`
    - `word_limit` (`update_meeting.ai_config.summarization.word_limit`; integer, optional) — Sets the maximum number of words in the meeting summary.
      - maximum: `1000` · minimum: `150` · default: `500`
  - `transcription` (`update_meeting.ai_config.transcription`; object, optional) — Transcription Configurations
    - `keywords` (`update_meeting.ai_config.transcription.keywords`; array of string, optional) — Adds specific terms to improve accurate detection during transcription.
    - `language` (`update_meeting.ai_config.transcription.language`; string, optional) — Specifies the language code for transcription to ensure accurate results. If omitted, the language is auto-detected for post-meeting (Whisper) transcription.
      - one of `"en-US"`, `"en-IN"`, `"de"`, `"hi"`, `"sv"`, `"ru"`, `"pl"`, `"el"`, `"fr"`, `"nl"`
    - `profanity_filter` (`update_meeting.ai_config.transcription.profanity_filter`; boolean, optional) — Control the inclusion of offensive language in transcriptions.
      - default: `false`
- `enable_sip` (`update_meeting.enable_sip`; boolean, optional) — Turns SIP dial-in on or off. Turning it off deletes the SIP URI and credentials; calls already in progress continue. Turning it on again creates a new SIP URI and credentials.
- `live_stream_on_start` (`update_meeting.live_stream_on_start`; boolean, optional) — Specifies if the meeting should start getting livestreamed on start.
- `persist_chat` (`update_meeting.persist_chat`; boolean, optional) — If a meeting is updated to persist_chat, meeting chat would remain for a week within the meeting space.
- `record_on_start` (`update_meeting.record_on_start`; boolean, optional) — Specifies if the meeting should start getting recorded as soon as someone joins the meeting.
- `recording_config` (`update_meeting.recording_config`; object, optional) — Recording Configurations to be used for this meeting. This level of configs takes higher preference over App level configs on the RealtimeKit developer portal.
  - `audio_config` (`update_meeting.recording_config.audio_config`; object, optional) — Object containing configuration regarding the audio that is being recorded.
    - `channel` (`update_meeting.recording_config.audio_config.channel`; string, optional) — Audio signal pathway within an audio file that carries a specific sound source.
      - one of `"mono"`, `"stereo"` · default: `"stereo"`
    - `codec` (`update_meeting.recording_config.audio_config.codec`; string, optional) — Codec using which the recording will be encoded. If VP8/VP9 is selected for videoConfig, changing audioConfig is not allowed. In this case, the codec in the audioConfig is automatically set to vorbis.
      - one of `"MP3"`, `"AAC"` · default: `"AAC"`
    - `export_file` (`update_meeting.recording_config.audio_config.export_file`; boolean, optional) — Controls whether to export audio file seperately
      - default: `true`
  - `file_name_prefix` (`update_meeting.recording_config.file_name_prefix`; string, optional) — Adds a prefix to the beginning of the file name of the recording.
  - `live_streaming_config` (`update_meeting.recording_config.live_streaming_config`; object, optional)
    - `rtmp_url` (`update_meeting.recording_config.live_streaming_config.rtmp_url`; string, optional) — RTMP URL to stream to
      - format: `uri` · example: `"rtmp://a.rtmp.youtube.com/live2"`
  - `max_seconds` (`update_meeting.recording_config.max_seconds`; number, optional) — Specifies the maximum duration for recording in seconds, ranging from a minimum of 60 seconds to a maximum of 24 hours.
    - maximum: `86400` · minimum: `60`
  - `realtimekit_bucket_config` (`update_meeting.recording_config.realtimekit_bucket_config`; object, optional)
    - `enabled` (`update_meeting.recording_config.realtimekit_bucket_config.enabled`; boolean, required) — Controls whether recordings are uploaded to RealtimeKit's bucket. If set to false, `download_url`, `audio_download_url`, `download_url_expiry` won't be generated for a recording.
  - `storage_config` (`update_meeting.recording_config.storage_config`; realtimekit\_StorageConfig, optional, nullable)
    - `bucket` (`update_meeting.recording_config.storage_config.bucket`; string, required) — Name of the storage medium's bucket.
    - `type` (`update_meeting.recording_config.storage_config.type`; string, required) — Type of storage media.
      - one of `"aws"`, `"azure"`, `"digitalocean"`, `"gcs"`, `"sftp"`, `"cloudflare"`
    - `access_key` (`update_meeting.recording_config.storage_config.access_key`; string, optional) — Access key of the storage medium. Access key is not required for the `gcs` storage media type. Note that this field is not readable by clients, only writeable.
    - `account_id` (`update_meeting.recording_config.storage_config.account_id`; string, optional) — Cloudflare account ID, a 32-character hexadecimal string. Required for `cloudflare` storage.
    - `auth_method` (`update_meeting.recording_config.storage_config.auth_method`; string, optional) — Authentication method used for "sftp" type storage medium
      - one of `"KEY"`, `"PASSWORD"`
    - `host` (`update_meeting.recording_config.storage_config.host`; string, optional) — SSH destination server host for SFTP type storage medium
    - `password` (`update_meeting.recording_config.storage_config.password`; string, optional) — SSH destination server password for SFTP type storage medium when auth_method is "PASSWORD". If auth_method is "KEY", this specifies the password for the ssh private key.
    - `path` (`update_meeting.recording_config.storage_config.path`; string, optional) — Path relative to the bucket root at which the recording will be placed.
    - `port` (`update_meeting.recording_config.storage_config.port`; number, optional) — SSH destination server port for SFTP type storage medium
    - `private_key` (`update_meeting.recording_config.storage_config.private_key`; string, optional) — Private key used to login to destination SSH server for SFTP type storage medium, when auth_method used is "KEY"
    - `region` (`update_meeting.recording_config.storage_config.region`; string, optional) — Region of the storage medium.
      - example: `"us-east-1"`
    - `secret` (`update_meeting.recording_config.storage_config.secret`; string, optional) — Secret key of the storage medium. Required for `aws` storage. Similar to `access_key`, it is only writeable by clients, not readable.
    - `username` (`update_meeting.recording_config.storage_config.username`; string, optional) — SSH destination server username for SFTP type storage medium
    - and one of the following:
      - `object`
        - `type` (`update_meeting.recording_config.storage_config.1.type`; unknown, optional)
          - one of `"gcs"`
      - `object`
        - `access_key` (`update_meeting.recording_config.storage_config.2.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`update_meeting.recording_config.storage_config.2.region`; unknown, required)
          - minLength: `1`
        - `secret` (`update_meeting.recording_config.storage_config.2.secret`; unknown, required)
          - minLength: `1`
        - `type` (`update_meeting.recording_config.storage_config.2.type`; unknown, optional)
          - one of `"aws"`
      - `object`
        - `access_key` (`update_meeting.recording_config.storage_config.3.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`update_meeting.recording_config.storage_config.3.region`; unknown, required)
          - minLength: `1`
        - `type` (`update_meeting.recording_config.storage_config.3.type`; unknown, optional)
          - one of `"azure"`, `"digitalocean"`
      - `Option 4`
        - `access_key` (`update_meeting.recording_config.storage_config.4.access_key`; unknown, required)
          - minLength: `1`
        - `region` (`update_meeting.recording_config.storage_config.4.region`; unknown, required)
          - minLength: `1`
        - `type` (`update_meeting.recording_config.storage_config.4.type`; unknown, optional)
          - one of `"sftp"`
        - and one of the following:
          - `object`
            - `auth_method` (`update_meeting.recording_config.storage_config.4.1.auth_method`; unknown, optional)
              - one of `"KEY"`
          - `object`
            - `auth_method` (`update_meeting.recording_config.storage_config.4.2.auth_method`; unknown, optional)
              - one of `"PASSWORD"`
      - `object`
        - `type` (`update_meeting.recording_config.storage_config.5.type`; string, optional)
          - one of `"cloudflare"`
  - `video_config` (`update_meeting.recording_config.video_config`; object, optional)
    - `codec` (`update_meeting.recording_config.video_config.codec`; string, optional) — Codec using which the recording will be encoded.
      - one of `"H264"`, `"VP8"`, `"VP9"` · default: `"H264"`
    - `export_file` (`update_meeting.recording_config.video_config.export_file`; boolean, optional) — Controls whether to export video file seperately
      - default: `true`
    - `height` (`update_meeting.recording_config.video_config.height`; integer, optional) — Height of the recording video in pixels
      - maximum: `1920` · minimum: `1` · default: `720` · example: `720`
    - `watermark` (`update_meeting.recording_config.video_config.watermark`; object, optional) — Watermark to be added to the recording
      - `position` (`update_meeting.recording_config.video_config.watermark.position`; string, optional) — Position of the watermark
        - one of `"left top"`, `"right top"`, `"left bottom"`, `"right bottom"` · default: `"left top"`
      - `size` (`update_meeting.recording_config.video_config.watermark.size`; object, optional) — Size of the watermark
        - `height` (`update_meeting.recording_config.video_config.watermark.size.height`; integer, optional) — Height of the watermark in px
          - minimum: `1`
        - `width` (`update_meeting.recording_config.video_config.watermark.size.width`; integer, optional) — Width of the watermark in px
          - minimum: `1`
      - `url` (`update_meeting.recording_config.video_config.watermark.url`; string, optional) — URL of the watermark image
        - format: `uri`
    - `width` (`update_meeting.recording_config.video_config.width`; integer, optional) — Width of the recording video in pixels
      - maximum: `1920` · minimum: `1` · default: `1280` · example: `1280`
- `session_keep_alive_time_in_secs` (`update_meeting.session_keep_alive_time_in_secs`; number, optional) — Time in seconds, for which a session remains active, after the last participant has left the meeting.
  - maximum: `600` · minimum: `60`
- `status` (`update_meeting.status`; string, optional) — Whether the meeting is `ACTIVE` or `INACTIVE`. Users will not be able to join an `INACTIVE` meeting.
  - one of `"ACTIVE"`, `"INACTIVE"` · example: `"INACTIVE"`
- `summarize_on_end` (`update_meeting.summarize_on_end`; boolean, optional) — Automatically generate summary of meetings using transcripts. Requires Transcriptions to be enabled, and can be retrieved via Webhooks or summary API.
- `title` (`update_meeting.title`; string, optional) — Title of the meeting
- `transcribe_on_end` (`update_meeting.transcribe_on_end`; boolean, optional) — Automatically generate transcripts when the meeting ends.

## Example request

```json
{
  "ai_config": {
    "summarization": {
      "summary_type": "general",
      "text_format": "plain_text",
      "word_limit": 500
    },
    "transcription": {
      "keywords": [
        "string"
      ],
      "language": "en-US",
      "profanity_filter": false
    }
  },
  "enable_sip": true,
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
      "access_key": "string",
      "account_id": "string",
      "auth_method": "KEY",
      "bucket": "string",
      "host": "string",
      "password": "string",
      "path": "string",
      "port": 0,
      "private_key": "string",
      "region": "us-east-1",
      "secret": "string",
      "type": "gcs",
      "username": "string"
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
  },
  "session_keep_alive_time_in_secs": 60,
  "status": "INACTIVE",
  "summarize_on_end": true,
  "title": "string",
  "transcribe_on_end": true
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings edit <meeting-id> \
    --app-id <app-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"status":"INACTIVE"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.meetings.updateMeetingByID(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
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
response = client.realtime_kit.meetings.update_meeting_by_id(
    meeting_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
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
  response, err := client.RealtimeKit.Meetings.UpdateMeetingByID(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.MeetingUpdateMeetingByIDParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Success Response

#### Example

```json
{
  "data": {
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
          "size": {
            "height": 1,
            "width": 1
          },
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
    "updated_at": "2019-08-24T14:15:22Z",
    "ai_config": {
      "summarization": {
        "summary_type": "general",
        "text_format": "plain_text",
        "word_limit": 500
      },
      "transcription": {
        "keywords": [
          "string"
        ],
        "language": "en-US",
        "profanity_filter": false
      }
    }
  },
  "success": true
}
```

- `success` (`update_meeting.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`
- `data` (`update_meeting.response.200.data`; object, optional)
  - `ai_config` (`update_meeting.response.200.data.ai_config`; object, optional) — The AI Config allows you to customize the behavior of meeting transcriptions and summaries
    - `summarization` (`update_meeting.response.200.data.ai_config.summarization`; object, optional) — Summary Config
      - `summary_type` (`update_meeting.response.200.data.ai_config.summarization.summary_type`; string, optional) — Defines the style of the summary, such as general, team meeting, or sales call.
        - one of `"general"`, `"team_meeting"`, `"sales_call"`, `"client_check_in"`, `"interview"`, `"daily_standup"`, `"one_on_one_meeting"`, `"lecture"`, `"code_review"` · default: `"general"`
      - `text_format` (`update_meeting.response.200.data.ai_config.summarization.text_format`; string, optional) — Determines the text format of the summary, such as plain text or markdown.
        - one of `"plain_text"`, `"markdown"` · default: `"markdown"`
      - `word_limit` (`update_meeting.response.200.data.ai_config.summarization.word_limit`; integer, optional) — Sets the maximum number of words in the meeting summary.
        - maximum: `1000` · minimum: `150` · default: `500`
    - `transcription` (`update_meeting.response.200.data.ai_config.transcription`; object, optional) — Transcription Configurations
      - `keywords` (`update_meeting.response.200.data.ai_config.transcription.keywords`; array of string, optional) — Adds specific terms to improve accurate detection during transcription.
      - `language` (`update_meeting.response.200.data.ai_config.transcription.language`; string, optional) — Specifies the language code for transcription to ensure accurate results. If omitted, the language is auto-detected for post-meeting (Whisper) transcription.
        - one of `"en-US"`, `"en-IN"`, `"de"`, `"hi"`, `"sv"`, `"ru"`, `"pl"`, `"el"`, `"fr"`, `"nl"`
      - `profanity_filter` (`update_meeting.response.200.data.ai_config.transcription.profanity_filter`; boolean, optional) — Control the inclusion of offensive language in transcriptions.
        - default: `false`

### 500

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

- `error` (`update_meeting.response.500.error`; object, required)
  - `code` (`update_meeting.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`update_meeting.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`update_meeting.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`update_meeting.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`update_meeting.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`update_meeting.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`update_meeting.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`update_meeting.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`update_meeting.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`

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

- `error` (`update_meeting.response.4XX.error`; object, required)
  - `code` (`update_meeting.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`update_meeting.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`update_meeting.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`update_meeting.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`update_meeting.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`update_meeting.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`update_meeting.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`update_meeting.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`update_meeting.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/methods/edit/index.md
