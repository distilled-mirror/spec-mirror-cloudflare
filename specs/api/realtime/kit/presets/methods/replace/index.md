---
title: "Replace a preset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace a preset

Path: API Reference › Realtime › Kit › Presets

`PUT /accounts/{account_id}/realtime/kit/{app_id}/presets/{preset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/presets/{preset_id}`

Replace all details for the preset using the provided preset ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`put-presets-preset_id.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`put-presets-preset_id.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `preset_id` (`put-presets-preset_id.path.preset_id`; string, required) — ID of the preset to replace
  - format: `uuid`

## Request body

_Required._

- `config` (`put-presets-preset_id.config`; object, required)
  - `max_screenshare_count` (`put-presets-preset_id.config.max_screenshare_count`; number, required) — Maximum number of screen shares that can be active at a given time
  - `max_video_streams` (`put-presets-preset_id.config.max_video_streams`; object, required) — Maximum number of streams that are visible on a device
    - `desktop` (`put-presets-preset_id.config.max_video_streams.desktop`; number, required) — Maximum number of video streams visible on desktop devices
    - `mobile` (`put-presets-preset_id.config.max_video_streams.mobile`; number, required) — Maximum number of streams visible on mobile devices
  - `media` (`put-presets-preset_id.config.media`; object, required) — Media configuration options. eg: Video quality
    - `screenshare` (`put-presets-preset_id.config.media.screenshare`; object, required) — Configuration options for participant screen shares
      - `frame_rate` (`put-presets-preset_id.config.media.screenshare.frame_rate`; number, required) — Frame rate of screen share
      - `quality` (`put-presets-preset_id.config.media.screenshare.quality`; string, required) — Quality of screen share
        - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
    - `video` (`put-presets-preset_id.config.media.video`; object, required) — Configuration options for participant videos
      - `frame_rate` (`put-presets-preset_id.config.media.video.frame_rate`; number, required) — Frame rate of participants' video
        - maximum: `30`
      - `quality` (`put-presets-preset_id.config.media.video.quality`; string, required) — Video quality of participants
        - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
      - `simulcast` (`put-presets-preset_id.config.media.video.simulcast`; boolean, optional) — Enable simulcast for participant videos.
        - default: `false`
    - `audio` (`put-presets-preset_id.config.media.audio`; object, optional) — Control options for Audio quality.
      - `enable_high_bitrate` (`put-presets-preset_id.config.media.audio.enable_high_bitrate`; boolean, optional) — Enable High Quality Audio for your meetings
      - `enable_stereo` (`put-presets-preset_id.config.media.audio.enable_stereo`; boolean, optional) — Enable Stereo for your meetings
  - `view_type` (`put-presets-preset_id.config.view_type`; string, required) — Type of the meeting
    - one of `"GROUP_CALL"`, `"WEBINAR"`, `"AUDIO_ROOM"`, `"LIVESTREAM"`
  - `livestream_viewer_qualities` (`put-presets-preset_id.config.livestream_viewer_qualities`; array of integer, optional, nullable) — Livestream viewer quality levels.
    - minimum: `0` · default: `[]`
