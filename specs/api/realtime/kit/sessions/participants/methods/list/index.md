---
title: "Fetch participants list of a session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch participants list of a session

Path: API Reference › Realtime › Kit › Sessions › Participants

`GET /accounts/{account_id}/realtime/kit/{app_id}/sessions/{session_id}/participants`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/sessions/{session_id}/participants`

Returns a list of participants for the given session ID.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`GetSessionParticipants.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`GetSessionParticipants.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `session_id` (`GetSessionParticipants.path.session_id`; string, required) — ID of the session
  - format: `uuid`

## Query parameters

- `search` (`GetSessionParticipants.query.search`; string, optional) — The search query string. You can search using participant ID, custom participant ID, or display name.
- `page_no` (`GetSessionParticipants.query.page_no`; number, optional) — The page number from which you want your page search results to be displayed.
  - minimum: `0`
- `per_page` (`GetSessionParticipants.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `200` · minimum: `1` · default: `25`
- `sort_order` (`GetSessionParticipants.query.sort_order`; string, optional)
  - one of `"ASC"`, `"DESC"`
- `sort_by` (`GetSessionParticipants.query.sort_by`; string, optional)
  - one of `"joinedAt"`, `"duration"`
- `include_peer_events` (`GetSessionParticipants.query.include_peer_events`; boolean, optional) — if true, response includes all the peer events of participants.
  - default: `false`
- `view` (`GetSessionParticipants.query.view`; string, optional) — In breakout room sessions, the view parameter can be set to `raw` for session specific duration for participants or `consolidated` to accumulate breakout room durations.
  - one of `"raw"`, `"consolidated"` · default: `"raw"`

## Code samples

### cf CLI

```cf
cf realtime kit sessions participants list \
    --app-id <app-id> \
    --session-id <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/sessions/$SESSION_ID/participants \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.sessions.getSessionParticipants(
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
response = client.realtime_kit.sessions.get_session_participants(
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  response, err := client.RealtimeKit.Sessions.GetSessionParticipants(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.SessionGetSessionParticipantsParams{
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

Get participants list of a particular session

#### Example

```json
{
  "data": {
    "participants": [
      {
        "created_at": "2023-02-01T10:51:08.039Z",
        "custom_participant_id": "83qi0i",
        "display_name": "Mark",
        "duration": 5.8097,
        "id": "005f4e0c-4d08-4d4e-a391-a76be75cd296",
        "joined_at": "2023-02-01T10:51:08.030Z",
        "left_at": "2023-02-01T10:56:56.612Z",
        "preset_name": "webinar_participant",
        "updated_at": "2023-02-01T10:56:56.618Z",
        "user_id": "0a08343d-a9dc-45f0-9feb-6a64afcc4f81"
      },
      {
        "created_at": "2023-02-01T10:50:36.853Z",
        "custom_participant_id": "3uggr",
        "display_name": "Henry",
        "duration": 6.9263,
        "id": "51fdf95f-d893-471a-922b-7db7adb14453",
        "joined_at": "2023-02-01T10:50:36.846Z\"",
        "left_at": "2023-02-01T10:57:32.424Z",
        "preset_name": "webinar_participant",
        "updated_at": "2023-02-01T10:57:32.431Z",
        "user_id": "85e7f0fd-7c16-45e9-9d68-f17ef007c4eb"
      }
    ]
  },
  "success": true
}
```

- `data` (`GetSessionParticipants.response.200.data`; object, optional)
  - `participants` (`GetSessionParticipants.response.200.data.participants`; array of object, optional)
    - `created_at` (`GetSessionParticipants.response.200.data.participants.created_at`; string, optional) — timestamp when this participant was created.
    - `custom_participant_id` (`GetSessionParticipants.response.200.data.participants.custom_participant_id`; string, optional) — ID passed by client to create this participant.
    - `display_name` (`GetSessionParticipants.response.200.data.participants.display_name`; string, optional) — Display name of participant when joining the session.
    - `duration` (`GetSessionParticipants.response.200.data.participants.duration`; number, optional) — number of minutes for which the participant was in the session.
    - `id` (`GetSessionParticipants.response.200.data.participants.id`; string, optional) — Participant ID. This maps to the corresponding peerId.
    - `joined_at` (`GetSessionParticipants.response.200.data.participants.joined_at`; string, optional) — timestamp at which participant joined the session.
    - `left_at` (`GetSessionParticipants.response.200.data.participants.left_at`; string, optional) — timestamp at which participant left the session.
    - `peer_events` (`GetSessionParticipants.response.200.data.participants.peer_events`; array of object, optional) — Connection lifecycle events for the participant's peer. Only included when `include_peer_events` is true.
      - `created_at` (`GetSessionParticipants.response.200.data.participants.peer_events.created_at`; string, optional) — Timestamp when this peer event was created.
      - `event_name` (`GetSessionParticipants.response.200.data.participants.peer_events.event_name`; string, optional) — Name of the peer event.
        - one of `"PEER_CREATED"`, `"PEER_JOINING"`, `"PEER_LEAVING"`
      - `id` (`GetSessionParticipants.response.200.data.participants.peer_events.id`; string, optional) — ID of the peer event.
      - `minutes_consumed` (`GetSessionParticipants.response.200.data.participants.peer_events.minutes_consumed`; number, optional) — Minutes consumed attributed to this event.
      - `participant_id` (`GetSessionParticipants.response.200.data.participants.peer_events.participant_id`; string, optional, nullable) — ID of the participant this event belongs to.
      - `peer_id` (`GetSessionParticipants.response.200.data.participants.peer_events.peer_id`; string, optional) — Peer ID this event belongs to.
      - `preset_view_type` (`GetSessionParticipants.response.200.data.participants.peer_events.preset_view_type`; string, optional, nullable) — View type of the preset associated with the peer.
        - one of `"GROUP_CALL"`, `"WEBINAR"`, `"AUDIO_ROOM"`, `"LIVESTREAM"`, `"CHAT"`
      - `session_id` (`GetSessionParticipants.response.200.data.participants.peer_events.session_id`; string, optional, nullable) — ID of the session this event belongs to.
      - `socket_session_id` (`GetSessionParticipants.response.200.data.participants.peer_events.socket_session_id`; string, optional, nullable) — ID of the socket session associated with this event.
      - `updated_at` (`GetSessionParticipants.response.200.data.participants.peer_events.updated_at`; string, optional) — Timestamp when this peer event was last updated.
    - `preset_name` (`GetSessionParticipants.response.200.data.participants.preset_name`; string, optional) — Name of the preset associated with the participant.
    - `updated_at` (`GetSessionParticipants.response.200.data.participants.updated_at`; string, optional) — timestamp when this participant's data was last updated.
    - `user_id` (`GetSessionParticipants.response.200.data.participants.user_id`; string, optional) — User id for this participant.
- `success` (`GetSessionParticipants.response.200.success`; boolean, optional)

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

- `error` (`GetSessionParticipants.response.4XX.error`; object, required)
  - `code` (`GetSessionParticipants.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`GetSessionParticipants.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`GetSessionParticipants.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`GetSessionParticipants.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`GetSessionParticipants.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`GetSessionParticipants.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`GetSessionParticipants.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`GetSessionParticipants.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`GetSessionParticipants.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/sessions/participants/methods/list/index.md
