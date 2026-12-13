---
title: "Delete a preset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a preset

Path: API Reference › Realtime › Kit › Presets

`DELETE /accounts/{account_id}/realtime/kit/{app_id}/presets/{preset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/presets/{preset_id}`

Deletes a preset using the provided preset ID

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`delete-presets-preset_id.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`delete-presets-preset_id.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `preset_id` (`delete-presets-preset_id.path.preset_id`; string, required) — ID of the preset to fetch
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf realtime kit presets delete <preset-id> \
    --app-id <app-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/presets/$PRESET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const preset = await client.realtimeKit.presets.delete('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
});

console.log(preset.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
preset = client.realtime_kit.presets.delete(
    preset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
)
print(preset.data)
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
  preset, err := client.RealtimeKit.Presets.Delete(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.PresetDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", preset.Data)
}

```

## Responses

### 200

Success response

#### Example

```json
{
  "data": {
    "created_at": "2019-08-24T14:15:22Z",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "updated_at": "2019-08-24T14:15:22Z",
    "config": {
      "livestream_viewer_qualities": [],
      "max_screenshare_count": 0,
      "max_video_streams": {
        "desktop": 0,
        "mobile": 0
      },
      "media": {
        "audio": {
          "enable_high_bitrate": true,
          "enable_stereo": true
        },
        "screenshare": {
          "frame_rate": 0,
          "quality": "hd"
        },
        "video": {
          "frame_rate": 30,
          "quality": "hd",
          "simulcast": false
        }
      },
      "view_type": "GROUP_CALL"
    },
    "name": "string",
    "permissions": {
      "accept_stage_requests": true,
      "accept_waiting_requests": true,
      "can_accept_production_requests": true,
      "can_change_participant_permissions": true,
      "can_edit_display_name": true,
      "can_edit_meeting_title": true,
      "can_livestream": true,
      "can_record": true,
      "can_spotlight": true,
      "chat": {
        "private": {
          "can_receive": true,
          "can_send": true,
          "files": true,
          "text": true
        },
        "public": {
          "can_send": true,
          "files": true,
          "text": true
        }
      },
      "connected_meetings": {
        "can_alter_connected_meetings": true,
        "can_switch_connected_meetings": true,
        "can_switch_to_parent_meeting": true
      },
      "disable_participant_audio": true,
      "disable_participant_screensharing": true,
      "disable_participant_video": true,
      "hidden_participant": true,
      "is_recorder": true,
      "kick_participant": true,
      "media": {
        "audio": {
          "can_produce": "ALLOWED"
        },
        "screenshare": {
          "can_produce": "ALLOWED"
        },
        "video": {
          "can_produce": "ALLOWED"
        }
      },
      "pin_participant": true,
      "plugins": {
        "can_close": true,
        "can_edit_config": true,
        "can_start": true,
        "config": {
          "property1": {
            "access_control": "FULL_ACCESS",
            "handles_view_only": true
          },
          "property2": {
            "access_control": "FULL_ACCESS",
            "handles_view_only": true
          }
        }
      },
      "polls": {
        "can_create": true,
        "can_view": true,
        "can_vote": true
      },
      "recorder_type": "RECORDER",
      "show_participant_list": true,
      "stage_access": "ALLOWED",
      "stage_enabled": true,
      "transcription_enabled": true,
      "waiting_room_type": "SKIP"
    },
    "ui": {
      "design_tokens": {
        "border_radius": "sharp",
        "border_width": "none",
        "colors": {
          "background": {
            "600": "string",
            "700": "string",
            "800": "string",
            "900": "string",
            "1000": "string"
          },
          "brand": {
            "300": "string",
            "400": "string",
            "500": "string",
            "600": "string",
            "700": "string"
          },
          "danger": "string",
          "success": "string",
          "text": "string",
          "text_on_brand": "string",
          "video_bg": "string",
          "warning": "string"
        },
        "font_family": "string",
        "google_font": "string",
        "logo": "http://example.com",
        "spacing_base": 1,
        "theme": "darkest"
      }
    }
  },
  "success": true
}
```

- `data` (`delete-presets-preset_id.response.200.data`; object, required)
  - `created_at` (`delete-presets-preset_id.response.200.data.created_at`; string, required) — Timestamp this preset was created at
    - format: `date-time`
  - `id` (`delete-presets-preset_id.response.200.data.id`; string, required) — ID of the preset
    - format: `uuid`
  - `updated_at` (`delete-presets-preset_id.response.200.data.updated_at`; string, required) — Timestamp this preset was last updated
    - format: `date-time`
  - `config` (`delete-presets-preset_id.response.200.data.config`; object, required)
    - `max_screenshare_count` (`delete-presets-preset_id.response.200.data.config.max_screenshare_count`; number, required) — Maximum number of screen shares that can be active at a given time
    - `max_video_streams` (`delete-presets-preset_id.response.200.data.config.max_video_streams`; object, required) — Maximum number of streams that are visible on a device
      - `desktop` (`delete-presets-preset_id.response.200.data.config.max_video_streams.desktop`; number, required) — Maximum number of video streams visible on desktop devices
      - `mobile` (`delete-presets-preset_id.response.200.data.config.max_video_streams.mobile`; number, required) — Maximum number of streams visible on mobile devices
    - `media` (`delete-presets-preset_id.response.200.data.config.media`; object, required) — Media configuration options. eg: Video quality
      - `screenshare` (`delete-presets-preset_id.response.200.data.config.media.screenshare`; object, required) — Configuration options for participant screen shares
        - `frame_rate` (`delete-presets-preset_id.response.200.data.config.media.screenshare.frame_rate`; number, required) — Frame rate of screen share
        - `quality` (`delete-presets-preset_id.response.200.data.config.media.screenshare.quality`; string, required) — Quality of screen share
          - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
      - `video` (`delete-presets-preset_id.response.200.data.config.media.video`; object, required) — Configuration options for participant videos
        - `frame_rate` (`delete-presets-preset_id.response.200.data.config.media.video.frame_rate`; number, required) — Frame rate of participants' video
          - maximum: `30`
        - `quality` (`delete-presets-preset_id.response.200.data.config.media.video.quality`; string, required) — Video quality of participants
          - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
        - `simulcast` (`delete-presets-preset_id.response.200.data.config.media.video.simulcast`; boolean, optional) — Enable simulcast for participant videos.
          - default: `false`
      - `audio` (`delete-presets-preset_id.response.200.data.config.media.audio`; object, optional) — Control options for Audio quality.
        - `enable_high_bitrate` (`delete-presets-preset_id.response.200.data.config.media.audio.enable_high_bitrate`; boolean, optional) — Enable High Quality Audio for your meetings
        - `enable_stereo` (`delete-presets-preset_id.response.200.data.config.media.audio.enable_stereo`; boolean, optional) — Enable Stereo for your meetings
    - `view_type` (`delete-presets-preset_id.response.200.data.config.view_type`; string, required) — Type of the meeting
      - one of `"GROUP_CALL"`, `"WEBINAR"`, `"AUDIO_ROOM"`, `"LIVESTREAM"`
    - `livestream_viewer_qualities` (`delete-presets-preset_id.response.200.data.config.livestream_viewer_qualities`; array of integer, optional, nullable) — Livestream viewer quality levels.
      - minimum: `0` · default: `[]`
  - `name` (`delete-presets-preset_id.response.200.data.name`; string, required) — Name of the preset
  - `permissions` (`delete-presets-preset_id.response.200.data.permissions`; object, required)
    - `accept_waiting_requests` (`delete-presets-preset_id.response.200.data.permissions.accept_waiting_requests`; boolean, required) — Whether this participant can accept waiting requests
    - `can_accept_production_requests` (`delete-presets-preset_id.response.200.data.permissions.can_accept_production_requests`; boolean, required)
    - `can_change_participant_permissions` (`delete-presets-preset_id.response.200.data.permissions.can_change_participant_permissions`; boolean, required)
    - `can_edit_display_name` (`delete-presets-preset_id.response.200.data.permissions.can_edit_display_name`; boolean, required)
    - `can_livestream` (`delete-presets-preset_id.response.200.data.permissions.can_livestream`; boolean, required)
    - `can_record` (`delete-presets-preset_id.response.200.data.permissions.can_record`; boolean, required)
    - `can_spotlight` (`delete-presets-preset_id.response.200.data.permissions.can_spotlight`; boolean, required)
    - `chat` (`delete-presets-preset_id.response.200.data.permissions.chat`; object, required)
      - `private` (`delete-presets-preset_id.response.200.data.permissions.chat.private`; object, required)
        - `can_receive` (`delete-presets-preset_id.response.200.data.permissions.chat.private.can_receive`; boolean, required)
        - `can_send` (`delete-presets-preset_id.response.200.data.permissions.chat.private.can_send`; boolean, required)
        - `files` (`delete-presets-preset_id.response.200.data.permissions.chat.private.files`; boolean, required)
        - `text` (`delete-presets-preset_id.response.200.data.permissions.chat.private.text`; boolean, required)
      - `public` (`delete-presets-preset_id.response.200.data.permissions.chat.public`; object, required)
        - `can_send` (`delete-presets-preset_id.response.200.data.permissions.chat.public.can_send`; boolean, required) — Can send messages in general
        - `files` (`delete-presets-preset_id.response.200.data.permissions.chat.public.files`; boolean, required) — Can send file messages
        - `text` (`delete-presets-preset_id.response.200.data.permissions.chat.public.text`; boolean, required) — Can send text messages
    - `connected_meetings` (`delete-presets-preset_id.response.200.data.permissions.connected_meetings`; object, required)
      - `can_alter_connected_meetings` (`delete-presets-preset_id.response.200.data.permissions.connected_meetings.can_alter_connected_meetings`; boolean, required)
      - `can_switch_connected_meetings` (`delete-presets-preset_id.response.200.data.permissions.connected_meetings.can_switch_connected_meetings`; boolean, required)
      - `can_switch_to_parent_meeting` (`delete-presets-preset_id.response.200.data.permissions.connected_meetings.can_switch_to_parent_meeting`; boolean, required)
    - `disable_participant_audio` (`delete-presets-preset_id.response.200.data.permissions.disable_participant_audio`; boolean, required)
    - `disable_participant_screensharing` (`delete-presets-preset_id.response.200.data.permissions.disable_participant_screensharing`; boolean, required)
    - `disable_participant_video` (`delete-presets-preset_id.response.200.data.permissions.disable_participant_video`; boolean, required)
    - `hidden_participant` (`delete-presets-preset_id.response.200.data.permissions.hidden_participant`; boolean, required) — Whether this participant is visible to others or not
    - `kick_participant` (`delete-presets-preset_id.response.200.data.permissions.kick_participant`; boolean, required)
    - `media` (`delete-presets-preset_id.response.200.data.permissions.media`; object, required) — Media permissions
      - `audio` (`delete-presets-preset_id.response.200.data.permissions.media.audio`; object, required) — Audio permissions
        - `can_produce` (`delete-presets-preset_id.response.200.data.permissions.media.audio.can_produce`; string, required) — Can produce audio
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
      - `screenshare` (`delete-presets-preset_id.response.200.data.permissions.media.screenshare`; object, required) — Screenshare permissions
        - `can_produce` (`delete-presets-preset_id.response.200.data.permissions.media.screenshare.can_produce`; string, required) — Can produce screen share video
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
      - `video` (`delete-presets-preset_id.response.200.data.permissions.media.video`; object, required) — Video permissions
        - `can_produce` (`delete-presets-preset_id.response.200.data.permissions.media.video.can_produce`; string, required) — Can produce video
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `pin_participant` (`delete-presets-preset_id.response.200.data.permissions.pin_participant`; boolean, required)
    - `plugins` (`delete-presets-preset_id.response.200.data.permissions.plugins`; object, required) — Plugin permissions
      - `can_close` (`delete-presets-preset_id.response.200.data.permissions.plugins.can_close`; boolean, required) — Can close plugins that are already open
      - `can_edit_config` (`delete-presets-preset_id.response.200.data.permissions.plugins.can_edit_config`; boolean, required) — Can edit plugin config
      - `can_start` (`delete-presets-preset_id.response.200.data.permissions.plugins.can_start`; boolean, required) — Can start plugins
      - `config` (`delete-presets-preset_id.response.200.data.permissions.plugins.config`; map of object, required) — Plugin configuration keyed by plugin UUID.
    - `polls` (`delete-presets-preset_id.response.200.data.permissions.polls`; object, required) — Poll permissions
      - `can_create` (`delete-presets-preset_id.response.200.data.permissions.polls.can_create`; boolean, required) — Can create polls
      - `can_view` (`delete-presets-preset_id.response.200.data.permissions.polls.can_view`; boolean, required) — Can view polls
      - `can_vote` (`delete-presets-preset_id.response.200.data.permissions.polls.can_vote`; boolean, required) — Can vote on polls
    - `recorder_type` (`delete-presets-preset_id.response.200.data.permissions.recorder_type`; string, required) — Type of the recording peer
      - one of `"RECORDER"`, `"LIVESTREAMER"`, `"NONE"`
    - `show_participant_list` (`delete-presets-preset_id.response.200.data.permissions.show_participant_list`; boolean, required)
    - `waiting_room_type` (`delete-presets-preset_id.response.200.data.permissions.waiting_room_type`; string, required) — Waiting room type
      - one of `"SKIP"`, `"ON_PRIVILEGED_USER_ENTRY"`, `"SKIP_ON_ACCEPT"`
    - `accept_stage_requests` (`delete-presets-preset_id.response.200.data.permissions.accept_stage_requests`; boolean, optional)
    - `can_edit_meeting_title` (`delete-presets-preset_id.response.200.data.permissions.can_edit_meeting_title`; boolean, optional) — Allows renaming the meeting for the current session
    - `is_recorder` (`delete-presets-preset_id.response.200.data.permissions.is_recorder`; boolean, optional)
    - `stage_access` (`delete-presets-preset_id.response.200.data.permissions.stage_access`; string, optional)
      - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `stage_enabled` (`delete-presets-preset_id.response.200.data.permissions.stage_enabled`; boolean, optional)
    - `transcription_enabled` (`delete-presets-preset_id.response.200.data.permissions.transcription_enabled`; boolean, optional)
  - `ui` (`delete-presets-preset_id.response.200.data.ui`; object, required)
    - `design_tokens` (`delete-presets-preset_id.response.200.data.ui.design_tokens`; object, required)
      - `border_radius` (`delete-presets-preset_id.response.200.data.ui.design_tokens.border_radius`; string, required)
        - one of `"sharp"`, `"rounded"`, `"extra-rounded"`, `"circular"`
      - `border_width` (`delete-presets-preset_id.response.200.data.ui.design_tokens.border_width`; string, required)
        - one of `"none"`, `"thin"`, `"fat"`
      - `colors` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors`; object, required)
        - `background` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.background`; object, required)
          - `600` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.background.600`; string, required)
          - `700` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.background.700`; string, required)
          - `800` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.background.800`; string, required)
          - `900` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.background.900`; string, required)
          - `1000` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.background.1000`; string, required)
        - `brand` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.brand`; object, required)
          - `300` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.300`; string, required)
          - `400` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.400`; string, required)
          - `500` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.500`; string, required)
          - `600` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.600`; string, required)
          - `700` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.700`; string, required)
        - `danger` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.danger`; string, required)
        - `success` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.success`; string, required)
        - `text` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.text`; string, required)
        - `text_on_brand` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.text_on_brand`; string, required)
        - `video_bg` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.video_bg`; string, required)
        - `warning` (`delete-presets-preset_id.response.200.data.ui.design_tokens.colors.warning`; string, required)
      - `spacing_base` (`delete-presets-preset_id.response.200.data.ui.design_tokens.spacing_base`; number, required)
        - minimum: `1`
      - `theme` (`delete-presets-preset_id.response.200.data.ui.design_tokens.theme`; string, required)
        - one of `"darkest"`, `"dark"`, `"light"`
      - `font_family` (`delete-presets-preset_id.response.200.data.ui.design_tokens.font_family`; string, optional)
      - `google_font` (`delete-presets-preset_id.response.200.data.ui.design_tokens.google_font`; string, optional)
      - `logo` (`delete-presets-preset_id.response.200.data.ui.design_tokens.logo`; string, optional)
        - format: `uri`
- `success` (`delete-presets-preset_id.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`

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

- `error` (`delete-presets-preset_id.response.4XX.error`; object, required)
  - `code` (`delete-presets-preset_id.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`delete-presets-preset_id.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`delete-presets-preset_id.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`delete-presets-preset_id.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`delete-presets-preset_id.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`delete-presets-preset_id.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`delete-presets-preset_id.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`delete-presets-preset_id.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`delete-presets-preset_id.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/presets/methods/delete/index.md
