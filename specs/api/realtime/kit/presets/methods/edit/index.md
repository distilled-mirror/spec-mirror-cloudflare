---
title: "Update a preset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a preset

Path: API Reference › Realtime › Kit › Presets

`PATCH /accounts/{account_id}/realtime/kit/{app_id}/presets/{preset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/presets/{preset_id}`

Update a preset by the provided preset ID

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`patch-presets-preset_id.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`patch-presets-preset_id.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `preset_id` (`patch-presets-preset_id.path.preset_id`; string, required) — ID of the preset to fetch
  - format: `uuid`

## Request body

_Required._

- `config` (`patch-presets-preset_id.config`; object, optional)
  - `livestream_viewer_qualities` (`patch-presets-preset_id.config.livestream_viewer_qualities`; array of integer, optional, nullable) — Livestream viewer quality levels.
    - minimum: `0` · default: `[]`
  - `max_screenshare_count` (`patch-presets-preset_id.config.max_screenshare_count`; number, optional) — Maximum number of screen shares that can be active at a given time
  - `max_video_streams` (`patch-presets-preset_id.config.max_video_streams`; object, optional) — Maximum number of streams that are visible on a device
    - `desktop` (`patch-presets-preset_id.config.max_video_streams.desktop`; number, optional) — Maximum number of video streams visible on desktop devices
    - `mobile` (`patch-presets-preset_id.config.max_video_streams.mobile`; number, optional) — Maximum number of streams visible on mobile devices
  - `media` (`patch-presets-preset_id.config.media`; object, optional) — Media configuration options. eg: Video quality
    - `audio` (`patch-presets-preset_id.config.media.audio`; object, optional) — Control options for Audio quality.
      - `enable_high_bitrate` (`patch-presets-preset_id.config.media.audio.enable_high_bitrate`; boolean, optional) — Enable High Quality Audio for your meetings
      - `enable_stereo` (`patch-presets-preset_id.config.media.audio.enable_stereo`; boolean, optional) — Enable Stereo for your meetings
    - `screenshare` (`patch-presets-preset_id.config.media.screenshare`; object, optional) — Configuration options for participant screen shares
      - `frame_rate` (`patch-presets-preset_id.config.media.screenshare.frame_rate`; number, optional) — Frame rate of screen share
      - `quality` (`patch-presets-preset_id.config.media.screenshare.quality`; string, optional) — Quality of screen share
        - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
    - `video` (`patch-presets-preset_id.config.media.video`; object, optional) — Configuration options for participant videos
      - `frame_rate` (`patch-presets-preset_id.config.media.video.frame_rate`; number, optional) — Frame rate of participants' video
        - maximum: `30`
      - `quality` (`patch-presets-preset_id.config.media.video.quality`; string, optional) — Video quality of participants
        - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
      - `simulcast` (`patch-presets-preset_id.config.media.video.simulcast`; boolean, optional) — Enable simulcast for participant videos.
  - `view_type` (`patch-presets-preset_id.config.view_type`; string, optional) — Type of the meeting
    - one of `"GROUP_CALL"`, `"WEBINAR"`, `"AUDIO_ROOM"`, `"LIVESTREAM"`
