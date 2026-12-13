---
title: "Fetch details of a participant"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch details of a participant

Path: API Reference › Realtime › Kit › Sessions › Participants

`GET /accounts/{account_id}/realtime/kit/{app_id}/sessions/{session_id}/participants/{participant_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/sessions/{session_id}/participants/{participant_id}`

Returns details of the given participant ID for the given session ID. Use the peer report endpoint to retrieve call statistics.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`GetParticipantDetails.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`GetParticipantDetails.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `participant_id` (`GetParticipantDetails.path.participant_id`; string, required) — ID of the participant
  - format: `uuid`
- `session_id` (`GetParticipantDetails.path.session_id`; string, required) — ID of the session
  - format: `uuid`

## Query parameters

- `include_peer_events` (`GetParticipantDetails.query.include_peer_events`; boolean, optional) — if true, response includes all the peer events of participant.
  - default: `false`

## Code samples

### cf CLI

```cf
cf realtime kit sessions participants get <participant-id> \
    --app-id <app-id> \
    --session-id <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/sessions/$SESSION_ID/participants/$PARTICIPANT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.sessions.getSessionParticipantDetails(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
    session_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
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
response = client.realtime_kit.sessions.get_session_participant_details(
    participant_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  response, err := client.RealtimeKit.Sessions.GetSessionParticipantDetails(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.SessionGetSessionParticipantDetailsParams{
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

Returns details of a participant.

#### Example

```json
{
  "data": {
    "participant": {
      "created_at": "string",
      "custom_participant_id": "string",
      "display_name": "string",
      "duration": 0,
      "id": "string",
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
      "preset_name": "string",
      "updated_at": "string",
      "user_id": "string"
    }
  },
  "success": true
}
```

- `data` (`GetParticipantDetails.response.200.data`; object, optional)
  - `participant` (`GetParticipantDetails.response.200.data.participant`; object, optional)
    - `created_at` (`GetParticipantDetails.response.200.data.participant.created_at`; string, optional) — timestamp when this participant was created.
    - `custom_participant_id` (`GetParticipantDetails.response.200.data.participant.custom_participant_id`; string, optional) — ID passed by client to create this participant.
    - `display_name` (`GetParticipantDetails.response.200.data.participant.display_name`; string, optional) — Display name of participant when joining the session.
    - `duration` (`GetParticipantDetails.response.200.data.participant.duration`; number, optional) — number of minutes for which the participant was in the session.
    - `id` (`GetParticipantDetails.response.200.data.participant.id`; string, optional) — Participant ID. This maps to the corresponding peerId.
    - `joined_at` (`GetParticipantDetails.response.200.data.participant.joined_at`; string, optional) — timestamp at which participant joined the session.
    - `left_at` (`GetParticipantDetails.response.200.data.participant.left_at`; string, optional) — timestamp at which participant left the session.
    - `peer_events` (`GetParticipantDetails.response.200.data.participant.peer_events`; array of object, optional) — Connection lifecycle events for the participant's peer. Only included when `include_peer_events` is true.
      - `created_at` (`GetParticipantDetails.response.200.data.participant.peer_events.created_at`; string, optional) — Timestamp when this peer event was created.
      - `event_name` (`GetParticipantDetails.response.200.data.participant.peer_events.event_name`; string, optional) — Name of the peer event.
        - one of `"PEER_CREATED"`, `"PEER_JOINING"`, `"PEER_LEAVING"`
      - `id` (`GetParticipantDetails.response.200.data.participant.peer_events.id`; string, optional) — ID of the peer event.
      - `minutes_consumed` (`GetParticipantDetails.response.200.data.participant.peer_events.minutes_consumed`; number, optional) — Minutes consumed attributed to this event.
      - `participant_id` (`GetParticipantDetails.response.200.data.participant.peer_events.participant_id`; string, optional, nullable) — ID of the participant this event belongs to.
      - `peer_id` (`GetParticipantDetails.response.200.data.participant.peer_events.peer_id`; string, optional) — Peer ID this event belongs to.
      - `preset_view_type` (`GetParticipantDetails.response.200.data.participant.peer_events.preset_view_type`; string, optional, nullable) — View type of the preset associated with the peer.
        - one of `"GROUP_CALL"`, `"WEBINAR"`, `"AUDIO_ROOM"`, `"LIVESTREAM"`, `"CHAT"`
      - `session_id` (`GetParticipantDetails.response.200.data.participant.peer_events.session_id`; string, optional, nullable) — ID of the session this event belongs to.
      - `socket_session_id` (`GetParticipantDetails.response.200.data.participant.peer_events.socket_session_id`; string, optional, nullable) — ID of the socket session associated with this event.
      - `updated_at` (`GetParticipantDetails.response.200.data.participant.peer_events.updated_at`; string, optional) — Timestamp when this peer event was last updated.
    - `preset_name` (`GetParticipantDetails.response.200.data.participant.preset_name`; string, optional) — Name of the preset associated with the participant.
    - `updated_at` (`GetParticipantDetails.response.200.data.participant.updated_at`; string, optional) — timestamp when this participant's data was last updated.
    - `user_id` (`GetParticipantDetails.response.200.data.participant.user_id`; string, optional) — User id for this participant.
- `success` (`GetParticipantDetails.response.200.success`; boolean, optional)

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

- `error` (`GetParticipantDetails.response.4XX.error`; object, required)
  - `code` (`GetParticipantDetails.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`GetParticipantDetails.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`GetParticipantDetails.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`GetParticipantDetails.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`GetParticipantDetails.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`GetParticipantDetails.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`GetParticipantDetails.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`GetParticipantDetails.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`GetParticipantDetails.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/sessions/participants/methods/get/index.md
