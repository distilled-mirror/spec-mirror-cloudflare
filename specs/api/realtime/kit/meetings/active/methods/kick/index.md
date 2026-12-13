---
title: "Kick participants from an active session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Kick participants from an active session

Path: API Reference › Realtime › Kit › Meetings › Active

`POST /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/kick`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/kick`

Kicks one or more participants from an active session using their participant IDs. Every connection of each participant is removed from the session.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`KickPartcipants.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`KickPartcipants.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`KickPartcipants.path.meeting_id`; string, required) — ID of the meeting

## Request body

_Required._

Request body for kicking participants from an active session.

- `participant_ids` (`KickPartcipants.participant_ids`; array of string, required) — IDs of the participants to kick, as returned when the participants were added to the meeting.
  - format: `uuid`

## Example request

```json
{
  "participant_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ]
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings active kick <meeting-id> \
    --app-id <app-id> \
    --participant-ids <participant-ids>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/active-session/kick \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"participant_ids":["<value>"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.activeSession.kickParticipants('meeting_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
  participant_ids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'],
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
response = client.realtime_kit.active_session.kick_participants(
    meeting_id="meeting_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    participant_ids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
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
  response, err := client.RealtimeKit.ActiveSession.KickParticipants(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "meeting_id",
    realtime_kit.ActiveSessionKickParticipantsParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      ParticipantIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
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

Kick participants success response

#### Example

```json
{
  "data": {
    "action": "kick",
    "participants": [
      {
        "id": "005f4e0c-4d08-4d4e-a391-a76be75cd296"
      }
    ]
  },
  "success": true
}
```

- `data` (`KickPartcipants.response.200.data`; object, optional)
  - `action` (`KickPartcipants.response.200.data.action`; string, optional)
    - one of `"kick"`
  - `participants` (`KickPartcipants.response.200.data.participants`; array of object, optional) — Participants the kick was requested for.
    - `id` (`KickPartcipants.response.200.data.participants.id`; string, required) — ID of the participant
- `success` (`KickPartcipants.response.200.success`; boolean, optional)

### 400

The meeting ID is not a valid UUID, or `participant_ids` is missing, empty or contains an invalid UUID.

#### Example

```json
{
  "error": {
    "code": 400,
    "details": [
      {
        "code": "invalid_format",
        "field": "meeting_id",
        "location": "path",
        "message": "Invalid GUID"
      }
    ],
    "message": "Request validation failed"
  },
  "success": false
}
```

- `error` (`KickPartcipants.response.400.error`; object, required)
  - `code` (`KickPartcipants.response.400.error.code`; number, required) — HTTP status code of the error.
  - `message` (`KickPartcipants.response.400.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`KickPartcipants.response.400.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`KickPartcipants.response.400.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`KickPartcipants.response.400.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`KickPartcipants.response.400.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`KickPartcipants.response.400.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`KickPartcipants.response.400.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`KickPartcipants.response.400.success`; boolean, required) — Success status of the request.
  - default: `false`

### 401

The app does not exist in the account.

#### Example

```json
{
  "error": {
    "code": 401,
    "message": "app not found"
  },
  "success": false
}
```

- `error` (`KickPartcipants.response.401.error`; object, required)
  - `code` (`KickPartcipants.response.401.error.code`; number, required) — HTTP status code of the error.
  - `message` (`KickPartcipants.response.401.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`KickPartcipants.response.401.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`KickPartcipants.response.401.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`KickPartcipants.response.401.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`KickPartcipants.response.401.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`KickPartcipants.response.401.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`KickPartcipants.response.401.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`KickPartcipants.response.401.success`; boolean, required) — Success status of the request.
  - default: `false`

### 404

The meeting does not exist in the app, or the meeting has no active session.

#### Example

```json
{
  "error": {
    "code": 404,
    "message": "No active session found for meeting id: 6bf2b8be-04dd-4191-b602-1128921a306b"
  },
  "success": false
}
```

- `error` (`KickPartcipants.response.404.error`; object, required)
  - `code` (`KickPartcipants.response.404.error.code`; number, required) — HTTP status code of the error.
  - `message` (`KickPartcipants.response.404.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`KickPartcipants.response.404.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`KickPartcipants.response.404.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`KickPartcipants.response.404.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`KickPartcipants.response.404.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`KickPartcipants.response.404.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`KickPartcipants.response.404.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`KickPartcipants.response.404.success`; boolean, required) — Success status of the request.
  - default: `false`

### 500

The action could not be applied to the active session, for example because its room no longer exists.

#### Example

```json
{
  "error": {
    "code": 500,
    "message": "Internal Server Error"
  },
  "success": false
}
```

- `error` (`KickPartcipants.response.500.error`; object, required)
  - `code` (`KickPartcipants.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`KickPartcipants.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`KickPartcipants.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`KickPartcipants.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`KickPartcipants.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`KickPartcipants.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`KickPartcipants.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`KickPartcipants.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`KickPartcipants.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/active/methods/kick/index.md