- `name` (`put-presets-preset_id.name`; string, required) — Name of the preset
- `permissions` (`put-presets-preset_id.permissions`; object, required)
  - `accept_waiting_requests` (`put-presets-preset_id.permissions.accept_waiting_requests`; boolean, required) — Whether this participant can accept waiting requests
  - `can_accept_production_requests` (`put-presets-preset_id.permissions.can_accept_production_requests`; boolean, required)
  - `can_change_participant_permissions` (`put-presets-preset_id.permissions.can_change_participant_permissions`; boolean, required)
  - `can_edit_display_name` (`put-presets-preset_id.permissions.can_edit_display_name`; boolean, required)
  - `can_livestream` (`put-presets-preset_id.permissions.can_livestream`; boolean, required)
  - `can_record` (`put-presets-preset_id.permissions.can_record`; boolean, required)
  - `can_spotlight` (`put-presets-preset_id.permissions.can_spotlight`; boolean, required)
  - `chat` (`put-presets-preset_id.permissions.chat`; object, required)
    - `private` (`put-presets-preset_id.permissions.chat.private`; object, required)
      - `can_receive` (`put-presets-preset_id.permissions.chat.private.can_receive`; boolean, required)
      - `can_send` (`put-presets-preset_id.permissions.chat.private.can_send`; boolean, required)
      - `files` (`put-presets-preset_id.permissions.chat.private.files`; boolean, required)
      - `text` (`put-presets-preset_id.permissions.chat.private.text`; boolean, required)
    - `public` (`put-presets-preset_id.permissions.chat.public`; object, required)
      - `can_send` (`put-presets-preset_id.permissions.chat.public.can_send`; boolean, required) — Can send messages in general
      - `files` (`put-presets-preset_id.permissions.chat.public.files`; boolean, required) — Can send file messages
      - `text` (`put-presets-preset_id.permissions.chat.public.text`; boolean, required) — Can send text messages
  - `connected_meetings` (`put-presets-preset_id.permissions.connected_meetings`; object, required)
    - `can_alter_connected_meetings` (`put-presets-preset_id.permissions.connected_meetings.can_alter_connected_meetings`; boolean, required)
    - `can_switch_connected_meetings` (`put-presets-preset_id.permissions.connected_meetings.can_switch_connected_meetings`; boolean, required)
    - `can_switch_to_parent_meeting` (`put-presets-preset_id.permissions.connected_meetings.can_switch_to_parent_meeting`; boolean, required)
  - `disable_participant_audio` (`put-presets-preset_id.permissions.disable_participant_audio`; boolean, required)
  - `disable_participant_screensharing` (`put-presets-preset_id.permissions.disable_participant_screensharing`; boolean, required)
  - `disable_participant_video` (`put-presets-preset_id.permissions.disable_participant_video`; boolean, required)
  - `hidden_participant` (`put-presets-preset_id.permissions.hidden_participant`; boolean, required) — Whether this participant is visible to others or not
  - `kick_participant` (`put-presets-preset_id.permissions.kick_participant`; boolean, required)
  - `media` (`put-presets-preset_id.permissions.media`; object, required) — Media permissions
    - `audio` (`put-presets-preset_id.permissions.media.audio`; object, required) — Audio permissions
      - `can_produce` (`put-presets-preset_id.permissions.media.audio.can_produce`; string, required) — Can produce audio
        - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `screenshare` (`put-presets-preset_id.permissions.media.screenshare`; object, required) — Screenshare permissions
      - `can_produce` (`put-presets-preset_id.permissions.media.screenshare.can_produce`; string, required) — Can produce screen share video
        - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `video` (`put-presets-preset_id.permissions.media.video`; object, required) — Video permissions
      - `can_produce` (`put-presets-preset_id.permissions.media.video.can_produce`; string, required) — Can produce video
        - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
  - `pin_participant` (`put-presets-preset_id.permissions.pin_participant`; boolean, required)
  - `plugins` (`put-presets-preset_id.permissions.plugins`; object, required) — Plugin permissions
    - `can_close` (`put-presets-preset_id.permissions.plugins.can_close`; boolean, required) — Can close plugins that are already open
    - `can_edit_config` (`put-presets-preset_id.permissions.plugins.can_edit_config`; boolean, required) — Can edit plugin config
    - `can_start` (`put-presets-preset_id.permissions.plugins.can_start`; boolean, required) — Can start plugins
    - `config` (`put-presets-preset_id.permissions.plugins.config`; map of object, required) — Plugin configuration keyed by plugin UUID.
  - `polls` (`put-presets-preset_id.permissions.polls`; object, required) — Poll permissions
    - `can_create` (`put-presets-preset_id.permissions.polls.can_create`; boolean, required) — Can create polls
    - `can_view` (`put-presets-preset_id.permissions.polls.can_view`; boolean, required) — Can view polls
    - `can_vote` (`put-presets-preset_id.permissions.polls.can_vote`; boolean, required) — Can vote on polls
  - `recorder_type` (`put-presets-preset_id.permissions.recorder_type`; string, required) — Type of the recording peer
    - one of `"RECORDER"`, `"LIVESTREAMER"`, `"NONE"`
  - `show_participant_list` (`put-presets-preset_id.permissions.show_participant_list`; boolean, required)
  - `waiting_room_type` (`put-presets-preset_id.permissions.waiting_room_type`; string, required) — Waiting room type
    - one of `"SKIP"`, `"ON_PRIVILEGED_USER_ENTRY"`, `"SKIP_ON_ACCEPT"`
  - `accept_stage_requests` (`put-presets-preset_id.permissions.accept_stage_requests`; boolean, optional)
  - `can_edit_meeting_title` (`put-presets-preset_id.permissions.can_edit_meeting_title`; boolean, optional) — Allows renaming the meeting for the current session
  - `is_recorder` (`put-presets-preset_id.permissions.is_recorder`; boolean, optional)
  - `stage_access` (`put-presets-preset_id.permissions.stage_access`; string, optional)
    - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
  - `stage_enabled` (`put-presets-preset_id.permissions.stage_enabled`; boolean, optional)
  - `transcription_enabled` (`put-presets-preset_id.permissions.transcription_enabled`; boolean, optional)
