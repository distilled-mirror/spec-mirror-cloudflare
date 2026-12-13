---
title: "Mute all participants"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Mute all participants

Path: API Reference › Realtime › Kit › Meetings › Active

`POST /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/mute-all`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/mute-all`

Mutes the microphone of all participants of an active session for the given meeting ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`MuteAllParticipants.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`MuteAllParticipants.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`MuteAllParticipants.path.meeting_id`; string, required) — ID of the meeting

## Request body

Request body for muting all participants in an active session.

- `allow_unmute` (`MuteAllParticipants.allow_unmute`; boolean, optional, deprecated) — This field is ignored. Muted participants can unmute themselves if their preset allows them to produce audio.
  - default: `false`

## Example request

```json
{
  "allow_unmute": false
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings active mute-all <meeting-id> \
    --app-id <app-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/active-session/mute-all \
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

const response = await client.realtimeKit.activeSession.muteAllParticipants('meeting_id', {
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
response = client.realtime_kit.active_session.mute_all_participants(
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
  response, err := client.RealtimeKit.ActiveSession.MuteAllParticipants(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "meeting_id",
    realtime_kit.ActiveSessionMuteAllParticipantsParams{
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

Mute all participants of a meeting

#### Example

```json
{
  "data": {
    "action": "mute-all",
    "muted_participants_count": 2
  },
  "success": true
}
```

- `data` (`MuteAllParticipants.response.200.data`; object, optional)
  - `action` (`MuteAllParticipants.response.200.data.action`; string, optional)
    - one of `"mute-all"`
  - `muted_participants_count` (`MuteAllParticipants.response.200.data.muted_participants_count`; number, optional) — Number of connections (peers) whose microphone was unmuted and has been muted by this request.
- `success` (`MuteAllParticipants.response.200.success`; boolean, optional)

### 400

The meeting ID is not a valid UUID, or `allow_unmute` is not a boolean.

#### Example

```json
{
  "error": {
    "code": 400,
    "details": [
      {
        "code": "invalid_type",
        "field": "allow_unmute",
        "location": "body",
        "message": "Invalid input: expected boolean, received string"
      }
    ],
    "message": "Request validation failed"
  },
  "success": false
}
```

- `error` (`MuteAllParticipants.response.400.error`; object, required)
  - `code` (`MuteAllParticipants.response.400.error.code`; number, required) — HTTP status code of the error.
  - `message` (`MuteAllParticipants.response.400.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`MuteAllParticipants.response.400.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`MuteAllParticipants.response.400.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`MuteAllParticipants.response.400.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`MuteAllParticipants.response.400.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`MuteAllParticipants.response.400.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`MuteAllParticipants.response.400.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`MuteAllParticipants.response.400.success`; boolean, required) — Success status of the request.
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

- `error` (`MuteAllParticipants.response.401.error`; object, required)
  - `code` (`MuteAllParticipants.response.401.error.code`; number, required) — HTTP status code of the error.
  - `message` (`MuteAllParticipants.response.401.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`MuteAllParticipants.response.401.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`MuteAllParticipants.response.401.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`MuteAllParticipants.response.401.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`MuteAllParticipants.response.401.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`MuteAllParticipants.response.401.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`MuteAllParticipants.response.401.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`MuteAllParticipants.response.401.success`; boolean, required) — Success status of the request.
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

- `error` (`MuteAllParticipants.response.404.error`; object, required)
  - `code` (`MuteAllParticipants.response.404.error.code`; number, required) — HTTP status code of the error.
  - `message` (`MuteAllParticipants.response.404.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`MuteAllParticipants.response.404.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`MuteAllParticipants.response.404.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`MuteAllParticipants.response.404.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`MuteAllParticipants.response.404.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`MuteAllParticipants.response.404.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`MuteAllParticipants.response.404.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`MuteAllParticipants.response.404.success`; boolean, required) — Success status of the request.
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

- `error` (`MuteAllParticipants.response.500.error`; object, required)
  - `code` (`MuteAllParticipants.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`MuteAllParticipants.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`MuteAllParticipants.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`MuteAllParticipants.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`MuteAllParticipants.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`MuteAllParticipants.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`MuteAllParticipants.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`MuteAllParticipants.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`MuteAllParticipants.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/active/methods/mute-all/index.md
