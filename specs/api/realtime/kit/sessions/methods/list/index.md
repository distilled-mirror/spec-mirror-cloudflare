---
title: "Fetch all sessions of an App"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch all sessions of an App

Path: API Reference › Realtime › Kit › Sessions

`GET /accounts/{account_id}/realtime/kit/{app_id}/sessions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/sessions`

Returns details of all sessions of an App.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`GetSessions.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`GetSessions.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Query parameters

- `page_no` (`GetSessions.query.page_no`; number, optional) — The page number from which you want your page search results to be displayed.
  - minimum: `0`
- `per_page` (`GetSessions.query.per_page`; number, optional) — Number of results per page
  - minimum: `0`
- `sort_by` (`GetSessions.query.sort_by`; string, optional)
  - one of `"minutesConsumed"`, `"createdAt"`
- `sort_order` (`GetSessions.query.sort_order`; string, optional)
  - one of `"ASC"`, `"DESC"`
- `start_time` (`GetSessions.query.start_time`; string, optional) — The start time range for which you want to retrieve the meetings. The time must be specified in ISO format.
  - format: `date-time`
- `end_time` (`GetSessions.query.end_time`; string, optional) — The end time range for which you want to retrieve the meetings. The time must be specified in ISO format.
  - format: `date-time`
- `participants` (`GetSessions.query.participants`; string, optional)
  - example: `"1:10"`
- `status` (`GetSessions.query.status`; string, optional)
  - one of `"LIVE"`, `"ENDED"`
- `search` (`GetSessions.query.search`; string, optional) — Search string that matches sessions based on meeting title, meeting ID, and session ID
- `associated_id` (`GetSessions.query.associated_id`; string, optional) — ID of the meeting that sessions should be associated with
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf realtime kit sessions list \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/sessions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.sessions.getSessions(
  '14a396e7-ca44-4937-bf1f-050a69118543',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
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
response = client.realtime_kit.sessions.get_sessions(
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  response, err := client.RealtimeKit.Sessions.GetSessions(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.SessionGetSessionsParams{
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

Get all sessions success response

#### Example

```json
{
  "data": {
    "sessions": [
      {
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
      }
    ]
  },
  "paging": {
    "end_offset": 0,
    "start_offset": 0,
    "total_count": 0
  },
  "success": true
}
```

- `data` (`GetSessions.response.200.data`; object, optional)
  - `sessions` (`GetSessions.response.200.data.sessions`; array of object, optional)
    - `associated_id` (`GetSessions.response.200.data.sessions.associated_id`; string, required) — ID of the meeting this session is associated with. In the case of V2 meetings, it is always a UUID. In V1 meetings, it is a room name of the form `abcdef-ghijkl`
    - `created_at` (`GetSessions.response.200.data.sessions.created_at`; string, required) — timestamp when session created
    - `id` (`GetSessions.response.200.data.sessions.id`; string, required) — ID of the session
    - `live_participants` (`GetSessions.response.200.data.sessions.live_participants`; number, required) — number of participants currently in the session
    - `max_concurrent_participants` (`GetSessions.response.200.data.sessions.max_concurrent_participants`; number, required) — number of maximum participants that were in the session
    - `meeting_display_name` (`GetSessions.response.200.data.sessions.meeting_display_name`; string, required) — Title of the meeting this session belongs to
    - `minutes_consumed` (`GetSessions.response.200.data.sessions.minutes_consumed`; number, required) — number of minutes consumed since the session started
    - `organization_id` (`GetSessions.response.200.data.sessions.organization_id`; string, required) — App id that hosted this session
    - `started_at` (`GetSessions.response.200.data.sessions.started_at`; string, required) — timestamp when session started
    - `status` (`GetSessions.response.200.data.sessions.status`; string, required) — current status of session
      - one of `"LIVE"`, `"ENDED"`
    - `type` (`GetSessions.response.200.data.sessions.type`; string, required) — type of session
      - one of `"meeting"`, `"livestream"`, `"participant"`
    - `updated_at` (`GetSessions.response.200.data.sessions.updated_at`; string, required) — timestamp when session was last updated
    - `breakout_rooms` (`GetSessions.response.200.data.sessions.breakout_rooms`; array of object, optional)
      - `associated_id` (`GetSessions.response.200.data.sessions.breakout_rooms.associated_id`; string, required) — ID of the meeting this session is associated with. In the case of V2 meetings, it is always a UUID. In V1 meetings, it is a room name of the form `abcdef-ghijkl`
      - `created_at` (`GetSessions.response.200.data.sessions.breakout_rooms.created_at`; string, required) — timestamp when session created
      - `id` (`GetSessions.response.200.data.sessions.breakout_rooms.id`; string, required) — ID of the session
      - `live_participants` (`GetSessions.response.200.data.sessions.breakout_rooms.live_participants`; number, required) — number of participants currently in the session
      - `max_concurrent_participants` (`GetSessions.response.200.data.sessions.breakout_rooms.max_concurrent_participants`; number, required) — number of maximum participants that were in the session
      - `meeting_display_name` (`GetSessions.response.200.data.sessions.breakout_rooms.meeting_display_name`; string, required) — Title of the meeting this session belongs to
      - `minutes_consumed` (`GetSessions.response.200.data.sessions.breakout_rooms.minutes_consumed`; number, required) — number of minutes consumed since the session started
      - `organization_id` (`GetSessions.response.200.data.sessions.breakout_rooms.organization_id`; string, required) — App id that hosted this session
      - `started_at` (`GetSessions.response.200.data.sessions.breakout_rooms.started_at`; string, required) — timestamp when session started
      - `status` (`GetSessions.response.200.data.sessions.breakout_rooms.status`; string, required) — current status of session
        - one of `"LIVE"`, `"ENDED"`
      - `type` (`GetSessions.response.200.data.sessions.breakout_rooms.type`; string, required) — type of session
        - one of `"meeting"`, `"livestream"`, `"participant"`
      - `updated_at` (`GetSessions.response.200.data.sessions.breakout_rooms.updated_at`; string, required) — timestamp when session was last updated
      - `breakout_rooms` (`GetSessions.response.200.data.sessions.breakout_rooms.breakout_rooms`; array of realtimekit\_ActiveSession, optional)
      - `ended_at` (`GetSessions.response.200.data.sessions.breakout_rooms.ended_at`; string, optional, nullable) — timestamp when session ended
    - `ended_at` (`GetSessions.response.200.data.sessions.ended_at`; string, optional, nullable) — timestamp when session ended
- `paging` (`GetSessions.response.200.paging`; object, optional)
  - `end_offset` (`GetSessions.response.200.paging.end_offset`; number, optional)
  - `start_offset` (`GetSessions.response.200.paging.start_offset`; number, optional)
  - `total_count` (`GetSessions.response.200.paging.total_count`; number, optional)
    - minimum: `0`
- `success` (`GetSessions.response.200.success`; boolean, optional)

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

- `error` (`GetSessions.response.4XX.error`; object, required)
  - `code` (`GetSessions.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`GetSessions.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`GetSessions.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`GetSessions.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`GetSessions.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`GetSessions.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`GetSessions.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`GetSessions.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`GetSessions.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/sessions/methods/list/index.md