- `ui` (`put-presets-preset_id.ui`; object, required)
  - `design_tokens` (`put-presets-preset_id.ui.design_tokens`; object, required)
    - `border_radius` (`put-presets-preset_id.ui.design_tokens.border_radius`; string, required)
      - one of `"sharp"`, `"rounded"`, `"extra-rounded"`, `"circular"`
    - `border_width` (`put-presets-preset_id.ui.design_tokens.border_width`; string, required)
      - one of `"none"`, `"thin"`, `"fat"`
    - `colors` (`put-presets-preset_id.ui.design_tokens.colors`; object, required)
      - `background` (`put-presets-preset_id.ui.design_tokens.colors.background`; object, required)
        - `600` (`put-presets-preset_id.ui.design_tokens.colors.background.600`; string, required)
        - `700` (`put-presets-preset_id.ui.design_tokens.colors.background.700`; string, required)
        - `800` (`put-presets-preset_id.ui.design_tokens.colors.background.800`; string, required)
        - `900` (`put-presets-preset_id.ui.design_tokens.colors.background.900`; string, required)
        - `1000` (`put-presets-preset_id.ui.design_tokens.colors.background.1000`; string, required)
      - `brand` (`put-presets-preset_id.ui.design_tokens.colors.brand`; object, required)
        - `300` (`put-presets-preset_id.ui.design_tokens.colors.brand.300`; string, required)
        - `400` (`put-presets-preset_id.ui.design_tokens.colors.brand.400`; string, required)
        - `500` (`put-presets-preset_id.ui.design_tokens.colors.brand.500`; string, required)
        - `600` (`put-presets-preset_id.ui.design_tokens.colors.brand.600`; string, required)
        - `700` (`put-presets-preset_id.ui.design_tokens.colors.brand.700`; string, required)
      - `danger` (`put-presets-preset_id.ui.design_tokens.colors.danger`; string, required)
      - `success` (`put-presets-preset_id.ui.design_tokens.colors.success`; string, required)
      - `text` (`put-presets-preset_id.ui.design_tokens.colors.text`; string, required)
      - `text_on_brand` (`put-presets-preset_id.ui.design_tokens.colors.text_on_brand`; string, required)
      - `video_bg` (`put-presets-preset_id.ui.design_tokens.colors.video_bg`; string, required)
      - `warning` (`put-presets-preset_id.ui.design_tokens.colors.warning`; string, required)
    - `spacing_base` (`put-presets-preset_id.ui.design_tokens.spacing_base`; number, required)
      - minimum: `1`
    - `theme` (`put-presets-preset_id.ui.design_tokens.theme`; string, required)
      - one of `"darkest"`, `"dark"`, `"light"`
    - `font_family` (`put-presets-preset_id.ui.design_tokens.font_family`; string, optional)
    - `google_font` (`put-presets-preset_id.ui.design_tokens.google_font`; string, optional)
    - `logo` (`put-presets-preset_id.ui.design_tokens.logo`; string, optional)
      - format: `uri`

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
}
```

## Code samples

### cf CLI

```cf
cf realtime kit presets replace <preset-id> \
    --app-id <app-id> \
    --preset-config-max-screenshare-count <preset-config-max-screenshare-count> \
    --preset-config-max-video-streams-desktop <preset-config-max-video-streams-desktop> \
    --preset-config-max-video-streams-mobile <preset-config-max-video-streams-mobile> \
    --preset-config-media-screenshare-frame-rate <preset-config-media-screenshare-frame-rate> \
    --preset-config-media-screenshare-quality <preset-config-media-screenshare-quality> \
    --preset-config-media-video-frame-rate <preset-config-media-video-frame-rate> \
    --preset-config-media-video-quality <preset-config-media-video-quality> \
    --preset-config-view-type <preset-config-view-type> \
    --name <name> \
    --permissions-accept-waiting-requests \
    --permissions-can-accept-production-requests \
    --permissions-can-change-participant-permissions \
    --permissions-can-edit-display-name \
    --permissions-can-livestream \
    --permissions-can-record \
    --permissions-can-spotlight \
    --permissions-chat-private-can-receive \
    --permissions-chat-private-can-send \
    --permissions-chat-private-files \
    --permissions-chat-private-text \
    --permissions-chat-public-can-send \
    --permissions-chat-public-files \
    --permissions-chat-public-text \
    --permissions-connected-meetings-can-alter-connected-meetings \
    --permissions-connected-meetings-can-switch-connected-meetings \
    --permissions-connected-meetings-can-switch-to-parent-meeting \
    --permissions-disable-participant-audio \
    --permissions-disable-participant-screensharing \
    --permissions-disable-participant-video \
    --permissions-hidden-participant \
    --permissions-kick-participant \
    --permissions-media-audio-can-produce <permissions-media-audio-can-produce> \
    --permissions-media-screenshare-can-produce <permissions-media-screenshare-can-produce> \
    --permissions-media-video-can-produce <permissions-media-video-can-produce> \
    --permissions-pin-participant \
    --permissions-plugins-can-close \
    --permissions-plugins-can-edit-config \
    --permissions-plugins-can-start \
    --permissions-plugins-config <permissions-plugins-config> \
    --permissions-polls-can-create \
    --permissions-polls-can-view \
    --permissions-polls-can-vote \
    --permissions-recorder-type <permissions-recorder-type> \
    --permissions-show-participant-list \
    --permissions-waiting-room-type <permissions-waiting-room-type> \
    --ui-design-tokens-border-radius <ui-design-tokens-border-radius> \
    --ui-design-tokens-border-width <ui-design-tokens-border-width> \
    --ui-design-tokens-colors-danger <ui-design-tokens-colors-danger> \
    --ui-design-tokens-colors-success <ui-design-tokens-colors-success> \
    --ui-design-tokens-colors-text <ui-design-tokens-colors-text> \
    --ui-design-tokens-colors-text-on-brand <ui-design-tokens-colors-text-on-brand> \
    --ui-design-tokens-colors-video-bg <ui-design-tokens-colors-video-bg> \
    --ui-design-tokens-colors-warning <ui-design-tokens-colors-warning> \
    --ui-design-tokens-spacing-base <ui-design-tokens-spacing-base> \
    --ui-design-tokens-theme <ui-design-tokens-theme>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/presets/$PRESET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"config":{"max_screenshare_count":0,"max_video_streams":{"desktop":0,"mobile":0},"media":{"screenshare":{"frame_rate":0,"quality":"hd"},"video":{"frame_rate":0,"quality":"hd"}},"view_type":"GROUP_CALL"},"name":"<name>","permissions":{"accept_waiting_requests":true,"can_accept_production_requests":true,"can_change_participant_permissions":true,"can_edit_display_name":true,"can_livestream":true,"can_record":true,"can_spotlight":true,"chat":{"private":{"can_receive":true,"can_send":true,"files":true,"text":true},"public":{"can_send":true,"files":true,"text":true}},"connected_meetings":{"can_alter_connected_meetings":true,"can_switch_connected_meetings":true,"can_switch_to_parent_meeting":true},"disable_participant_audio":true,"disable_participant_screensharing":true,"disable_participant_video":true,"hidden_participant":true,"kick_participant":true,"media":{"audio":{"can_produce":"ALLOWED"},"screenshare":{"can_produce":"ALLOWED"},"video":{"can_produce":"ALLOWED"}},"pin_participant":true,"plugins":{"can_close":true,"can_edit_config":true,"can_start":true,"config":"<config>"},"polls":{"can_create":true,"can_view":true,"can_vote":true},"recorder_type":"RECORDER","show_participant_list":true,"waiting_room_type":"SKIP"},"ui":{"design_tokens":{"border_radius":"sharp","border_width":"none","colors":{"background":{"600":"<600>","700":"<700>","800":"<800>","900":"<900>","1000":"<1000>"},"brand":{"300":"<300>","400":"<400>","500":"<500>","600":"<600>","700":"<700>"},"danger":"<danger>","success":"<success>","text":"<text>","text_on_brand":"<text_on_brand>","video_bg":"<video_bg>","warning":"<warning>"},"spacing_base":0,"theme":"darkest"}}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.presets.replacePresetByID(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
    config: {
      max_screenshare_count: 0,
      max_video_streams: { desktop: 0, mobile: 0 },
      media: {
        screenshare: { frame_rate: 0, quality: 'hd' },
        video: { frame_rate: 30, quality: 'hd' },
      },
      view_type: 'GROUP_CALL',
    },
    name: 'name',
    permissions: {
      accept_waiting_requests: true,
      can_accept_production_requests: true,
      can_change_participant_permissions: true,
      can_edit_display_name: true,
      can_livestream: true,
      can_record: true,
      can_spotlight: true,
      chat: {
        private: {
          can_receive: true,
          can_send: true,
          files: true,
          text: true,
        },
        public: {
          can_send: true,
          files: true,
          text: true,
        },
      },
      connected_meetings: {
        can_alter_connected_meetings: true,
        can_switch_connected_meetings: true,
        can_switch_to_parent_meeting: true,
      },
      disable_participant_audio: true,
      disable_participant_screensharing: true,
      disable_participant_video: true,
      hidden_participant: true,
      kick_participant: true,
      media: {
        audio: { can_produce: 'ALLOWED' },
        screenshare: { can_produce: 'ALLOWED' },
        video: { can_produce: 'ALLOWED' },
      },
      pin_participant: true,
      plugins: {
        can_close: true,
        can_edit_config: true,
        can_start: true,
        config: { foo: {} },
      },
      polls: {
        can_create: true,
        can_view: true,
        can_vote: true,
      },
      recorder_type: 'RECORDER',
      show_participant_list: true,
      waiting_room_type: 'SKIP',
    },
    ui: {
      design_tokens: {
        border_radius: 'sharp',
        border_width: 'none',
        colors: {
          background: {
            '600': '600',
            '700': '700',
            '800': '800',
            '900': '900',
            '1000': '1000',
          },
          brand: {
            '300': '300',
            '400': '400',
            '500': '500',
            '600': '600',
            '700': '700',
          },
          danger: 'danger',
          success: 'success',
          text: 'text',
          text_on_brand: 'text_on_brand',
          video_bg: 'video_bg',
          warning: 'warning',
        },
        spacing_base: 1,
        theme: 'darkest',
      },
    },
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
response = client.realtime_kit.presets.replace_preset_by_id(
    preset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    config={
        "max_screenshare_count": 0,
        "max_video_streams": {
            "desktop": 0,
            "mobile": 0,
        },
        "media": {
            "screenshare": {
                "frame_rate": 0,
                "quality": "hd",
            },
            "video": {
                "frame_rate": 30,
                "quality": "hd",
            },
        },
        "view_type": "GROUP_CALL",
    },
    name="name",
    permissions={
        "accept_waiting_requests": True,
        "can_accept_production_requests": True,
        "can_change_participant_permissions": True,
        "can_edit_display_name": True,
        "can_livestream": True,
        "can_record": True,
        "can_spotlight": True,
        "chat": {
            "private": {
                "can_receive": True,
                "can_send": True,
                "files": True,
                "text": True,
            },
            "public": {
                "can_send": True,
                "files": True,
                "text": True,
            },
        },
        "connected_meetings": {
            "can_alter_connected_meetings": True,
            "can_switch_connected_meetings": True,
            "can_switch_to_parent_meeting": True,
        },
        "disable_participant_audio": True,
        "disable_participant_screensharing": True,
        "disable_participant_video": True,
        "hidden_participant": True,
        "kick_participant": True,
        "media": {
            "audio": {
                "can_produce": "ALLOWED"
            },
            "screenshare": {
                "can_produce": "ALLOWED"
            },
            "video": {
                "can_produce": "ALLOWED"
            },
        },
        "pin_participant": True,
        "plugins": {
            "can_close": True,
            "can_edit_config": True,
            "can_start": True,
            "config": {
                "foo": {}
            },
        },
        "polls": {
            "can_create": True,
            "can_view": True,
            "can_vote": True,
        },
        "recorder_type": "RECORDER",
        "show_participant_list": True,
        "waiting_room_type": "SKIP",
    },
    ui={
        "design_tokens": {
            "border_radius": "sharp",
            "border_width": "none",
            "colors": {
                "background": {
                    "_600": "600",
                    "_700": "700",
                    "_800": "800",
                    "_900": "900",
                    "_1000": "1000",
                },
                "brand": {
                    "_300": "300",
                    "_400": "400",
                    "_500": "500",
                    "_600": "600",
                    "_700": "700",
                },
                "danger": "danger",
                "success": "success",
                "text": "text",
                "text_on_brand": "text_on_brand",
                "video_bg": "video_bg",
                "warning": "warning",
            },
            "spacing_base": 1,
            "theme": "darkest",
        }
    },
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
  response, err := client.RealtimeKit.Presets.ReplacePresetByID(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.PresetReplacePresetByIDParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Config: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsConfig{
        MaxScreenshareCount: cloudflare.F(0.000000),
        MaxVideoStreams: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsConfigMaxVideoStreams{
          Desktop: cloudflare.F(0.000000),
          Mobile: cloudflare.F(0.000000),
        }),
        Media: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsConfigMedia{
          Screenshare: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsConfigMediaScreenshare{
            FrameRate: cloudflare.F(0.000000),
            Quality: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsConfigMediaScreenshareQualityHD),
          }),
          Video: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsConfigMediaVideo{
            FrameRate: cloudflare.F(30.000000),
            Quality: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsConfigMediaVideoQualityHD),
          }),
        }),
        ViewType: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsConfigViewTypeGroupCall),
      }),
      Name: cloudflare.F("name"),
      Permissions: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissions{
        AcceptWaitingRequests: cloudflare.F(true),
        CanAcceptProductionRequests: cloudflare.F(true),
        CanChangeParticipantPermissions: cloudflare.F(true),
        CanEditDisplayName: cloudflare.F(true),
        CanLivestream: cloudflare.F(true),
        CanRecord: cloudflare.F(true),
        CanSpotlight: cloudflare.F(true),
        Chat: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsChat{
          Private: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsChatPrivate{
            CanReceive: cloudflare.F(true),
            CanSend: cloudflare.F(true),
            Files: cloudflare.F(true),
            Text: cloudflare.F(true),
          }),
          Public: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsChatPublic{
            CanSend: cloudflare.F(true),
            Files: cloudflare.F(true),
            Text: cloudflare.F(true),
          }),
        }),
        ConnectedMeetings: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsConnectedMeetings{
          CanAlterConnectedMeetings: cloudflare.F(true),
          CanSwitchConnectedMeetings: cloudflare.F(true),
          CanSwitchToParentMeeting: cloudflare.F(true),
        }),
        DisableParticipantAudio: cloudflare.F(true),
        DisableParticipantScreensharing: cloudflare.F(true),
        DisableParticipantVideo: cloudflare.F(true),
        HiddenParticipant: cloudflare.F(true),
        KickParticipant: cloudflare.F(true),
        Media: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsMedia{
          Audio: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsMediaAudio{
            CanProduce: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsMediaAudioCanProduceAllowed),
          }),
          Screenshare: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsMediaScreenshare{
            CanProduce: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsMediaScreenshareCanProduceAllowed),
          }),
          Video: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsMediaVideo{
            CanProduce: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsMediaVideoCanProduceAllowed),
          }),
        }),
        PinParticipant: cloudflare.F(true),
        Plugins: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsPlugins{
          CanClose: cloudflare.F(true),
          CanEditConfig: cloudflare.F(true),
          CanStart: cloudflare.F(true),
          Config: cloudflare.F(map[string]realtime_kit.PresetReplacePresetByIDParamsPermissionsPluginsConfig{
          "foo": realtime_kit.PresetReplacePresetByIDParamsPermissionsPluginsConfig{

          },
          }),
        }),
        Polls: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsPolls{
          CanCreate: cloudflare.F(true),
          CanView: cloudflare.F(true),
          CanVote: cloudflare.F(true),
        }),
        RecorderType: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsRecorderTypeRecorder),
        ShowParticipantList: cloudflare.F(true),
        WaitingRoomType: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsPermissionsWaitingRoomTypeSkip),
      }),
      UI: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsUI{
        DesignTokens: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsUIDesignTokens{
          BorderRadius: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsUIDesignTokensBorderRadiusSharp),
          BorderWidth: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsUIDesignTokensBorderWidthNone),
          Colors: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsUIDesignTokensColors{
            Background: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsUIDesignTokensColorsBackground{
              Number600: cloudflare.F("600"),
              Number700: cloudflare.F("700"),
              Number800: cloudflare.F("800"),
              Number900: cloudflare.F("900"),
              Number1000: cloudflare.F("1000"),
            }),
            Brand: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsUIDesignTokensColorsBrand{
              Number300: cloudflare.F("300"),
              Number400: cloudflare.F("400"),
              Number500: cloudflare.F("500"),
              Number600: cloudflare.F("600"),
              Number700: cloudflare.F("700"),
            }),
            Danger: cloudflare.F("danger"),
            Success: cloudflare.F("success"),
            Text: cloudflare.F("text"),
            TextOnBrand: cloudflare.F("text_on_brand"),
            VideoBg: cloudflare.F("video_bg"),
            Warning: cloudflare.F("warning"),
          }),
          SpacingBase: cloudflare.F(1.000000),
          Theme: cloudflare.F(realtime_kit.PresetReplacePresetByIDParamsUIDesignTokensThemeDarkest),
        }),
      }),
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

