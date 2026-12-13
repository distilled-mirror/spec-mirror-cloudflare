---
title: "Refresh participant's authentication token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Refresh participant's authentication token

Path: API Reference › Realtime › Kit › Meetings › Participants › Tokens

`POST /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/participants/{participant_id}/token`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/participants/{participant_id}/token`

Regenerates participant's authentication token for the given meeting and participant ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`regenerate_token.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`regenerate_token.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`regenerate_token.path.meeting_id`; string, required) — ID of the meeting. You can fetch the meeting ID using the create a meeting API.
  - format: `uuid`
- `participant_id` (`regenerate_token.path.participant_id`; string, required) — ID of the participant. You can fetch the participant ID using the add a participant API.

## Request body

- `expires_on` (`regenerate_token.expires_on`; string, optional) — RFC 3339 timestamp with a timezone at or after which the token cannot be used. Must be in the future. Defaults to not_before plus 100 days.
  - format: `date-time` · example: `"2026-10-01T11:00:00Z"`
- `not_before` (`regenerate_token.not_before`; string, optional) — RFC 3339 timestamp with a timezone before which the token cannot be used. Defaults to the current time. May be in the past.
  - format: `date-time` · example: `"2026-10-01T09:00:00Z"`

## Example request

```json
{
  "expires_on": "2026-10-01T11:00:00Z",
  "not_before": "2026-10-01T09:00:00Z"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings participants tokens refresh <participant-id> \
    --app-id <app-id> \
    --meeting-id <meeting-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/participants/$PARTICIPANT_ID/token \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"expires_on":"2026-10-01T11:00:00Z","not_before":"2026-10-01T09:00:00Z"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.meetings.refreshParticipantToken('participant_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
  meeting_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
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
response = client.realtime_kit.meetings.refresh_participant_token(
    participant_id="participant_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    meeting_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  response, err := client.RealtimeKit.Meetings.RefreshParticipantToken(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "participant_id",
    realtime_kit.MeetingRefreshParticipantTokenParams{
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

Example response

#### Example

```json
{
  "data": {
    "expires_on": "2026-10-01T11:00:00Z",
    "not_before": "2026-10-01T09:00:00Z",
    "token": "string"
  },
  "success": true
}
```

- `data` (`regenerate_token.response.200.data`; object, required)
  - `expires_on` (`regenerate_token.response.200.data.expires_on`; string, required) — Time at which the token stops being valid, in UTC.
    - format: `date-time` · example: `"2026-10-01T11:00:00Z"`
  - `not_before` (`regenerate_token.response.200.data.not_before`; string, required) — Time from which the token is valid, in UTC.
    - format: `date-time` · example: `"2026-10-01T09:00:00Z"`
  - `token` (`regenerate_token.response.200.data.token`; string, required) — Regenerated participant's authentication token.
- `success` (`regenerate_token.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`

### 400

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

- `error` (`regenerate_token.response.400.error`; object, required)
  - `code` (`regenerate_token.response.400.error.code`; number, required) — HTTP status code of the error.
  - `message` (`regenerate_token.response.400.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`regenerate_token.response.400.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`regenerate_token.response.400.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`regenerate_token.response.400.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`regenerate_token.response.400.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`regenerate_token.response.400.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`regenerate_token.response.400.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`regenerate_token.response.400.success`; boolean, required) — Success status of the request.
  - default: `false`

### 500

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

- `error` (`regenerate_token.response.500.error`; object, required)
  - `code` (`regenerate_token.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`regenerate_token.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`regenerate_token.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`regenerate_token.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`regenerate_token.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`regenerate_token.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`regenerate_token.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`regenerate_token.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`regenerate_token.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/participants/tokens/methods/refresh/index.md
