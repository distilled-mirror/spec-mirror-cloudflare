---
title: "Fetch details of peer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch details of peer

Path: API Reference › Realtime › Kit › Sessions › Peers

`GET /accounts/{account_id}/realtime/kit/{app_id}/sessions/peer-report/{peer_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/sessions/peer-report/{peer_id}`

Returns participant details for the given peer ID along with call statistics.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`GetParticipantDataFromPeerId.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`GetParticipantDataFromPeerId.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `peer_id` (`GetParticipantDataFromPeerId.path.peer_id`; string, required) — ID of the peer
  - format: `uuid`

## Query parameters

- `filters` (`GetParticipantDataFromPeerId.query.filters`; string, optional) — Filter to apply to the peer report.
  - one of `"device_info"`, `"ip_information"`, `"precall_network_information"`, `"events"`, `"quality_stats"` · example: `"device_info"`
- `include_peer_events` (`GetParticipantDataFromPeerId.query.include_peer_events`; boolean, optional) — if true, response includes all the peer events of participant.
  - default: `false`

## Code samples

### cf CLI

```cf
cf realtime kit sessions peers get <peer-id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/sessions/peer-report/$PEER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.sessions.getParticipantDataFromPeerID(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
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
response = client.realtime_kit.sessions.get_participant_data_from_peer_id(
    peer_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  response, err := client.RealtimeKit.Sessions.GetParticipantDataFromPeerID(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.SessionGetParticipantDataFromPeerIDParams{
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

Returns details of a participant using peer ID, including the peer report.

#### Example

```json
{
  "data": {
    "participant": {
      "created_at": "string",
      "custom_participant_id": "string",
      "display_name": "string",
      "duration": 0,
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "joined_at": "string",
      "left_at": "string",
      "peer_events": [
        {
          "created_at": "string",
          "event_name": "PEER_CREATED",
          "id": "string",
          "minutes_consumed": 0,
          "participant_id": "string",
          "peer_id": "string",
          "preset_view_type": "GROUP_CALL",
          "session_id": "string",
          "socket_session_id": "string",
          "updated_at": "string"
        }
      ],
      "peer_report": {
        "metadata": {
          "audio_devices_updates": [
            {
              "added": [
                {}
              ],
              "removed": [
                {}
              ],
              "timestamp": "string"
            }
          ],
          "browser_metadata": {
            "browser": "string",
            "browser_version": "string",
            "engine": "string",
            "user_agent": "string",
            "webgl_support": true
          },
          "candidate_pairs": {
            "consuming_transport": [
              {}
            ],
            "producing_transport": [
              {}
            ]
          },
          "device_info": {
            "cpus": 0,
            "is_mobile": true,
            "os": "string",
            "os_version": "string"
          },
          "events": [
            {
              "metadata": {},
              "name": "string",
              "timestamp": "string"
            }
          ],
          "ip_information": {
            "asn": {
              "asn": "string",
              "domain": "string",
              "name": "string",
              "route": "string",
              "type": "string"
            },
            "city": "string",
            "country": "string",
            "ipv4": "string",
            "org": "string",
            "region": "string",
            "timezone": "string"
          },
          "native_metadata": {
            "audio_encoder": "string",
            "video_encoder": "string"
          },
          "pc_metadata": [
            {
              "effective_network_type": "string",
              "reflexive_connectivity": true,
              "relay_connectivity": true,
              "sdp": [
                null
              ],
              "timestamp": "string",
              "turn_connectivity": true
            }
          ],
          "room_view_type": "string",
          "sdk_name": "string",
          "sdk_type": "string",
          "sdk_version": "string",
          "selected_device_updates": [
            {
              "device": {},
              "timestamp": "string"
            }
          ],
          "speaker_devices_updates": [
            {
              "added": [
                {}
              ],
              "removed": [
                {}
              ],
              "timestamp": "string"
            }
          ],
          "video_devices_updates": [
            {
              "added": [
                {}
              ],
              "removed": [
                {}
              ],
              "timestamp": "string"
            }
          ]
        },
        "quality": {
          "audio_consumer": [
            {
              "bytes_received": 0,
              "concealment_events": 0,
              "consumer_id": "string",
              "jitter": 0,
              "jitter_buffer_delay": 0,
              "jitter_buffer_emitted_count": 0,
              "mid": "string",
              "mos_quality": 0,
              "packets_lost": 0,
              "packets_received": 0,
              "peer_id": "string",
              "producer_id": "string",
              "ssrc": 0,
              "timestamp": "string"
            }
          ],
          "audio_consumer_cumulative": {
            "jitter_buffer_delay": {
              "100ms_or_greater_event_fraction": 0,
              "250ms_or_greater_event_fraction": 0,
              "500ms_or_greater_event_fraction": 0,
              "avg": 0
            },
            "packet_loss": {
              "10_or_greater_event_fraction": 0,
              "25_or_greater_event_fraction": 0,
              "50_or_greater_event_fraction": 0,
              "5_or_greater_event_fraction": 0,
              "avg": 0
            },
            "quality_mos": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            }
          },
          "audio_producer": [
            {
              "bytes_sent": 0,
              "jitter": 0,
              "mid": "string",
              "mos_quality": 0,
              "packets_lost": 0,
              "packets_sent": 0,
              "producer_id": "string",
              "rtt": 0,
              "ssrc": 0,
              "timestamp": "string"
            }
          ],
          "audio_producer_cumulative": {
            "packet_loss": {
              "10_or_greater_event_fraction": 0,
              "25_or_greater_event_fraction": 0,
              "50_or_greater_event_fraction": 0,
              "5_or_greater_event_fraction": 0,
              "avg": 0
            },
            "quality_mos": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "rtt": {
              "100ms_or_greater_event_fraction": 0,
              "250ms_or_greater_event_fraction": 0,
              "500ms_or_greater_event_fraction": 0,
              "avg": 0
            }
          },
          "screenshare_audio_consumer": [
            {
              "bytes_received": 0,
              "concealment_events": 0,
              "consumer_id": "string",
              "jitter": 0,
              "jitter_buffer_delay": 0,
              "jitter_buffer_emitted_count": 0,
              "mid": "string",
              "mos_quality": 0,
              "packets_lost": 0,
              "packets_received": 0,
              "peer_id": "string",
              "producer_id": "string",
              "ssrc": 0,
              "timestamp": "string"
            }
          ],
          "screenshare_audio_consumer_cumulative": {
            "jitter_buffer_delay": {
              "100ms_or_greater_event_fraction": 0,
              "250ms_or_greater_event_fraction": 0,
              "500ms_or_greater_event_fraction": 0,
              "avg": 0
            },
            "packet_loss": {
              "10_or_greater_event_fraction": 0,
              "25_or_greater_event_fraction": 0,
              "50_or_greater_event_fraction": 0,
              "5_or_greater_event_fraction": 0,
              "avg": 0
            },
            "quality_mos": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            }
          },
          "screenshare_audio_producer": [
            {
              "bytes_sent": 0,
              "jitter": 0,
              "mid": "string",
              "mos_quality": 0,
              "packets_lost": 0,
              "packets_sent": 0,
              "producer_id": "string",
              "rtt": 0,
              "ssrc": 0,
              "timestamp": "string"
            }
          ],
          "screenshare_audio_producer_cumulative": {
            "packet_loss": {
              "10_or_greater_event_fraction": 0,
              "25_or_greater_event_fraction": 0,
              "50_or_greater_event_fraction": 0,
              "5_or_greater_event_fraction": 0,
              "avg": 0
            },
            "quality_mos": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "rtt": {
              "100ms_or_greater_event_fraction": 0,
              "250ms_or_greater_event_fraction": 0,
              "500ms_or_greater_event_fraction": 0,
              "avg": 0
            }
          },
          "screenshare_video_consumer": [
            {
              "bytes_received": 0,
              "consumer_id": "string",
              "fir_count": 0,
              "frame_height": 0,
              "frame_width": 0,
              "frames_decoded": 0,
              "frames_dropped": 0,
              "frames_per_second": 0,
              "jitter": 0,
              "jitter_buffer_delay": 0,
              "jitter_buffer_emitted_count": 0,
              "key_frames_decoded": 0,
              "mid": "string",
              "mos_quality": 0,
              "packets_lost": 0,
              "packets_received": 0,
              "peer_id": "string",
              "producer_id": "string",
              "ssrc": 0,
              "timestamp": "string"
            }
          ],
          "screenshare_video_consumer_cumulative": {
            "frame_per_second": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "frame_width": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "issues": {
              "lag_fraction": 0,
              "no_video_fraction": 0,
              "poor_resolution_fraction": 0
            },
            "jitter_buffer_delay": {
              "100ms_or_greater_event_fraction": 0,
              "250ms_or_greater_event_fraction": 0,
              "500ms_or_greater_event_fraction": 0,
              "avg": 0
            },
            "key_frames_decoded_fraction": 0,
            "packet_loss": {
              "10_or_greater_event_fraction": 0,
              "25_or_greater_event_fraction": 0,
              "50_or_greater_event_fraction": 0,
              "5_or_greater_event_fraction": 0,
              "avg": 0
            },
            "quality_mos": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            }
          },
          "screenshare_video_producer": [
            {
              "bytes_sent": 0,
              "fir_count": 0,
              "frame_height": 0,
              "frame_width": 0,
              "frames_encoded": 0,
              "frames_per_second": 0,
              "jitter": 0,
              "key_frames_encoded": 0,
              "mid": "string",
              "mos_quality": 0,
              "packets_lost": 0,
              "packets_sent": 0,
              "pli_count": 0,
              "producer_id": "string",
              "quality_limitation_durations": {},
              "quality_limitation_reason": "cpu",
              "quality_limitation_resolution_changes": 0,
              "rtt": 0,
              "ssrc": 0,
              "timestamp": "string"
            }
          ],
          "screenshare_video_producer_cumulative": {
            "frame_per_second": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "frame_width": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "high_negative_feedback_fraction": 0,
            "issues": {
              "bandwidth_quality_limitation_fraction": 0,
              "cpu_quality_limitation_fraction": 0,
              "no_video_fraction": 0,
              "poor_resolution_fraction": 0,
              "quality_limitation_fraction": 0
            },
            "key_frames_encoded_fraction": 0,
            "packet_loss": {
              "10_or_greater_event_fraction": 0,
              "25_or_greater_event_fraction": 0,
              "50_or_greater_event_fraction": 0,
              "5_or_greater_event_fraction": 0,
              "avg": 0
            },
            "quality_mos": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "rtt": {
              "100ms_or_greater_event_fraction": 0,
              "250ms_or_greater_event_fraction": 0,
              "500ms_or_greater_event_fraction": 0,
              "avg": 0
            }
          },
          "video_consumer": [
            {
              "bytes_received": 0,
              "consumer_id": "string",
              "fir_count": 0,
              "frame_height": 0,
              "frame_width": 0,
              "frames_decoded": 0,
              "frames_dropped": 0,
              "frames_per_second": 0,
              "jitter": 0,
              "jitter_buffer_delay": 0,
              "jitter_buffer_emitted_count": 0,
              "key_frames_decoded": 0,
              "mid": "string",
              "mos_quality": 0,
              "packets_lost": 0,
              "packets_received": 0,
              "peer_id": "string",
              "producer_id": "string",
              "ssrc": 0,
              "timestamp": "string"
            }
          ],
          "video_consumer_cumulative": {
            "frame_per_second": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "frame_width": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "issues": {
              "lag_fraction": 0,
              "no_video_fraction": 0,
              "poor_resolution_fraction": 0
            },
            "jitter_buffer_delay": {
              "100ms_or_greater_event_fraction": 0,
              "250ms_or_greater_event_fraction": 0,
              "500ms_or_greater_event_fraction": 0,
              "avg": 0
            },
            "key_frames_decoded_fraction": 0,
            "packet_loss": {
              "10_or_greater_event_fraction": 0,
              "25_or_greater_event_fraction": 0,
              "50_or_greater_event_fraction": 0,
              "5_or_greater_event_fraction": 0,
              "avg": 0
            },
            "quality_mos": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            }
          },
          "video_producer": [
            {
              "bytes_sent": 0,
              "fir_count": 0,
              "frame_height": 0,
              "frame_width": 0,
              "frames_encoded": 0,
              "frames_per_second": 0,
              "jitter": 0,
              "key_frames_encoded": 0,
              "mid": "string",
              "mos_quality": 0,
              "packets_lost": 0,
              "packets_sent": 0,
              "pli_count": 0,
              "producer_id": "string",
              "quality_limitation_durations": {},
              "quality_limitation_reason": "cpu",
              "quality_limitation_resolution_changes": 0,
              "rtt": 0,
              "ssrc": 0,
              "timestamp": "string"
            }
          ],
          "video_producer_cumulative": {
            "frame_per_second": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "frame_width": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "high_negative_feedback_fraction": 0,
            "issues": {
              "bandwidth_quality_limitation_fraction": 0,
              "cpu_quality_limitation_fraction": 0,
              "no_video_fraction": 0,
              "poor_resolution_fraction": 0,
              "quality_limitation_fraction": 0
            },
            "key_frames_encoded_fraction": 0,
            "packet_loss": {
              "10_or_greater_event_fraction": 0,
              "25_or_greater_event_fraction": 0,
              "50_or_greater_event_fraction": 0,
              "5_or_greater_event_fraction": 0,
              "avg": 0
            },
            "quality_mos": {
              "avg": 0,
              "p50": 0,
              "p75": 0,
              "p90": 0
            },
            "rtt": {
              "100ms_or_greater_event_fraction": 0,
              "250ms_or_greater_event_fraction": 0,
              "500ms_or_greater_event_fraction": 0,
              "avg": 0
            }
          }
        }
      },
      "role": "string",
      "session_id": "1ffd059c-17ea-40a8-8aef-70fd0307db82",
      "updated_at": "string",
      "user_id": "string"
    }
  },
  "success": true
}
```

- `data` (`GetParticipantDataFromPeerId.response.200.data`; object, optional)
  - `participant` (`GetParticipantDataFromPeerId.response.200.data.participant`; object, optional)
    - `created_at` (`GetParticipantDataFromPeerId.response.200.data.participant.created_at`; string, optional) — timestamp when this participant was created.
    - `custom_participant_id` (`GetParticipantDataFromPeerId.response.200.data.participant.custom_participant_id`; string, optional) — ID passed by client to create this participant.
    - `display_name` (`GetParticipantDataFromPeerId.response.200.data.participant.display_name`; string, optional) — Display name of participant when joining the session.
    - `duration` (`GetParticipantDataFromPeerId.response.200.data.participant.duration`; number, optional) — number of minutes for which the participant was in the session.
    - `id` (`GetParticipantDataFromPeerId.response.200.data.participant.id`; string, optional) — ID of the participant.
      - format: `uuid`
    - `joined_at` (`GetParticipantDataFromPeerId.response.200.data.participant.joined_at`; string, optional) — timestamp at which participant joined the session.
    - `left_at` (`GetParticipantDataFromPeerId.response.200.data.participant.left_at`; string, optional) — timestamp at which participant left the session.
    - `peer_events` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events`; array of object, optional) — Connection lifecycle events for the participant's peer.
      - `created_at` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.created_at`; string, optional) — Timestamp when this peer event was created.
      - `event_name` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.event_name`; string, optional) — Name of the peer event.
        - one of `"PEER_CREATED"`, `"PEER_JOINING"`, `"PEER_LEAVING"`
      - `id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.id`; string, optional) — ID of the peer event.
      - `minutes_consumed` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.minutes_consumed`; number, optional) — Minutes consumed attributed to this event.
      - `participant_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.participant_id`; string, optional, nullable) — ID of the participant this event belongs to.
      - `peer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.peer_id`; string, optional) — Peer ID this event belongs to.
      - `preset_view_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.preset_view_type`; string, optional, nullable) — View type of the preset associated with the peer.
        - one of `"GROUP_CALL"`, `"WEBINAR"`, `"AUDIO_ROOM"`, `"LIVESTREAM"`, `"CHAT"`
      - `session_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.session_id`; string, optional, nullable) — ID of the session this event belongs to.
      - `socket_session_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.socket_session_id`; string, optional, nullable) — ID of the socket session associated with this event.
      - `updated_at` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_events.updated_at`; string, optional) — Timestamp when this peer event was last updated.
    - `peer_report` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report`; object, optional) — Peer call statistics report.
      - `metadata` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata`; object, optional) — Connection and device metadata for the participant.
        - `audio_devices_updates` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates`; array of object, optional)
          - `added` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.added`; array of object, optional) — Devices that became available.
            - `device_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.added.device_id`; string, optional) — ID of the device.
            - `kind` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.added.kind`; string, optional) — Kind of device, for example audioinput or videoinput.
            - `label` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.added.label`; string, optional) — Human-readable label of the device.
          - `removed` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.removed`; array of object, optional) — Devices that became unavailable.
            - `device_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.removed.device_id`; string, optional) — ID of the device.
            - `kind` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.removed.kind`; string, optional) — Kind of device, for example audioinput or videoinput.
            - `label` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.removed.label`; string, optional) — Human-readable label of the device.
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.audio_devices_updates.timestamp`; string, optional) — Timestamp of the device update.
        - `browser_metadata` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.browser_metadata`; object, optional)
          - `browser` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.browser_metadata.browser`; string, optional)
          - `browser_version` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.browser_metadata.browser_version`; string, optional)
          - `engine` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.browser_metadata.engine`; string, optional)
          - `user_agent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.browser_metadata.user_agent`; string, optional)
          - `webgl_support` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.browser_metadata.webgl_support`; boolean, optional, nullable)
        - `candidate_pairs` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs`; object, optional)
          - `consuming_transport` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport`; array of object, optional)
            - `available_incoming_bitrate` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.available_incoming_bitrate`; number, optional)
            - `available_outgoing_bitrate` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.available_outgoing_bitrate`; number, optional)
            - `bytes_discarded_on_send` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.bytes_discarded_on_send`; number, optional)
            - `bytes_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.bytes_received`; number, optional)
            - `bytes_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.bytes_sent`; number, optional)
            - `current_round_trip_time` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.current_round_trip_time`; number, optional)
            - `last_packet_received_timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.last_packet_received_timestamp`; number, optional) — Epoch milliseconds when the last packet was received.
            - `last_packet_sent_timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.last_packet_sent_timestamp`; number, optional) — Epoch milliseconds when the last packet was sent.
            - `local_candidate_address` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_address`; string, optional)
            - `local_candidate_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_id`; string, optional)
            - `local_candidate_network_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_network_type`; string, optional)
            - `local_candidate_port` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_port`; number, optional)
            - `local_candidate_protocol` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_protocol`; string, optional)
            - `local_candidate_related_address` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_related_address`; string, optional)
            - `local_candidate_related_port` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_related_port`; number, optional)
            - `local_candidate_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_type`; string, optional)
            - `local_candidate_url` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.local_candidate_url`; string, optional)
            - `nominated` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.nominated`; boolean, optional)
            - `packets_discarded_on_send` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.packets_discarded_on_send`; number, optional)
            - `packets_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.packets_received`; number, optional)
            - `packets_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.packets_sent`; number, optional)
            - `remote_candidate_address` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.remote_candidate_address`; string, optional)
            - `remote_candidate_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.remote_candidate_id`; string, optional)
            - `remote_candidate_port` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.remote_candidate_port`; number, optional)
            - `remote_candidate_protocol` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.remote_candidate_protocol`; string, optional)
            - `remote_candidate_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.remote_candidate_type`; string, optional)
            - `remote_candidate_url` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.remote_candidate_url`; string, optional)
            - `total_round_trip_time` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.consuming_transport.total_round_trip_time`; number, optional)
          - `producing_transport` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport`; array of object, optional)
            - `available_incoming_bitrate` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.available_incoming_bitrate`; number, optional)
            - `available_outgoing_bitrate` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.available_outgoing_bitrate`; number, optional)
            - `bytes_discarded_on_send` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.bytes_discarded_on_send`; number, optional)
            - `bytes_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.bytes_received`; number, optional)
            - `bytes_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.bytes_sent`; number, optional)
            - `current_round_trip_time` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.current_round_trip_time`; number, optional)
            - `last_packet_received_timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.last_packet_received_timestamp`; number, optional) — Epoch milliseconds when the last packet was received.
            - `last_packet_sent_timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.last_packet_sent_timestamp`; number, optional) — Epoch milliseconds when the last packet was sent.
            - `local_candidate_address` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_address`; string, optional)
            - `local_candidate_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_id`; string, optional)
            - `local_candidate_network_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_network_type`; string, optional)
            - `local_candidate_port` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_port`; number, optional)
            - `local_candidate_protocol` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_protocol`; string, optional)
            - `local_candidate_related_address` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_related_address`; string, optional)
            - `local_candidate_related_port` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_related_port`; number, optional)
            - `local_candidate_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_type`; string, optional)
            - `local_candidate_url` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.local_candidate_url`; string, optional)
            - `nominated` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.nominated`; boolean, optional)
            - `packets_discarded_on_send` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.packets_discarded_on_send`; number, optional)
            - `packets_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.packets_received`; number, optional)
            - `packets_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.packets_sent`; number, optional)
            - `remote_candidate_address` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.remote_candidate_address`; string, optional)
            - `remote_candidate_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.remote_candidate_id`; string, optional)
            - `remote_candidate_port` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.remote_candidate_port`; number, optional)
            - `remote_candidate_protocol` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.remote_candidate_protocol`; string, optional)
            - `remote_candidate_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.remote_candidate_type`; string, optional)
            - `remote_candidate_url` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.remote_candidate_url`; string, optional)
            - `total_round_trip_time` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.candidate_pairs.producing_transport.total_round_trip_time`; number, optional)
        - `device_info` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.device_info`; object, optional)
          - `cpus` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.device_info.cpus`; number, optional)
          - `is_mobile` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.device_info.is_mobile`; boolean, optional)
          - `os` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.device_info.os`; string, optional)
          - `os_version` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.device_info.os_version`; string, optional)
        - `events` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.events`; array of object, optional)
          - `metadata` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.events.metadata`; map of one of, optional) — Event-specific metadata. Keys vary per event; values are primitive scalars (string, number, boolean, or null).
          - `name` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.events.name`; string, optional) — Name of the event.
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.events.timestamp`; string, optional) — Timestamp when the event occurred.
        - `ip_information` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information`; object, optional)
          - `asn` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.asn`; object, optional)
            - `asn` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.asn.asn`; string, optional)
            - `domain` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.asn.domain`; string, optional)
            - `name` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.asn.name`; string, optional)
            - `route` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.asn.route`; string, optional)
            - `type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.asn.type`; string, optional)
          - `city` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.city`; string, optional)
          - `country` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.country`; string, optional)
          - `ipv4` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.ipv4`; string, optional)
          - `org` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.org`; string, optional)
          - `region` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.region`; string, optional)
          - `timezone` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.ip_information.timezone`; string, optional)
        - `native_metadata` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.native_metadata`; object, optional)
          - `audio_encoder` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.native_metadata.audio_encoder`; string, optional)
          - `video_encoder` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.native_metadata.video_encoder`; string, optional)
        - `pc_metadata` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.pc_metadata`; array of object, optional)
          - `effective_network_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.pc_metadata.effective_network_type`; string, optional)
          - `reflexive_connectivity` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.pc_metadata.reflexive_connectivity`; boolean, optional)
          - `relay_connectivity` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.pc_metadata.relay_connectivity`; boolean, optional)
          - `sdp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.pc_metadata.sdp`; array of string, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.pc_metadata.timestamp`; string, optional)
          - `turn_connectivity` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.pc_metadata.turn_connectivity`; boolean, optional)
        - `room_view_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.room_view_type`; string, optional)
        - `sdk_name` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.sdk_name`; string, optional)
        - `sdk_type` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.sdk_type`; string, optional)
        - `sdk_version` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.sdk_version`; string, optional)
        - `selected_device_updates` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.selected_device_updates`; array of object, optional)
          - `device` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.selected_device_updates.device`; object, optional) — A media device (camera, microphone, or speaker).
            - `device_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.selected_device_updates.device.device_id`; string, optional) — ID of the device.
            - `kind` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.selected_device_updates.device.kind`; string, optional) — Kind of device, for example audioinput or videoinput.
            - `label` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.selected_device_updates.device.label`; string, optional) — Human-readable label of the device.
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.selected_device_updates.timestamp`; string, optional)
        - `speaker_devices_updates` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates`; array of object, optional)
          - `added` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.added`; array of object, optional) — Devices that became available.
            - `device_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.added.device_id`; string, optional) — ID of the device.
            - `kind` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.added.kind`; string, optional) — Kind of device, for example audioinput or videoinput.
            - `label` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.added.label`; string, optional) — Human-readable label of the device.
          - `removed` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.removed`; array of object, optional) — Devices that became unavailable.
            - `device_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.removed.device_id`; string, optional) — ID of the device.
            - `kind` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.removed.kind`; string, optional) — Kind of device, for example audioinput or videoinput.
            - `label` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.removed.label`; string, optional) — Human-readable label of the device.
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.speaker_devices_updates.timestamp`; string, optional) — Timestamp of the device update.
        - `video_devices_updates` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates`; array of object, optional)
          - `added` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.added`; array of object, optional) — Devices that became available.
            - `device_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.added.device_id`; string, optional) — ID of the device.
            - `kind` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.added.kind`; string, optional) — Kind of device, for example audioinput or videoinput.
            - `label` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.added.label`; string, optional) — Human-readable label of the device.
          - `removed` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.removed`; array of object, optional) — Devices that became unavailable.
            - `device_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.removed.device_id`; string, optional) — ID of the device.
            - `kind` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.removed.kind`; string, optional) — Kind of device, for example audioinput or videoinput.
            - `label` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.removed.label`; string, optional) — Human-readable label of the device.
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.metadata.video_devices_updates.timestamp`; string, optional) — Timestamp of the device update.
      - `quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality`; object, optional) — Media quality statistics for the participant.
        - `audio_consumer` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer`; array of object, optional)
          - `bytes_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.bytes_received`; number, optional)
          - `concealment_events` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.concealment_events`; number, optional)
          - `consumer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.consumer_id`; string, optional)
          - `jitter` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.jitter`; number, optional)
          - `jitter_buffer_delay` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.jitter_buffer_delay`; number, optional)
          - `jitter_buffer_emitted_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.jitter_buffer_emitted_count`; number, optional)
          - `mid` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.mid`; string, optional)
          - `mos_quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.mos_quality`; number, optional)
          - `packets_lost` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.packets_lost`; number, optional)
          - `packets_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.packets_received`; number, optional)
          - `peer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.peer_id`; string, optional)
          - `producer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.producer_id`; string, optional)
          - `ssrc` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.ssrc`; number, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer.timestamp`; string, optional)
        - `audio_consumer_cumulative` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative`; object, optional) — Aggregated inbound (consumer) audio statistics for the session.
          - `jitter_buffer_delay` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.jitter_buffer_delay`; object, optional) — Cumulative latency distribution (milliseconds-based thresholds).
            - `100ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.jitter_buffer_delay.100ms_or_greater_event_fraction`; number, optional)
            - `250ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.jitter_buffer_delay.250ms_or_greater_event_fraction`; number, optional)
            - `500ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.jitter_buffer_delay.500ms_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.jitter_buffer_delay.avg`; number, optional)
          - `packet_loss` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.packet_loss`; object, optional) — Cumulative packet loss distribution.
            - `10_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.packet_loss.10_or_greater_event_fraction`; number, optional)
            - `25_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.packet_loss.25_or_greater_event_fraction`; number, optional)
            - `50_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.packet_loss.50_or_greater_event_fraction`; number, optional)
            - `5_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.packet_loss.5_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.packet_loss.avg`; number, optional)
          - `quality_mos` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.quality_mos`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.quality_mos.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.quality_mos.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.quality_mos.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_consumer_cumulative.quality_mos.p90`; number, optional)
        - `audio_producer` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer`; array of object, optional)
          - `bytes_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.bytes_sent`; number, optional)
          - `jitter` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.jitter`; number, optional)
          - `mid` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.mid`; string, optional)
          - `mos_quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.mos_quality`; number, optional)
          - `packets_lost` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.packets_lost`; number, optional)
          - `packets_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.packets_sent`; number, optional)
          - `producer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.producer_id`; string, optional)
          - `rtt` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.rtt`; number, optional)
          - `ssrc` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.ssrc`; number, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer.timestamp`; string, optional)
        - `audio_producer_cumulative` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative`; object, optional) — Aggregated outbound (producer) audio statistics for the session.
          - `packet_loss` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.packet_loss`; object, optional) — Cumulative packet loss distribution.
            - `10_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.packet_loss.10_or_greater_event_fraction`; number, optional)
            - `25_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.packet_loss.25_or_greater_event_fraction`; number, optional)
            - `50_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.packet_loss.50_or_greater_event_fraction`; number, optional)
            - `5_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.packet_loss.5_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.packet_loss.avg`; number, optional)
          - `quality_mos` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.quality_mos`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.quality_mos.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.quality_mos.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.quality_mos.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.quality_mos.p90`; number, optional)
          - `rtt` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.rtt`; object, optional) — Cumulative latency distribution (milliseconds-based thresholds).
            - `100ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.rtt.100ms_or_greater_event_fraction`; number, optional)
            - `250ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.rtt.250ms_or_greater_event_fraction`; number, optional)
            - `500ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.rtt.500ms_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.audio_producer_cumulative.rtt.avg`; number, optional)
        - `screenshare_audio_consumer` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer`; array of object, optional)
          - `bytes_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.bytes_received`; number, optional)
          - `concealment_events` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.concealment_events`; number, optional)
          - `consumer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.consumer_id`; string, optional)
          - `jitter` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.jitter`; number, optional)
          - `jitter_buffer_delay` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.jitter_buffer_delay`; number, optional)
          - `jitter_buffer_emitted_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.jitter_buffer_emitted_count`; number, optional)
          - `mid` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.mid`; string, optional)
          - `mos_quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.mos_quality`; number, optional)
          - `packets_lost` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.packets_lost`; number, optional)
          - `packets_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.packets_received`; number, optional)
          - `peer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.peer_id`; string, optional)
          - `producer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.producer_id`; string, optional)
          - `ssrc` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.ssrc`; number, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer.timestamp`; string, optional)
        - `screenshare_audio_consumer_cumulative` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative`; object, optional) — Aggregated inbound (consumer) audio statistics for the session.
          - `jitter_buffer_delay` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.jitter_buffer_delay`; object, optional) — Cumulative latency distribution (milliseconds-based thresholds).
            - `100ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.jitter_buffer_delay.100ms_or_greater_event_fraction`; number, optional)
            - `250ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.jitter_buffer_delay.250ms_or_greater_event_fraction`; number, optional)
            - `500ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.jitter_buffer_delay.500ms_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.jitter_buffer_delay.avg`; number, optional)
          - `packet_loss` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.packet_loss`; object, optional) — Cumulative packet loss distribution.
            - `10_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.packet_loss.10_or_greater_event_fraction`; number, optional)
            - `25_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.packet_loss.25_or_greater_event_fraction`; number, optional)
            - `50_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.packet_loss.50_or_greater_event_fraction`; number, optional)
            - `5_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.packet_loss.5_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.packet_loss.avg`; number, optional)
          - `quality_mos` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.quality_mos`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.quality_mos.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.quality_mos.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.quality_mos.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_consumer_cumulative.quality_mos.p90`; number, optional)
        - `screenshare_audio_producer` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer`; array of object, optional)
          - `bytes_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.bytes_sent`; number, optional)
          - `jitter` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.jitter`; number, optional)
          - `mid` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.mid`; string, optional)
          - `mos_quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.mos_quality`; number, optional)
          - `packets_lost` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.packets_lost`; number, optional)
          - `packets_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.packets_sent`; number, optional)
          - `producer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.producer_id`; string, optional)
          - `rtt` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.rtt`; number, optional)
          - `ssrc` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.ssrc`; number, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer.timestamp`; string, optional)
        - `screenshare_audio_producer_cumulative` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative`; object, optional) — Aggregated outbound (producer) audio statistics for the session.
          - `packet_loss` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.packet_loss`; object, optional) — Cumulative packet loss distribution.
            - `10_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.packet_loss.10_or_greater_event_fraction`; number, optional)
            - `25_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.packet_loss.25_or_greater_event_fraction`; number, optional)
            - `50_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.packet_loss.50_or_greater_event_fraction`; number, optional)
            - `5_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.packet_loss.5_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.packet_loss.avg`; number, optional)
          - `quality_mos` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.quality_mos`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.quality_mos.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.quality_mos.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.quality_mos.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.quality_mos.p90`; number, optional)
          - `rtt` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.rtt`; object, optional) — Cumulative latency distribution (milliseconds-based thresholds).
            - `100ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.rtt.100ms_or_greater_event_fraction`; number, optional)
            - `250ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.rtt.250ms_or_greater_event_fraction`; number, optional)
            - `500ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.rtt.500ms_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_audio_producer_cumulative.rtt.avg`; number, optional)
        - `screenshare_video_consumer` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer`; array of object, optional)
          - `bytes_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.bytes_received`; number, optional)
          - `consumer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.consumer_id`; string, optional)
          - `fir_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.fir_count`; number, optional)
          - `frame_height` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.frame_height`; number, optional)
          - `frame_width` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.frame_width`; number, optional)
          - `frames_decoded` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.frames_decoded`; number, optional)
          - `frames_dropped` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.frames_dropped`; number, optional)
          - `frames_per_second` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.frames_per_second`; number, optional)
          - `jitter` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.jitter`; number, optional)
          - `jitter_buffer_delay` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.jitter_buffer_delay`; number, optional)
          - `jitter_buffer_emitted_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.jitter_buffer_emitted_count`; number, optional)
          - `key_frames_decoded` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.key_frames_decoded`; number, optional)
          - `mid` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.mid`; string, optional)
          - `mos_quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.mos_quality`; number, optional)
          - `packets_lost` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.packets_lost`; number, optional)
          - `packets_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.packets_received`; number, optional)
          - `peer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.peer_id`; string, optional)
          - `producer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.producer_id`; string, optional)
          - `ssrc` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.ssrc`; number, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer.timestamp`; string, optional)
        - `screenshare_video_consumer_cumulative` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative`; object, optional) — Aggregated inbound (consumer) video statistics for the session.
          - `frame_per_second` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_per_second`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_per_second.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_per_second.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_per_second.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_per_second.p90`; number, optional)
          - `frame_width` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_width`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_width.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_width.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_width.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.frame_width.p90`; number, optional)
          - `issues` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.issues`; object, optional)
            - `lag_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.issues.lag_fraction`; number, optional)
            - `no_video_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.issues.no_video_fraction`; number, optional)
            - `poor_resolution_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.issues.poor_resolution_fraction`; number, optional)
          - `jitter_buffer_delay` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.jitter_buffer_delay`; object, optional) — Cumulative latency distribution (milliseconds-based thresholds).
            - `100ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.jitter_buffer_delay.100ms_or_greater_event_fraction`; number, optional)
            - `250ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.jitter_buffer_delay.250ms_or_greater_event_fraction`; number, optional)
            - `500ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.jitter_buffer_delay.500ms_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.jitter_buffer_delay.avg`; number, optional)
          - `key_frames_decoded_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.key_frames_decoded_fraction`; number, optional)
          - `packet_loss` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.packet_loss`; object, optional) — Cumulative packet loss distribution.
            - `10_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.packet_loss.10_or_greater_event_fraction`; number, optional)
            - `25_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.packet_loss.25_or_greater_event_fraction`; number, optional)
            - `50_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.packet_loss.50_or_greater_event_fraction`; number, optional)
            - `5_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.packet_loss.5_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.packet_loss.avg`; number, optional)
          - `quality_mos` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.quality_mos`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.quality_mos.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.quality_mos.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.quality_mos.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_consumer_cumulative.quality_mos.p90`; number, optional)
        - `screenshare_video_producer` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer`; array of object, optional)
          - `bytes_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.bytes_sent`; number, optional)
          - `fir_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.fir_count`; number, optional)
          - `frame_height` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.frame_height`; number, optional)
          - `frame_width` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.frame_width`; number, optional)
          - `frames_encoded` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.frames_encoded`; number, optional)
          - `frames_per_second` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.frames_per_second`; number, optional)
          - `jitter` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.jitter`; number, optional)
          - `key_frames_encoded` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.key_frames_encoded`; number, optional)
          - `mid` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.mid`; string, optional)
          - `mos_quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.mos_quality`; number, optional)
          - `packets_lost` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.packets_lost`; number, optional)
          - `packets_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.packets_sent`; number, optional)
          - `pli_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.pli_count`; number, optional)
          - `producer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.producer_id`; string, optional)
          - `quality_limitation_durations` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.quality_limitation_durations`; object, optional)
            - `bandwidth` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.quality_limitation_durations.bandwidth`; number, optional)
            - `cpu` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.quality_limitation_durations.cpu`; number, optional)
            - `none` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.quality_limitation_durations.none`; number, optional)
            - `other` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.quality_limitation_durations.other`; number, optional)
          - `quality_limitation_reason` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.quality_limitation_reason`; string, optional)
            - one of `"cpu"`, `"bandwidth"`, `"none"`, `"other"`
          - `quality_limitation_resolution_changes` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.quality_limitation_resolution_changes`; number, optional)
          - `rtt` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.rtt`; number, optional)
          - `ssrc` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.ssrc`; number, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer.timestamp`; string, optional)
        - `screenshare_video_producer_cumulative` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative`; object, optional) — Aggregated outbound (producer) video statistics for the session.
          - `frame_per_second` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_per_second`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_per_second.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_per_second.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_per_second.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_per_second.p90`; number, optional)
          - `frame_width` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_width`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_width.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_width.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_width.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.frame_width.p90`; number, optional)
          - `high_negative_feedback_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.high_negative_feedback_fraction`; number, optional)
          - `issues` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.issues`; object, optional)
            - `bandwidth_quality_limitation_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.issues.bandwidth_quality_limitation_fraction`; number, optional)
            - `cpu_quality_limitation_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.issues.cpu_quality_limitation_fraction`; number, optional)
            - `no_video_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.issues.no_video_fraction`; number, optional)
            - `poor_resolution_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.issues.poor_resolution_fraction`; number, optional)
            - `quality_limitation_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.issues.quality_limitation_fraction`; number, optional)
          - `key_frames_encoded_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.key_frames_encoded_fraction`; number, optional)
          - `packet_loss` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.packet_loss`; object, optional) — Cumulative packet loss distribution.
            - `10_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.packet_loss.10_or_greater_event_fraction`; number, optional)
            - `25_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.packet_loss.25_or_greater_event_fraction`; number, optional)
            - `50_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.packet_loss.50_or_greater_event_fraction`; number, optional)
            - `5_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.packet_loss.5_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.packet_loss.avg`; number, optional)
          - `quality_mos` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.quality_mos`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.quality_mos.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.quality_mos.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.quality_mos.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.quality_mos.p90`; number, optional)
          - `rtt` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.rtt`; object, optional) — Cumulative latency distribution (milliseconds-based thresholds).
            - `100ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.rtt.100ms_or_greater_event_fraction`; number, optional)
            - `250ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.rtt.250ms_or_greater_event_fraction`; number, optional)
            - `500ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.rtt.500ms_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.screenshare_video_producer_cumulative.rtt.avg`; number, optional)
        - `video_consumer` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer`; array of object, optional)
          - `bytes_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.bytes_received`; number, optional)
          - `consumer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.consumer_id`; string, optional)
          - `fir_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.fir_count`; number, optional)
          - `frame_height` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.frame_height`; number, optional)
          - `frame_width` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.frame_width`; number, optional)
          - `frames_decoded` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.frames_decoded`; number, optional)
          - `frames_dropped` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.frames_dropped`; number, optional)
          - `frames_per_second` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.frames_per_second`; number, optional)
          - `jitter` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.jitter`; number, optional)
          - `jitter_buffer_delay` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.jitter_buffer_delay`; number, optional)
          - `jitter_buffer_emitted_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.jitter_buffer_emitted_count`; number, optional)
          - `key_frames_decoded` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.key_frames_decoded`; number, optional)
          - `mid` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.mid`; string, optional)
          - `mos_quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.mos_quality`; number, optional)
          - `packets_lost` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.packets_lost`; number, optional)
          - `packets_received` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.packets_received`; number, optional)
          - `peer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.peer_id`; string, optional)
          - `producer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.producer_id`; string, optional)
          - `ssrc` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.ssrc`; number, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer.timestamp`; string, optional)
        - `video_consumer_cumulative` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative`; object, optional) — Aggregated inbound (consumer) video statistics for the session.
          - `frame_per_second` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_per_second`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_per_second.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_per_second.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_per_second.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_per_second.p90`; number, optional)
          - `frame_width` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_width`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_width.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_width.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_width.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.frame_width.p90`; number, optional)
          - `issues` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.issues`; object, optional)
            - `lag_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.issues.lag_fraction`; number, optional)
            - `no_video_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.issues.no_video_fraction`; number, optional)
            - `poor_resolution_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.issues.poor_resolution_fraction`; number, optional)
          - `jitter_buffer_delay` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.jitter_buffer_delay`; object, optional) — Cumulative latency distribution (milliseconds-based thresholds).
            - `100ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.jitter_buffer_delay.100ms_or_greater_event_fraction`; number, optional)
            - `250ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.jitter_buffer_delay.250ms_or_greater_event_fraction`; number, optional)
            - `500ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.jitter_buffer_delay.500ms_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.jitter_buffer_delay.avg`; number, optional)
          - `key_frames_decoded_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.key_frames_decoded_fraction`; number, optional)
          - `packet_loss` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.packet_loss`; object, optional) — Cumulative packet loss distribution.
            - `10_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.packet_loss.10_or_greater_event_fraction`; number, optional)
            - `25_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.packet_loss.25_or_greater_event_fraction`; number, optional)
            - `50_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.packet_loss.50_or_greater_event_fraction`; number, optional)
            - `5_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.packet_loss.5_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.packet_loss.avg`; number, optional)
          - `quality_mos` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.quality_mos`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.quality_mos.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.quality_mos.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.quality_mos.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_consumer_cumulative.quality_mos.p90`; number, optional)
        - `video_producer` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer`; array of object, optional)
          - `bytes_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.bytes_sent`; number, optional)
          - `fir_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.fir_count`; number, optional)
          - `frame_height` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.frame_height`; number, optional)
          - `frame_width` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.frame_width`; number, optional)
          - `frames_encoded` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.frames_encoded`; number, optional)
          - `frames_per_second` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.frames_per_second`; number, optional)
          - `jitter` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.jitter`; number, optional)
          - `key_frames_encoded` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.key_frames_encoded`; number, optional)
          - `mid` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.mid`; string, optional)
          - `mos_quality` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.mos_quality`; number, optional)
          - `packets_lost` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.packets_lost`; number, optional)
          - `packets_sent` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.packets_sent`; number, optional)
          - `pli_count` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.pli_count`; number, optional)
          - `producer_id` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.producer_id`; string, optional)
          - `quality_limitation_durations` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.quality_limitation_durations`; object, optional)
            - `bandwidth` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.quality_limitation_durations.bandwidth`; number, optional)
            - `cpu` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.quality_limitation_durations.cpu`; number, optional)
            - `none` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.quality_limitation_durations.none`; number, optional)
            - `other` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.quality_limitation_durations.other`; number, optional)
          - `quality_limitation_reason` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.quality_limitation_reason`; string, optional)
            - one of `"cpu"`, `"bandwidth"`, `"none"`, `"other"`
          - `quality_limitation_resolution_changes` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.quality_limitation_resolution_changes`; number, optional)
          - `rtt` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.rtt`; number, optional)
          - `ssrc` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.ssrc`; number, optional)
          - `timestamp` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer.timestamp`; string, optional)
        - `video_producer_cumulative` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative`; object, optional) — Aggregated outbound (producer) video statistics for the session.
          - `frame_per_second` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_per_second`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_per_second.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_per_second.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_per_second.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_per_second.p90`; number, optional)
          - `frame_width` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_width`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_width.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_width.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_width.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.frame_width.p90`; number, optional)
          - `high_negative_feedback_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.high_negative_feedback_fraction`; number, optional)
          - `issues` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.issues`; object, optional)
            - `bandwidth_quality_limitation_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.issues.bandwidth_quality_limitation_fraction`; number, optional)
            - `cpu_quality_limitation_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.issues.cpu_quality_limitation_fraction`; number, optional)
            - `no_video_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.issues.no_video_fraction`; number, optional)
            - `poor_resolution_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.issues.poor_resolution_fraction`; number, optional)
            - `quality_limitation_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.issues.quality_limitation_fraction`; number, optional)
          - `key_frames_encoded_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.key_frames_encoded_fraction`; number, optional)
          - `packet_loss` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.packet_loss`; object, optional) — Cumulative packet loss distribution.
            - `10_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.packet_loss.10_or_greater_event_fraction`; number, optional)
            - `25_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.packet_loss.25_or_greater_event_fraction`; number, optional)
            - `50_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.packet_loss.50_or_greater_event_fraction`; number, optional)
            - `5_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.packet_loss.5_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.packet_loss.avg`; number, optional)
          - `quality_mos` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.quality_mos`; object, optional) — Distribution summary with average and percentiles.
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.quality_mos.avg`; number, optional)
            - `p50` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.quality_mos.p50`; number, optional)
            - `p75` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.quality_mos.p75`; number, optional)
            - `p90` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.quality_mos.p90`; number, optional)
          - `rtt` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.rtt`; object, optional) — Cumulative latency distribution (milliseconds-based thresholds).
            - `100ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.rtt.100ms_or_greater_event_fraction`; number, optional)
            - `250ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.rtt.250ms_or_greater_event_fraction`; number, optional)
            - `500ms_or_greater_event_fraction` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.rtt.500ms_or_greater_event_fraction`; number, optional)
            - `avg` (`GetParticipantDataFromPeerId.response.200.data.participant.peer_report.quality.video_producer_cumulative.rtt.avg`; number, optional)
    - `role` (`GetParticipantDataFromPeerId.response.200.data.participant.role`; string, optional) — Name of the preset associated with the participant.
    - `session_id` (`GetParticipantDataFromPeerId.response.200.data.participant.session_id`; string, optional)
      - format: `uuid`
    - `updated_at` (`GetParticipantDataFromPeerId.response.200.data.participant.updated_at`; string, optional) — timestamp when this participant's data was last updated.
    - `user_id` (`GetParticipantDataFromPeerId.response.200.data.participant.user_id`; string, optional) — User id for this participant.
- `success` (`GetParticipantDataFromPeerId.response.200.success`; boolean, optional)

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

- `error` (`GetParticipantDataFromPeerId.response.4XX.error`; object, required)
  - `code` (`GetParticipantDataFromPeerId.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`GetParticipantDataFromPeerId.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`GetParticipantDataFromPeerId.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`GetParticipantDataFromPeerId.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`GetParticipantDataFromPeerId.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`GetParticipantDataFromPeerId.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`GetParticipantDataFromPeerId.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`GetParticipantDataFromPeerId.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`GetParticipantDataFromPeerId.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/sessions/peers/methods/get/index.md
