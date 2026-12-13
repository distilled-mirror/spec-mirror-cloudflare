---
title: "Mute participants of an active session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Mute participants of an active session

Path: API Reference › Realtime › Kit › Meetings › Active

`POST /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/mute`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/mute`

Mutes the microphone of one or more participants of an active session using their participant IDs.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`MuteParticipants.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`MuteParticipants.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`MuteParticipants.path.meeting_id`; string, required) — ID of the meeting

## Request body

_Required._

Request body for muting participants in an active session.

- `participant_ids` (`MuteParticipants.participant_ids`; array of string, required) — IDs of the participants to mute, as returned when the participants were added to the meeting.

## Example request

```json
{
  "participant_ids": [
    "string"
  ]
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings active mute <meeting-id> \
    --app-id <app-id> \
    --participant-ids <participant-ids>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/active-session/mute \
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

const response = await client.realtimeKit.activeSession.muteParticipants('meeting_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
  participant_ids: ['string'],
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
response = client.realtime_kit.active_session.mute_participants(
    meeting_id="meeting_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    participant_ids=["string"],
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
  response, err := client.RealtimeKit.ActiveSession.MuteParticipants(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "meeting_id",
    realtime_kit.ActiveSessionMuteParticipantsParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      ParticipantIDs: cloudflare.F([]string{"string"}),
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

Mute one or more participants of a meeting

#### Example

```json
{
  "data": {
    "action": "mute",
    "participants": [
      {
        "id": "005f4e0c-4d08-4d4e-a391-a76be75cd296"
      }
    ]
  },
  "success": true
}
```

- `data` (`MuteParticipants.response.200.data`; object, optional)
  - `action` (`MuteParticipants.response.200.data.action`; string, optional)
    - one of `"mute"`
  - `participants` (`MuteParticipants.response.200.data.participants`; array of object, optional) — Participants the mute was requested for.
    - `id` (`MuteParticipants.response.200.data.participants.id`; string, required) — ID of the participant
- `success` (`MuteParticipants.response.200.success`; boolean, optional)

### 400

The meeting ID is not a valid UUID, or `participant_ids` is missing, empty or not an array of strings.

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

- `error` (`MuteParticipants.response.400.error`; object, required)
  - `code` (`MuteParticipants.response.400.error.code`; number, required) — HTTP status code of the error.
  - `message` (`MuteParticipants.response.400.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`MuteParticipants.response.400.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`MuteParticipants.response.400.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`MuteParticipants.response.400.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`MuteParticipants.response.400.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`MuteParticipants.response.400.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`MuteParticipants.response.400.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`MuteParticipants.response.400.success`; boolean, required) — Success status of the request.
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

- `error` (`MuteParticipants.response.401.error`; object, required)
  - `code` (`MuteParticipants.response.401.error.code`; number, required) — HTTP status code of the error.
  - `message` (`MuteParticipants.response.401.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`MuteParticipants.response.401.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`MuteParticipants.response.401.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`MuteParticipants.response.401.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`MuteParticipants.response.401.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`MuteParticipants.response.401.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`MuteParticipants.response.401.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`MuteParticipants.response.401.success`; boolean, required) — Success status of the request.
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

- `error` (`MuteParticipants.response.404.error`; object, required)
  - `code` (`MuteParticipants.response.404.error.code`; number, required) — HTTP status code of the error.
  - `message` (`MuteParticipants.response.404.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`MuteParticipants.response.404.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`MuteParticipants.response.404.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`MuteParticipants.response.404.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`MuteParticipants.response.404.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`MuteParticipants.response.404.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`MuteParticipants.response.404.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`MuteParticipants.response.404.success`; boolean, required) — Success status of the request.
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

- `error` (`MuteParticipants.response.500.error`; object, required)
  - `code` (`MuteParticipants.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`MuteParticipants.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`MuteParticipants.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`MuteParticipants.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`MuteParticipants.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`MuteParticipants.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`MuteParticipants.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`MuteParticipants.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`MuteParticipants.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/active/methods/mute/index.md