- `name` (`patch-presets-preset_id.name`; string, optional) — Name of the preset
- `permissions` (`patch-presets-preset_id.permissions`; object, optional)
  - `accept_stage_requests` (`patch-presets-preset_id.permissions.accept_stage_requests`; boolean, optional)
  - `accept_waiting_requests` (`patch-presets-preset_id.permissions.accept_waiting_requests`; boolean, optional) — Whether this participant can accept waiting requests
  - `can_accept_production_requests` (`patch-presets-preset_id.permissions.can_accept_production_requests`; boolean, optional)
  - `can_change_participant_permissions` (`patch-presets-preset_id.permissions.can_change_participant_permissions`; boolean, optional)
  - `can_edit_display_name` (`patch-presets-preset_id.permissions.can_edit_display_name`; boolean, optional)
  - `can_edit_meeting_title` (`patch-presets-preset_id.permissions.can_edit_meeting_title`; boolean, optional) — Allows renaming the meeting for the current session
  - `can_livestream` (`patch-presets-preset_id.permissions.can_livestream`; boolean, optional)
  - `can_record` (`patch-presets-preset_id.permissions.can_record`; boolean, optional)
  - `can_spotlight` (`patch-presets-preset_id.permissions.can_spotlight`; boolean, optional)
  - `chat` (`patch-presets-preset_id.permissions.chat`; object, optional)
    - `private` (`patch-presets-preset_id.permissions.chat.private`; object, optional)
      - `can_receive` (`patch-presets-preset_id.permissions.chat.private.can_receive`; boolean, optional)
      - `can_send` (`patch-presets-preset_id.permissions.chat.private.can_send`; boolean, optional)
      - `files` (`patch-presets-preset_id.permissions.chat.private.files`; boolean, optional)
      - `text` (`patch-presets-preset_id.permissions.chat.private.text`; boolean, optional)
    - `public` (`patch-presets-preset_id.permissions.chat.public`; object, optional)
      - `can_send` (`patch-presets-preset_id.permissions.chat.public.can_send`; boolean, optional) — Can send messages in general
      - `files` (`patch-presets-preset_id.permissions.chat.public.files`; boolean, optional) — Can send file messages
      - `text` (`patch-presets-preset_id.permissions.chat.public.text`; boolean, optional) — Can send text messages
  - `connected_meetings` (`patch-presets-preset_id.permissions.connected_meetings`; object, optional)
    - `can_alter_connected_meetings` (`patch-presets-preset_id.permissions.connected_meetings.can_alter_connected_meetings`; boolean, optional)
    - `can_switch_connected_meetings` (`patch-presets-preset_id.permissions.connected_meetings.can_switch_connected_meetings`; boolean, optional)
    - `can_switch_to_parent_meeting` (`patch-presets-preset_id.permissions.connected_meetings.can_switch_to_parent_meeting`; boolean, optional)
  - `disable_participant_audio` (`patch-presets-preset_id.permissions.disable_participant_audio`; boolean, optional)
  - `disable_participant_screensharing` (`patch-presets-preset_id.permissions.disable_participant_screensharing`; boolean, optional)
  - `disable_participant_video` (`patch-presets-preset_id.permissions.disable_participant_video`; boolean, optional)
  - `hidden_participant` (`patch-presets-preset_id.permissions.hidden_participant`; boolean, optional) — Whether this participant is visible to others or not
  - `is_recorder` (`patch-presets-preset_id.permissions.is_recorder`; boolean, optional)
  - `kick_participant` (`patch-presets-preset_id.permissions.kick_participant`; boolean, optional)
  - `media` (`patch-presets-preset_id.permissions.media`; object, optional) — Media permissions
    - `audio` (`patch-presets-preset_id.permissions.media.audio`; object, optional) — Audio permissions
      - `can_produce` (`patch-presets-preset_id.permissions.media.audio.can_produce`; string, optional) — Can produce audio
        - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `screenshare` (`patch-presets-preset_id.permissions.media.screenshare`; object, optional) — Screenshare permissions
      - `can_produce` (`patch-presets-preset_id.permissions.media.screenshare.can_produce`; string, optional) — Can produce screen share video
        - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `video` (`patch-presets-preset_id.permissions.media.video`; object, optional) — Video permissions
      - `can_produce` (`patch-presets-preset_id.permissions.media.video.can_produce`; string, optional) — Can produce video
        - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
  - `pin_participant` (`patch-presets-preset_id.permissions.pin_participant`; boolean, optional)
  - `plugins` (`patch-presets-preset_id.permissions.plugins`; object, optional) — Plugin permissions
    - `can_close` (`patch-presets-preset_id.permissions.plugins.can_close`; boolean, optional) — Can close plugins that are already open
    - `can_edit_config` (`patch-presets-preset_id.permissions.plugins.can_edit_config`; boolean, optional) — Can edit plugin config
    - `can_start` (`patch-presets-preset_id.permissions.plugins.can_start`; boolean, optional) — Can start plugins
    - `config` (`patch-presets-preset_id.permissions.plugins.config`; map of object, optional) — Plugin configuration keyed by plugin UUID.
  - `polls` (`patch-presets-preset_id.permissions.polls`; object, optional) — Poll permissions
    - `can_create` (`patch-presets-preset_id.permissions.polls.can_create`; boolean, optional) — Can create polls
    - `can_view` (`patch-presets-preset_id.permissions.polls.can_view`; boolean, optional) — Can view polls
    - `can_vote` (`patch-presets-preset_id.permissions.polls.can_vote`; boolean, optional) — Can vote on polls
  - `recorder_type` (`patch-presets-preset_id.permissions.recorder_type`; string, optional) — Type of the recording peer
    - one of `"RECORDER"`, `"LIVESTREAMER"`, `"NONE"`
  - `show_participant_list` (`patch-presets-preset_id.permissions.show_participant_list`; boolean, optional)
  - `stage_access` (`patch-presets-preset_id.permissions.stage_access`; string, optional)
    - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
  - `stage_enabled` (`patch-presets-preset_id.permissions.stage_enabled`; boolean, optional)
  - `transcription_enabled` (`patch-presets-preset_id.permissions.transcription_enabled`; boolean, optional)
  - `waiting_room_type` (`patch-presets-preset_id.permissions.waiting_room_type`; string, optional) — Waiting room type
    - one of `"SKIP"`, `"ON_PRIVILEGED_USER_ENTRY"`, `"SKIP_ON_ACCEPT"`
