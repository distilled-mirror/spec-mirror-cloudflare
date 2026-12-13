---
title: "Fetch details of an active session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch details of an active session

Path: API Reference › Realtime › Kit › Meetings › Active

`GET /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session`

Returns details of an ongoing active session for the given meeting ID.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`GetActiveSession.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`GetActiveSession.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`GetActiveSession.path.meeting_id`; string, required) — ID of the meeting

## Code samples

### cf CLI

```cf
cf realtime kit meetings active get <meeting-id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/active-session \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.activeSession.getActiveSession('meeting_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
});

console.log(response.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.active_session.get_active_session(
    meeting_id="meeting_id",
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
  response, err := client.RealtimeKit.ActiveSession.GetActiveSession(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "meeting_id",
    realtime_kit.ActiveSessionGetActiveSessionParams{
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

Active Session Success response

#### Example

```json
{
  "data": {
    "associated_id": "6bf2b8be-04dd-4191-b602-1128921a306b",
    "created_at": "2022-01-12T14:21:34.398Z",
    "ended_at": null,
    "id": "813432c7-3c5a-45e2-9acf-eef7061c7584",
    "live_participants": 1,
    "max_concurrent_participants": 2,
    "meeting_display_name": "Test Meeting",
    "minutes_consumed": 2.3434,
    "organization_id": "",
    "started_at": "2022-01-12T14:21:34.388Z",
    "status": "LIVE",
    "type": "meeting",
    "updated_at": "2022-01-12T14:26:00.784Z"
  },
  "success": true
}
```

- `data` (`GetActiveSession.response.200.data`; object, optional)
  - `associated_id` (`GetActiveSession.response.200.data.associated_id`; string, required) — ID of the meeting this session is associated with. In the case of V2 meetings, it is always a UUID. In V1 meetings, it is a room name of the form `abcdef-ghijkl`
  - `created_at` (`GetActiveSession.response.200.data.created_at`; string, required) — timestamp when session created
  - `id` (`GetActiveSession.response.200.data.id`; string, required) — ID of the session
  - `live_participants` (`GetActiveSession.response.200.data.live_participants`; number, required) — number of participants currently in the session
  - `max_concurrent_participants` (`GetActiveSession.response.200.data.max_concurrent_participants`; number, required) — number of maximum participants that were in the session
  - `meeting_display_name` (`GetActiveSession.response.200.data.meeting_display_name`; string, required) — Title of the meeting this session belongs to
  - `minutes_consumed` (`GetActiveSession.response.200.data.minutes_consumed`; number, required) — number of minutes consumed since the session started
  - `organization_id` (`GetActiveSession.response.200.data.organization_id`; string, required) — App id that hosted this session
  - `started_at` (`GetActiveSession.response.200.data.started_at`; string, required) — timestamp when session started
  - `status` (`GetActiveSession.response.200.data.status`; string, required) — current status of session
    - one of `"LIVE"`, `"ENDED"`
  - `type` (`GetActiveSession.response.200.data.type`; string, required) — type of session
    - one of `"meeting"`, `"livestream"`, `"participant"`
  - `updated_at` (`GetActiveSession.response.200.data.updated_at`; string, required) — timestamp when session was last updated
  - `breakout_rooms` (`GetActiveSession.response.200.data.breakout_rooms`; array of object, optional)
    - `associated_id` (`GetActiveSession.response.200.data.breakout_rooms.associated_id`; string, required) — ID of the meeting this session is associated with. In the case of V2 meetings, it is always a UUID. In V1 meetings, it is a room name of the form `abcdef-ghijkl`
    - `created_at` (`GetActiveSession.response.200.data.breakout_rooms.created_at`; string, required) — timestamp when session created
    - `id` (`GetActiveSession.response.200.data.breakout_rooms.id`; string, required) — ID of the session
    - `live_participants` (`GetActiveSession.response.200.data.breakout_rooms.live_participants`; number, required) — number of participants currently in the session
    - `max_concurrent_participants` (`GetActiveSession.response.200.data.breakout_rooms.max_concurrent_participants`; number, required) — number of maximum participants that were in the session
    - `meeting_display_name` (`GetActiveSession.response.200.data.breakout_rooms.meeting_display_name`; string, required) — Title of the meeting this session belongs to
    - `minutes_consumed` (`GetActiveSession.response.200.data.breakout_rooms.minutes_consumed`; number, required) — number of minutes consumed since the session started
    - `organization_id` (`GetActiveSession.response.200.data.breakout_rooms.organization_id`; string, required) — App id that hosted this session
    - `started_at` (`GetActiveSession.response.200.data.breakout_rooms.started_at`; string, required) — timestamp when session started
    - `status` (`GetActiveSession.response.200.data.breakout_rooms.status`; string, required) — current status of session
      - one of `"LIVE"`, `"ENDED"`
    - `type` (`GetActiveSession.response.200.data.breakout_rooms.type`; string, required) — type of session
      - one of `"meeting"`, `"livestream"`, `"participant"`
    - `updated_at` (`GetActiveSession.response.200.data.breakout_rooms.updated_at`; string, required) — timestamp when session was last updated
    - `breakout_rooms` (`GetActiveSession.response.200.data.breakout_rooms.breakout_rooms`; array of realtimekit\_ActiveSession, optional)
    - `ended_at` (`GetActiveSession.response.200.data.breakout_rooms.ended_at`; string, optional, nullable) — timestamp when session ended
  - `ended_at` (`GetActiveSession.response.200.data.ended_at`; string, optional, nullable) — timestamp when session ended
- `success` (`GetActiveSession.response.200.success`; boolean, optional)

### 404

Active Session is not found for the given meetingId

#### Example

```json
{
  "error": {
    "code": 404,
    "message": "No active session found for meeting_id 6bf2b8be-04dd-4191-b602-1128921a306b"
  },
  "success": false
}
```

- `error` (`GetActiveSession.response.404.error`; object, required)
  - `code` (`GetActiveSession.response.404.error.code`; number, required) — HTTP status code of the error.
  - `message` (`GetActiveSession.response.404.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`GetActiveSession.response.404.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`GetActiveSession.response.404.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`GetActiveSession.response.404.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`GetActiveSession.response.404.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`GetActiveSession.response.404.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`GetActiveSession.response.404.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`GetActiveSession.response.404.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/active/methods/get/index.md
