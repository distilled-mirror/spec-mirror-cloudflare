---
title: "Kick all participants"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Kick all participants

Path: API Reference › Realtime › Kit › Meetings › Active

`POST /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/kick-all`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/kick-all`

Kicks all participants from an active session for the given meeting ID and ends the session. Participants in connected breakout rooms are kicked as well.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`KickAllParticipants.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`KickAllParticipants.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`KickAllParticipants.path.meeting_id`; string, required) — ID of the meeting

## Code samples

### cf CLI

```cf
cf realtime kit meetings active kick-all <meeting-id> \
    --app-id <app-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/active-session/kick-all \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.activeSession.kickAllParticipants('meeting_id', {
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
response = client.realtime_kit.active_session.kick_all_participants(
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
  response, err := client.RealtimeKit.ActiveSession.KickAllParticipants(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "meeting_id",
    realtime_kit.ActiveSessionKickAllParticipantsParams{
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

Kick all participants from a meeting

#### Example

```json
{
  "data": {
    "action": "kick-all",
    "kicked_participants_count": 3
  },
  "success": true
}
```

- `data` (`KickAllParticipants.response.200.data`; object, optional)
  - `action` (`KickAllParticipants.response.200.data.action`; string, optional)
    - one of `"kick-all"`
  - `kicked_participants_count` (`KickAllParticipants.response.200.data.kicked_participants_count`; number, optional) — Number of connections (peers) that were in the session when it was ended.
- `success` (`KickAllParticipants.response.200.success`; boolean, optional)

### 400

The meeting ID is not a valid UUID.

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

- `error` (`KickAllParticipants.response.400.error`; object, required)
  - `code` (`KickAllParticipants.response.400.error.code`; number, required) — HTTP status code of the error.
  - `message` (`KickAllParticipants.response.400.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`KickAllParticipants.response.400.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`KickAllParticipants.response.400.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`KickAllParticipants.response.400.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`KickAllParticipants.response.400.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`KickAllParticipants.response.400.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`KickAllParticipants.response.400.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`KickAllParticipants.response.400.success`; boolean, required) — Success status of the request.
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

- `error` (`KickAllParticipants.response.401.error`; object, required)
  - `code` (`KickAllParticipants.response.401.error.code`; number, required) — HTTP status code of the error.
  - `message` (`KickAllParticipants.response.401.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`KickAllParticipants.response.401.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`KickAllParticipants.response.401.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`KickAllParticipants.response.401.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`KickAllParticipants.response.401.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`KickAllParticipants.response.401.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`KickAllParticipants.response.401.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`KickAllParticipants.response.401.success`; boolean, required) — Success status of the request.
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

- `error` (`KickAllParticipants.response.404.error`; object, required)
  - `code` (`KickAllParticipants.response.404.error.code`; number, required) — HTTP status code of the error.
  - `message` (`KickAllParticipants.response.404.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`KickAllParticipants.response.404.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`KickAllParticipants.response.404.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`KickAllParticipants.response.404.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`KickAllParticipants.response.404.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`KickAllParticipants.response.404.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`KickAllParticipants.response.404.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`KickAllParticipants.response.404.success`; boolean, required) — Success status of the request.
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

- `error` (`KickAllParticipants.response.500.error`; object, required)
  - `code` (`KickAllParticipants.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`KickAllParticipants.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`KickAllParticipants.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`KickAllParticipants.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`KickAllParticipants.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`KickAllParticipants.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`KickAllParticipants.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`KickAllParticipants.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`KickAllParticipants.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/active/methods/kick-all/index.md