- `ui` (`patch-presets-preset_id.ui`; object, optional)
  - `design_tokens` (`patch-presets-preset_id.ui.design_tokens`; object, optional)
    - `border_radius` (`patch-presets-preset_id.ui.design_tokens.border_radius`; string, optional)
      - one of `"sharp"`, `"rounded"`, `"extra-rounded"`, `"circular"`
    - `border_width` (`patch-presets-preset_id.ui.design_tokens.border_width`; string, optional)
      - one of `"none"`, `"thin"`, `"fat"`
    - `colors` (`patch-presets-preset_id.ui.design_tokens.colors`; object, optional)
      - `background` (`patch-presets-preset_id.ui.design_tokens.colors.background`; object, optional)
        - `600` (`patch-presets-preset_id.ui.design_tokens.colors.background.600`; string, optional)
        - `700` (`patch-presets-preset_id.ui.design_tokens.colors.background.700`; string, optional)
        - `800` (`patch-presets-preset_id.ui.design_tokens.colors.background.800`; string, optional)
        - `900` (`patch-presets-preset_id.ui.design_tokens.colors.background.900`; string, optional)
        - `1000` (`patch-presets-preset_id.ui.design_tokens.colors.background.1000`; string, optional)
      - `brand` (`patch-presets-preset_id.ui.design_tokens.colors.brand`; object, optional)
        - `300` (`patch-presets-preset_id.ui.design_tokens.colors.brand.300`; string, optional)
        - `400` (`patch-presets-preset_id.ui.design_tokens.colors.brand.400`; string, optional)
        - `500` (`patch-presets-preset_id.ui.design_tokens.colors.brand.500`; string, optional)
        - `600` (`patch-presets-preset_id.ui.design_tokens.colors.brand.600`; string, optional)
        - `700` (`patch-presets-preset_id.ui.design_tokens.colors.brand.700`; string, optional)
      - `danger` (`patch-presets-preset_id.ui.design_tokens.colors.danger`; string, optional)
      - `success` (`patch-presets-preset_id.ui.design_tokens.colors.success`; string, optional)
      - `text` (`patch-presets-preset_id.ui.design_tokens.colors.text`; string, optional)
      - `text_on_brand` (`patch-presets-preset_id.ui.design_tokens.colors.text_on_brand`; string, optional)
      - `video_bg` (`patch-presets-preset_id.ui.design_tokens.colors.video_bg`; string, optional)
      - `warning` (`patch-presets-preset_id.ui.design_tokens.colors.warning`; string, optional)
    - `font_family` (`patch-presets-preset_id.ui.design_tokens.font_family`; string, optional)
    - `google_font` (`patch-presets-preset_id.ui.design_tokens.google_font`; string, optional)
    - `logo` (`patch-presets-preset_id.ui.design_tokens.logo`; string, optional)
      - format: `uri`
    - `spacing_base` (`patch-presets-preset_id.ui.design_tokens.spacing_base`; number, optional)
      - minimum: `1`
    - `theme` (`patch-presets-preset_id.ui.design_tokens.theme`; string, optional)
      - one of `"darkest"`, `"dark"`, `"light"`

## Example request

```json
{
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
        "simulcast": true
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
}
```

## Code samples

### cf CLI

