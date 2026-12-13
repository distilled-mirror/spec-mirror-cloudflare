---
title: "Fetch a meeting for an App"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch a meeting for an App

Path: API Reference › Realtime › Kit › Meetings

`GET /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}`

Returns a meeting details in an App for the given meeting ID.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_meeting.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get_meeting.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`get_meeting.path.meeting_id`; string, required) — ID of the meeting. Fetch the meeting ID using the create a meeting API.
  - format: `uuid`

## Query parameters

- `name` (`get_meeting.query.name`; string, optional)

## Code samples

### cf CLI

```cf
cf realtime kit meetings get <meeting-id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.meetings.getMeetingByID(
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
response = client.realtime_kit.meetings.get_meeting_by_id(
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
  response, err := client.RealtimeKit.Meetings.GetMeetingByID(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.MeetingGetMeetingByIDParams{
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

- `success` (`get_meeting.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`
- `data` (`get_meeting.response.200.data`; object, optional)
  - `ai_config` (`get_meeting.response.200.data.ai_config`; object, optional) — The AI Config allows you to customize the behavior of meeting transcriptions and summaries
    - `summarization` (`get_meeting.response.200.data.ai_config.summarization`; object, optional) — Summary Config
      - `summary_type` (`get_meeting.response.200.data.ai_config.summarization.summary_type`; string, optional) — Defines the style of the summary, such as general, team meeting, or sales call.
        - one of `"general"`, `"team_meeting"`, `"sales_call"`, `"client_check_in"`, `"interview"`, `"daily_standup"`, `"one_on_one_meeting"`, `"lecture"`, `"code_review"` · default: `"general"`
      - `text_format` (`get_meeting.response.200.data.ai_config.summarization.text_format`; string, optional) — Determines the text format of the summary, such as plain text or markdown.
        - one of `"plain_text"`, `"markdown"` · default: `"markdown"`
      - `word_limit` (`get_meeting.response.200.data.ai_config.summarization.word_limit`; integer, optional) — Sets the maximum number of words in the meeting summary.
        - maximum: `1000` · minimum: `150` · default: `500`
    - `transcription` (`get_meeting.response.200.data.ai_config.transcription`; object, optional) — Transcription Configurations
      - `keywords` (`get_meeting.response.200.data.ai_config.transcription.keywords`; array of string, optional) — Adds specific terms to improve accurate detection during transcription.
      - `language` (`get_meeting.response.200.data.ai_config.transcription.language`; string, optional) — Specifies the language code for transcription to ensure accurate results. If omitted, the language is auto-detected for post-meeting (Whisper) transcription.
        - one of `"en-US"`, `"en-IN"`, `"de"`, `"hi"`, `"sv"`, `"ru"`, `"pl"`, `"el"`, `"fr"`, `"nl"`
      - `profanity_filter` (`get_meeting.response.200.data.ai_config.transcription.profanity_filter`; boolean, optional) — Control the inclusion of offensive language in transcriptions.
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

- `error` (`get_meeting.response.500.error`; object, required)
  - `code` (`get_meeting.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get_meeting.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get_meeting.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get_meeting.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get_meeting.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get_meeting.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get_meeting.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get_meeting.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get_meeting.response.500.success`; boolean, required) — Success status of the request.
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

- `error` (`get_meeting.response.4XX.error`; object, required)
  - `code` (`get_meeting.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get_meeting.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get_meeting.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get_meeting.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get_meeting.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get_meeting.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get_meeting.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get_meeting.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get_meeting.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/methods/get/index.md
