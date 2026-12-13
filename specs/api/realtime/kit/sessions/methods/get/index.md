---
title: "Fetch details of a session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch details of a session

Path: API Reference › Realtime › Kit › Sessions

`GET /accounts/{account_id}/realtime/kit/{app_id}/sessions/{session_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/sessions/{session_id}`

Returns data of the given session ID including recording details.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`GetSessionDetails.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`GetSessionDetails.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `session_id` (`GetSessionDetails.path.session_id`; string, required) — ID of the session
  - format: `uuid`

## Query parameters

- `include_breakout_rooms` (`GetSessionDetails.query.include_breakout_rooms`; boolean, optional) — List all breakout rooms
  - default: `false`

## Code samples

### cf CLI

```cf
cf realtime kit sessions get <session-id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/sessions/$SESSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.sessions.getSessionDetails(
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
response = client.realtime_kit.sessions.get_session_details(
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
  response, err := client.RealtimeKit.Sessions.GetSessionDetails(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.SessionGetSessionDetailsParams{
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

Get details about a particular session

#### Example

```json
{
  "data": {
    "associated_id": "string",
    "breakout_rooms": [
      {
        "associated_id": "string",
        "breakout_rooms": [],
        "created_at": "string",
        "ended_at": "string",
        "id": "string",
        "live_participants": 0,
        "max_concurrent_participants": 0,
        "meeting_display_name": "string",
        "minutes_consumed": 0,
        "organization_id": "string",
        "started_at": "string",
        "status": "LIVE",
        "type": "meeting",
        "updated_at": "string"
      }
    ],
    "created_at": "string",
    "ended_at": "string",
    "id": "string",
    "live_participants": 0,
    "max_concurrent_participants": 0,
    "meeting_display_name": "string",
    "minutes_consumed": 0,
    "organization_id": "string",
    "started_at": "string",
    "status": "LIVE",
    "type": "meeting",
    "updated_at": "string"
  },
  "success": true
}
```

- `data` (`GetSessionDetails.response.200.data`; object, optional)
  - `associated_id` (`GetSessionDetails.response.200.data.associated_id`; string, required) — ID of the meeting this session is associated with. In the case of V2 meetings, it is always a UUID. In V1 meetings, it is a room name of the form `abcdef-ghijkl`
  - `created_at` (`GetSessionDetails.response.200.data.created_at`; string, required) — timestamp when session created
  - `id` (`GetSessionDetails.response.200.data.id`; string, required) — ID of the session
  - `live_participants` (`GetSessionDetails.response.200.data.live_participants`; number, required) — number of participants currently in the session
  - `max_concurrent_participants` (`GetSessionDetails.response.200.data.max_concurrent_participants`; number, required) — number of maximum participants that were in the session
  - `meeting_display_name` (`GetSessionDetails.response.200.data.meeting_display_name`; string, required) — Title of the meeting this session belongs to
  - `minutes_consumed` (`GetSessionDetails.response.200.data.minutes_consumed`; number, required) — number of minutes consumed since the session started
  - `organization_id` (`GetSessionDetails.response.200.data.organization_id`; string, required) — App id that hosted this session
  - `started_at` (`GetSessionDetails.response.200.data.started_at`; string, required) — timestamp when session started
  - `status` (`GetSessionDetails.response.200.data.status`; string, required) — current status of session
    - one of `"LIVE"`, `"ENDED"`
  - `type` (`GetSessionDetails.response.200.data.type`; string, required) — type of session
    - one of `"meeting"`, `"livestream"`, `"participant"`
  - `updated_at` (`GetSessionDetails.response.200.data.updated_at`; string, required) — timestamp when session was last updated
  - `breakout_rooms` (`GetSessionDetails.response.200.data.breakout_rooms`; array of object, optional)
    - `associated_id` (`GetSessionDetails.response.200.data.breakout_rooms.associated_id`; string, required) — ID of the meeting this session is associated with. In the case of V2 meetings, it is always a UUID. In V1 meetings, it is a room name of the form `abcdef-ghijkl`
    - `created_at` (`GetSessionDetails.response.200.data.breakout_rooms.created_at`; string, required) — timestamp when session created
    - `id` (`GetSessionDetails.response.200.data.breakout_rooms.id`; string, required) — ID of the session
    - `live_participants` (`GetSessionDetails.response.200.data.breakout_rooms.live_participants`; number, required) — number of participants currently in the session
    - `max_concurrent_participants` (`GetSessionDetails.response.200.data.breakout_rooms.max_concurrent_participants`; number, required) — number of maximum participants that were in the session
    - `meeting_display_name` (`GetSessionDetails.response.200.data.breakout_rooms.meeting_display_name`; string, required) — Title of the meeting this session belongs to
    - `minutes_consumed` (`GetSessionDetails.response.200.data.breakout_rooms.minutes_consumed`; number, required) — number of minutes consumed since the session started
    - `organization_id` (`GetSessionDetails.response.200.data.breakout_rooms.organization_id`; string, required) — App id that hosted this session
    - `started_at` (`GetSessionDetails.response.200.data.breakout_rooms.started_at`; string, required) — timestamp when session started
    - `status` (`GetSessionDetails.response.200.data.breakout_rooms.status`; string, required) — current status of session
      - one of `"LIVE"`, `"ENDED"`
    - `type` (`GetSessionDetails.response.200.data.breakout_rooms.type`; string, required) — type of session
      - one of `"meeting"`, `"livestream"`, `"participant"`
    - `updated_at` (`GetSessionDetails.response.200.data.breakout_rooms.updated_at`; string, required) — timestamp when session was last updated
    - `breakout_rooms` (`GetSessionDetails.response.200.data.breakout_rooms.breakout_rooms`; array of realtimekit\_ActiveSession, optional)
    - `ended_at` (`GetSessionDetails.response.200.data.breakout_rooms.ended_at`; string, optional, nullable) — timestamp when session ended
  - `ended_at` (`GetSessionDetails.response.200.data.ended_at`; string, optional, nullable) — timestamp when session ended
- `success` (`GetSessionDetails.response.200.success`; boolean, optional)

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

- `error` (`GetSessionDetails.response.4XX.error`; object, required)
  - `code` (`GetSessionDetails.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`GetSessionDetails.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`GetSessionDetails.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`GetSessionDetails.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`GetSessionDetails.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`GetSessionDetails.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`GetSessionDetails.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`GetSessionDetails.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`GetSessionDetails.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/sessions/methods/get/index.md