```cf
cf realtime kit presets edit <preset-id> \
    --app-id <app-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/presets/$PRESET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const preset = await client.realtimeKit.presets.update('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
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
preset = client.realtime_kit.presets.update(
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
  preset, err := client.RealtimeKit.Presets.Update(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.PresetUpdateParams{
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

- `data` (`patch-presets-preset_id.response.200.data`; object, required)
  - `created_at` (`patch-presets-preset_id.response.200.data.created_at`; string, required) — Timestamp this preset was created at
    - format: `date-time`
  - `id` (`patch-presets-preset_id.response.200.data.id`; string, required) — ID of the preset
    - format: `uuid`
  - `updated_at` (`patch-presets-preset_id.response.200.data.updated_at`; string, required) — Timestamp this preset was last updated
    - format: `date-time`
  - `config` (`patch-presets-preset_id.response.200.data.config`; object, required)
    - `max_screenshare_count` (`patch-presets-preset_id.response.200.data.config.max_screenshare_count`; number, required) — Maximum number of screen shares that can be active at a given time
    - `max_video_streams` (`patch-presets-preset_id.response.200.data.config.max_video_streams`; object, required) — Maximum number of streams that are visible on a device
      - `desktop` (`patch-presets-preset_id.response.200.data.config.max_video_streams.desktop`; number, required) — Maximum number of video streams visible on desktop devices
      - `mobile` (`patch-presets-preset_id.response.200.data.config.max_video_streams.mobile`; number, required) — Maximum number of streams visible on mobile devices
    - `media` (`patch-presets-preset_id.response.200.data.config.media`; object, required) — Media configuration options. eg: Video quality
      - `screenshare` (`patch-presets-preset_id.response.200.data.config.media.screenshare`; object, required) — Configuration options for participant screen shares
        - `frame_rate` (`patch-presets-preset_id.response.200.data.config.media.screenshare.frame_rate`; number, required) — Frame rate of screen share
        - `quality` (`patch-presets-preset_id.response.200.data.config.media.screenshare.quality`; string, required) — Quality of screen share
          - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
      - `video` (`patch-presets-preset_id.response.200.data.config.media.video`; object, required) — Configuration options for participant videos
        - `frame_rate` (`patch-presets-preset_id.response.200.data.config.media.video.frame_rate`; number, required) — Frame rate of participants' video
          - maximum: `30`
        - `quality` (`patch-presets-preset_id.response.200.data.config.media.video.quality`; string, required) — Video quality of participants
          - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
        - `simulcast` (`patch-presets-preset_id.response.200.data.config.media.video.simulcast`; boolean, optional) — Enable simulcast for participant videos.
          - default: `false`
      - `audio` (`patch-presets-preset_id.response.200.data.config.media.audio`; object, optional) — Control options for Audio quality.
        - `enable_high_bitrate` (`patch-presets-preset_id.response.200.data.config.media.audio.enable_high_bitrate`; boolean, optional) — Enable High Quality Audio for your meetings
        - `enable_stereo` (`patch-presets-preset_id.response.200.data.config.media.audio.enable_stereo`; boolean, optional) — Enable Stereo for your meetings
    - `view_type` (`patch-presets-preset_id.response.200.data.config.view_type`; string, required) — Type of the meeting
      - one of `"GROUP_CALL"`, `"WEBINAR"`, `"AUDIO_ROOM"`, `"LIVESTREAM"`
    - `livestream_viewer_qualities` (`patch-presets-preset_id.response.200.data.config.livestream_viewer_qualities`; array of integer, optional, nullable) — Livestream viewer quality levels.
      - minimum: `0` · default: `[]`
  - `name` (`patch-presets-preset_id.response.200.data.name`; string, required) — Name of the preset
  - `permissions` (`patch-presets-preset_id.response.200.data.permissions`; object, required)
    - `accept_waiting_requests` (`patch-presets-preset_id.response.200.data.permissions.accept_waiting_requests`; boolean, required) — Whether this participant can accept waiting requests
    - `can_accept_production_requests` (`patch-presets-preset_id.response.200.data.permissions.can_accept_production_requests`; boolean, required)
    - `can_change_participant_permissions` (`patch-presets-preset_id.response.200.data.permissions.can_change_participant_permissions`; boolean, required)
    - `can_edit_display_name` (`patch-presets-preset_id.response.200.data.permissions.can_edit_display_name`; boolean, required)
    - `can_livestream` (`patch-presets-preset_id.response.200.data.permissions.can_livestream`; boolean, required)
    - `can_record` (`patch-presets-preset_id.response.200.data.permissions.can_record`; boolean, required)
    - `can_spotlight` (`patch-presets-preset_id.response.200.data.permissions.can_spotlight`; boolean, required)
    - `chat` (`patch-presets-preset_id.response.200.data.permissions.chat`; object, required)
      - `private` (`patch-presets-preset_id.response.200.data.permissions.chat.private`; object, required)
        - `can_receive` (`patch-presets-preset_id.response.200.data.permissions.chat.private.can_receive`; boolean, required)
        - `can_send` (`patch-presets-preset_id.response.200.data.permissions.chat.private.can_send`; boolean, required)
        - `files` (`patch-presets-preset_id.response.200.data.permissions.chat.private.files`; boolean, required)
        - `text` (`patch-presets-preset_id.response.200.data.permissions.chat.private.text`; boolean, required)
      - `public` (`patch-presets-preset_id.response.200.data.permissions.chat.public`; object, required)
        - `can_send` (`patch-presets-preset_id.response.200.data.permissions.chat.public.can_send`; boolean, required) — Can send messages in general
        - `files` (`patch-presets-preset_id.response.200.data.permissions.chat.public.files`; boolean, required) — Can send file messages
        - `text` (`patch-presets-preset_id.response.200.data.permissions.chat.public.text`; boolean, required) — Can send text messages
    - `connected_meetings` (`patch-presets-preset_id.response.200.data.permissions.connected_meetings`; object, required)
      - `can_alter_connected_meetings` (`patch-presets-preset_id.response.200.data.permissions.connected_meetings.can_alter_connected_meetings`; boolean, required)
      - `can_switch_connected_meetings` (`patch-presets-preset_id.response.200.data.permissions.connected_meetings.can_switch_connected_meetings`; boolean, required)
      - `can_switch_to_parent_meeting` (`patch-presets-preset_id.response.200.data.permissions.connected_meetings.can_switch_to_parent_meeting`; boolean, required)
    - `disable_participant_audio` (`patch-presets-preset_id.response.200.data.permissions.disable_participant_audio`; boolean, required)
    - `disable_participant_screensharing` (`patch-presets-preset_id.response.200.data.permissions.disable_participant_screensharing`; boolean, required)
    - `disable_participant_video` (`patch-presets-preset_id.response.200.data.permissions.disable_participant_video`; boolean, required)
    - `hidden_participant` (`patch-presets-preset_id.response.200.data.permissions.hidden_participant`; boolean, required) — Whether this participant is visible to others or not
    - `kick_participant` (`patch-presets-preset_id.response.200.data.permissions.kick_participant`; boolean, required)
    - `media` (`patch-presets-preset_id.response.200.data.permissions.media`; object, required) — Media permissions
      - `audio` (`patch-presets-preset_id.response.200.data.permissions.media.audio`; object, required) — Audio permissions
        - `can_produce` (`patch-presets-preset_id.response.200.data.permissions.media.audio.can_produce`; string, required) — Can produce audio
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
      - `screenshare` (`patch-presets-preset_id.response.200.data.permissions.media.screenshare`; object, required) — Screenshare permissions
        - `can_produce` (`patch-presets-preset_id.response.200.data.permissions.media.screenshare.can_produce`; string, required) — Can produce screen share video
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
      - `video` (`patch-presets-preset_id.response.200.data.permissions.media.video`; object, required) — Video permissions
        - `can_produce` (`patch-presets-preset_id.response.200.data.permissions.media.video.can_produce`; string, required) — Can produce video
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `pin_participant` (`patch-presets-preset_id.response.200.data.permissions.pin_participant`; boolean, required)
    - `plugins` (`patch-presets-preset_id.response.200.data.permissions.plugins`; object, required) — Plugin permissions
      - `can_close` (`patch-presets-preset_id.response.200.data.permissions.plugins.can_close`; boolean, required) — Can close plugins that are already open
      - `can_edit_config` (`patch-presets-preset_id.response.200.data.permissions.plugins.can_edit_config`; boolean, required) — Can edit plugin config
      - `can_start` (`patch-presets-preset_id.response.200.data.permissions.plugins.can_start`; boolean, required) — Can start plugins
      - `config` (`patch-presets-preset_id.response.200.data.permissions.plugins.config`; map of object, required) — Plugin configuration keyed by plugin UUID.
    - `polls` (`patch-presets-preset_id.response.200.data.permissions.polls`; object, required) — Poll permissions
      - `can_create` (`patch-presets-preset_id.response.200.data.permissions.polls.can_create`; boolean, required) — Can create polls
      - `can_view` (`patch-presets-preset_id.response.200.data.permissions.polls.can_view`; boolean, required) — Can view polls
      - `can_vote` (`patch-presets-preset_id.response.200.data.permissions.polls.can_vote`; boolean, required) — Can vote on polls
    - `recorder_type` (`patch-presets-preset_id.response.200.data.permissions.recorder_type`; string, required) — Type of the recording peer
      - one of `"RECORDER"`, `"LIVESTREAMER"`, `"NONE"`
    - `show_participant_list` (`patch-presets-preset_id.response.200.data.permissions.show_participant_list`; boolean, required)
    - `waiting_room_type` (`patch-presets-preset_id.response.200.data.permissions.waiting_room_type`; string, required) — Waiting room type
      - one of `"SKIP"`, `"ON_PRIVILEGED_USER_ENTRY"`, `"SKIP_ON_ACCEPT"`
    - `accept_stage_requests` (`patch-presets-preset_id.response.200.data.permissions.accept_stage_requests`; boolean, optional)
    - `can_edit_meeting_title` (`patch-presets-preset_id.response.200.data.permissions.can_edit_meeting_title`; boolean, optional) — Allows renaming the meeting for the current session
    - `is_recorder` (`patch-presets-preset_id.response.200.data.permissions.is_recorder`; boolean, optional)
    - `stage_access` (`patch-presets-preset_id.response.200.data.permissions.stage_access`; string, optional)
      - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `stage_enabled` (`patch-presets-preset_id.response.200.data.permissions.stage_enabled`; boolean, optional)
    - `transcription_enabled` (`patch-presets-preset_id.response.200.data.permissions.transcription_enabled`; boolean, optional)
  - `ui` (`patch-presets-preset_id.response.200.data.ui`; object, required)
    - `design_tokens` (`patch-presets-preset_id.response.200.data.ui.design_tokens`; object, required)
      - `border_radius` (`patch-presets-preset_id.response.200.data.ui.design_tokens.border_radius`; string, required)
        - one of `"sharp"`, `"rounded"`, `"extra-rounded"`, `"circular"`
      - `border_width` (`patch-presets-preset_id.response.200.data.ui.design_tokens.border_width`; string, required)
        - one of `"none"`, `"thin"`, `"fat"`
      - `colors` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors`; object, required)
        - `background` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.background`; object, required)
          - `600` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.background.600`; string, required)
          - `700` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.background.700`; string, required)
          - `800` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.background.800`; string, required)
          - `900` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.background.900`; string, required)
          - `1000` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.background.1000`; string, required)
        - `brand` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.brand`; object, required)
          - `300` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.300`; string, required)
          - `400` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.400`; string, required)
          - `500` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.500`; string, required)
          - `600` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.600`; string, required)
          - `700` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.700`; string, required)
        - `danger` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.danger`; string, required)
        - `success` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.success`; string, required)
        - `text` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.text`; string, required)
        - `text_on_brand` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.text_on_brand`; string, required)
        - `video_bg` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.video_bg`; string, required)
        - `warning` (`patch-presets-preset_id.response.200.data.ui.design_tokens.colors.warning`; string, required)
      - `spacing_base` (`patch-presets-preset_id.response.200.data.ui.design_tokens.spacing_base`; number, required)
        - minimum: `1`
      - `theme` (`patch-presets-preset_id.response.200.data.ui.design_tokens.theme`; string, required)
        - one of `"darkest"`, `"dark"`, `"light"`
      - `font_family` (`patch-presets-preset_id.response.200.data.ui.design_tokens.font_family`; string, optional)
      - `google_font` (`patch-presets-preset_id.response.200.data.ui.design_tokens.google_font`; string, optional)
      - `logo` (`patch-presets-preset_id.response.200.data.ui.design_tokens.logo`; string, optional)
        - format: `uri`
- `success` (`patch-presets-preset_id.response.200.success`; boolean, required) — Success status of the operation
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

- `error` (`patch-presets-preset_id.response.4XX.error`; object, required)
  - `code` (`patch-presets-preset_id.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`patch-presets-preset_id.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`patch-presets-preset_id.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`patch-presets-preset_id.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`patch-presets-preset_id.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`patch-presets-preset_id.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`patch-presets-preset_id.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`patch-presets-preset_id.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`patch-presets-preset_id.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/presets/methods/edit/index.md