- `data` (`put-presets-preset_id.response.200.data`; object, required)
  - `created_at` (`put-presets-preset_id.response.200.data.created_at`; string, required) — Timestamp this preset was created at
    - format: `date-time`
  - `id` (`put-presets-preset_id.response.200.data.id`; string, required) — ID of the preset
    - format: `uuid`
  - `updated_at` (`put-presets-preset_id.response.200.data.updated_at`; string, required) — Timestamp this preset was last updated
    - format: `date-time`
  - `config` (`put-presets-preset_id.response.200.data.config`; object, required)
    - `max_screenshare_count` (`put-presets-preset_id.response.200.data.config.max_screenshare_count`; number, required) — Maximum number of screen shares that can be active at a given time
    - `max_video_streams` (`put-presets-preset_id.response.200.data.config.max_video_streams`; object, required) — Maximum number of streams that are visible on a device
      - `desktop` (`put-presets-preset_id.response.200.data.config.max_video_streams.desktop`; number, required) — Maximum number of video streams visible on desktop devices
      - `mobile` (`put-presets-preset_id.response.200.data.config.max_video_streams.mobile`; number, required) — Maximum number of streams visible on mobile devices
    - `media` (`put-presets-preset_id.response.200.data.config.media`; object, required) — Media configuration options. eg: Video quality
      - `screenshare` (`put-presets-preset_id.response.200.data.config.media.screenshare`; object, required) — Configuration options for participant screen shares
        - `frame_rate` (`put-presets-preset_id.response.200.data.config.media.screenshare.frame_rate`; number, required) — Frame rate of screen share
        - `quality` (`put-presets-preset_id.response.200.data.config.media.screenshare.quality`; string, required) — Quality of screen share
          - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
      - `video` (`put-presets-preset_id.response.200.data.config.media.video`; object, required) — Configuration options for participant videos
        - `frame_rate` (`put-presets-preset_id.response.200.data.config.media.video.frame_rate`; number, required) — Frame rate of participants' video
          - maximum: `30`
        - `quality` (`put-presets-preset_id.response.200.data.config.media.video.quality`; string, required) — Video quality of participants
          - one of `"hd"`, `"vga"`, `"qvga"`, `"fhd"`, `"uhd"`
        - `simulcast` (`put-presets-preset_id.response.200.data.config.media.video.simulcast`; boolean, optional) — Enable simulcast for participant videos.
          - default: `false`
      - `audio` (`put-presets-preset_id.response.200.data.config.media.audio`; object, optional) — Control options for Audio quality.
        - `enable_high_bitrate` (`put-presets-preset_id.response.200.data.config.media.audio.enable_high_bitrate`; boolean, optional) — Enable High Quality Audio for your meetings
        - `enable_stereo` (`put-presets-preset_id.response.200.data.config.media.audio.enable_stereo`; boolean, optional) — Enable Stereo for your meetings
    - `view_type` (`put-presets-preset_id.response.200.data.config.view_type`; string, required) — Type of the meeting
      - one of `"GROUP_CALL"`, `"WEBINAR"`, `"AUDIO_ROOM"`, `"LIVESTREAM"`
    - `livestream_viewer_qualities` (`put-presets-preset_id.response.200.data.config.livestream_viewer_qualities`; array of integer, optional, nullable) — Livestream viewer quality levels.
      - minimum: `0` · default: `[]`
  - `name` (`put-presets-preset_id.response.200.data.name`; string, required) — Name of the preset
  - `permissions` (`put-presets-preset_id.response.200.data.permissions`; object, required)
    - `accept_waiting_requests` (`put-presets-preset_id.response.200.data.permissions.accept_waiting_requests`; boolean, required) — Whether this participant can accept waiting requests
    - `can_accept_production_requests` (`put-presets-preset_id.response.200.data.permissions.can_accept_production_requests`; boolean, required)
    - `can_change_participant_permissions` (`put-presets-preset_id.response.200.data.permissions.can_change_participant_permissions`; boolean, required)
    - `can_edit_display_name` (`put-presets-preset_id.response.200.data.permissions.can_edit_display_name`; boolean, required)
    - `can_livestream` (`put-presets-preset_id.response.200.data.permissions.can_livestream`; boolean, required)
    - `can_record` (`put-presets-preset_id.response.200.data.permissions.can_record`; boolean, required)
    - `can_spotlight` (`put-presets-preset_id.response.200.data.permissions.can_spotlight`; boolean, required)
    - `chat` (`put-presets-preset_id.response.200.data.permissions.chat`; object, required)
      - `private` (`put-presets-preset_id.response.200.data.permissions.chat.private`; object, required)
        - `can_receive` (`put-presets-preset_id.response.200.data.permissions.chat.private.can_receive`; boolean, required)
        - `can_send` (`put-presets-preset_id.response.200.data.permissions.chat.private.can_send`; boolean, required)
        - `files` (`put-presets-preset_id.response.200.data.permissions.chat.private.files`; boolean, required)
        - `text` (`put-presets-preset_id.response.200.data.permissions.chat.private.text`; boolean, required)
      - `public` (`put-presets-preset_id.response.200.data.permissions.chat.public`; object, required)
        - `can_send` (`put-presets-preset_id.response.200.data.permissions.chat.public.can_send`; boolean, required) — Can send messages in general
        - `files` (`put-presets-preset_id.response.200.data.permissions.chat.public.files`; boolean, required) — Can send file messages
        - `text` (`put-presets-preset_id.response.200.data.permissions.chat.public.text`; boolean, required) — Can send text messages
    - `connected_meetings` (`put-presets-preset_id.response.200.data.permissions.connected_meetings`; object, required)
      - `can_alter_connected_meetings` (`put-presets-preset_id.response.200.data.permissions.connected_meetings.can_alter_connected_meetings`; boolean, required)
      - `can_switch_connected_meetings` (`put-presets-preset_id.response.200.data.permissions.connected_meetings.can_switch_connected_meetings`; boolean, required)
      - `can_switch_to_parent_meeting` (`put-presets-preset_id.response.200.data.permissions.connected_meetings.can_switch_to_parent_meeting`; boolean, required)
    - `disable_participant_audio` (`put-presets-preset_id.response.200.data.permissions.disable_participant_audio`; boolean, required)
    - `disable_participant_screensharing` (`put-presets-preset_id.response.200.data.permissions.disable_participant_screensharing`; boolean, required)
    - `disable_participant_video` (`put-presets-preset_id.response.200.data.permissions.disable_participant_video`; boolean, required)
    - `hidden_participant` (`put-presets-preset_id.response.200.data.permissions.hidden_participant`; boolean, required) — Whether this participant is visible to others or not
    - `kick_participant` (`put-presets-preset_id.response.200.data.permissions.kick_participant`; boolean, required)
    - `media` (`put-presets-preset_id.response.200.data.permissions.media`; object, required) — Media permissions
      - `audio` (`put-presets-preset_id.response.200.data.permissions.media.audio`; object, required) — Audio permissions
        - `can_produce` (`put-presets-preset_id.response.200.data.permissions.media.audio.can_produce`; string, required) — Can produce audio
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
      - `screenshare` (`put-presets-preset_id.response.200.data.permissions.media.screenshare`; object, required) — Screenshare permissions
        - `can_produce` (`put-presets-preset_id.response.200.data.permissions.media.screenshare.can_produce`; string, required) — Can produce screen share video
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
      - `video` (`put-presets-preset_id.response.200.data.permissions.media.video`; object, required) — Video permissions
        - `can_produce` (`put-presets-preset_id.response.200.data.permissions.media.video.can_produce`; string, required) — Can produce video
          - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `pin_participant` (`put-presets-preset_id.response.200.data.permissions.pin_participant`; boolean, required)
    - `plugins` (`put-presets-preset_id.response.200.data.permissions.plugins`; object, required) — Plugin permissions
      - `can_close` (`put-presets-preset_id.response.200.data.permissions.plugins.can_close`; boolean, required) — Can close plugins that are already open
      - `can_edit_config` (`put-presets-preset_id.response.200.data.permissions.plugins.can_edit_config`; boolean, required) — Can edit plugin config
      - `can_start` (`put-presets-preset_id.response.200.data.permissions.plugins.can_start`; boolean, required) — Can start plugins
      - `config` (`put-presets-preset_id.response.200.data.permissions.plugins.config`; map of object, required) — Plugin configuration keyed by plugin UUID.
    - `polls` (`put-presets-preset_id.response.200.data.permissions.polls`; object, required) — Poll permissions
      - `can_create` (`put-presets-preset_id.response.200.data.permissions.polls.can_create`; boolean, required) — Can create polls
      - `can_view` (`put-presets-preset_id.response.200.data.permissions.polls.can_view`; boolean, required) — Can view polls
      - `can_vote` (`put-presets-preset_id.response.200.data.permissions.polls.can_vote`; boolean, required) — Can vote on polls
    - `recorder_type` (`put-presets-preset_id.response.200.data.permissions.recorder_type`; string, required) — Type of the recording peer
      - one of `"RECORDER"`, `"LIVESTREAMER"`, `"NONE"`
    - `show_participant_list` (`put-presets-preset_id.response.200.data.permissions.show_participant_list`; boolean, required)
    - `waiting_room_type` (`put-presets-preset_id.response.200.data.permissions.waiting_room_type`; string, required) — Waiting room type
      - one of `"SKIP"`, `"ON_PRIVILEGED_USER_ENTRY"`, `"SKIP_ON_ACCEPT"`
    - `accept_stage_requests` (`put-presets-preset_id.response.200.data.permissions.accept_stage_requests`; boolean, optional)
    - `can_edit_meeting_title` (`put-presets-preset_id.response.200.data.permissions.can_edit_meeting_title`; boolean, optional) — Allows renaming the meeting for the current session
    - `is_recorder` (`put-presets-preset_id.response.200.data.permissions.is_recorder`; boolean, optional)
    - `stage_access` (`put-presets-preset_id.response.200.data.permissions.stage_access`; string, optional)
      - one of `"ALLOWED"`, `"NOT_ALLOWED"`, `"CAN_REQUEST"`
    - `stage_enabled` (`put-presets-preset_id.response.200.data.permissions.stage_enabled`; boolean, optional)
    - `transcription_enabled` (`put-presets-preset_id.response.200.data.permissions.transcription_enabled`; boolean, optional)
  - `ui` (`put-presets-preset_id.response.200.data.ui`; object, required)
    - `design_tokens` (`put-presets-preset_id.response.200.data.ui.design_tokens`; object, required)
      - `border_radius` (`put-presets-preset_id.response.200.data.ui.design_tokens.border_radius`; string, required)
        - one of `"sharp"`, `"rounded"`, `"extra-rounded"`, `"circular"`
      - `border_width` (`put-presets-preset_id.response.200.data.ui.design_tokens.border_width`; string, required)
        - one of `"none"`, `"thin"`, `"fat"`
      - `colors` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors`; object, required)
        - `background` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.background`; object, required)
          - `600` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.background.600`; string, required)
          - `700` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.background.700`; string, required)
          - `800` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.background.800`; string, required)
          - `900` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.background.900`; string, required)
          - `1000` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.background.1000`; string, required)
        - `brand` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.brand`; object, required)
          - `300` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.300`; string, required)
          - `400` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.400`; string, required)
          - `500` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.500`; string, required)
          - `600` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.600`; string, required)
          - `700` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.brand.700`; string, required)
        - `danger` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.danger`; string, required)
        - `success` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.success`; string, required)
        - `text` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.text`; string, required)
        - `text_on_brand` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.text_on_brand`; string, required)
        - `video_bg` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.video_bg`; string, required)
        - `warning` (`put-presets-preset_id.response.200.data.ui.design_tokens.colors.warning`; string, required)
      - `spacing_base` (`put-presets-preset_id.response.200.data.ui.design_tokens.spacing_base`; number, required)
        - minimum: `1`
      - `theme` (`put-presets-preset_id.response.200.data.ui.design_tokens.theme`; string, required)
        - one of `"darkest"`, `"dark"`, `"light"`
      - `font_family` (`put-presets-preset_id.response.200.data.ui.design_tokens.font_family`; string, optional)
      - `google_font` (`put-presets-preset_id.response.200.data.ui.design_tokens.google_font`; string, optional)
      - `logo` (`put-presets-preset_id.response.200.data.ui.design_tokens.logo`; string, optional)
        - format: `uri`
- `success` (`put-presets-preset_id.response.200.success`; boolean, required) — Success status of the operation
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

- `error` (`put-presets-preset_id.response.4XX.error`; object, required)
  - `code` (`put-presets-preset_id.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`put-presets-preset_id.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`put-presets-preset_id.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`put-presets-preset_id.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`put-presets-preset_id.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`put-presets-preset_id.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`put-presets-preset_id.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`put-presets-preset_id.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`put-presets-preset_id.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/presets/methods/replace/index.md
