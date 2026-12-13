---
title: "Revoke participant's authentication token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke participant's authentication token

Path: API Reference › Realtime › Kit › Meetings › Participants › Tokens

`DELETE /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/participants/{participant_id}/token`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/participants/{participant_id}/token`

Revokes a previously issued participant authentication token without deleting the participant. Other tokens issued to the participant remain valid.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`revoke_token.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`revoke_token.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`revoke_token.path.meeting_id`; string, required) — ID of the meeting. You can fetch the meeting ID using the create a meeting API.
  - format: `uuid`
- `participant_id` (`revoke_token.path.participant_id`; string, required) — ID of the participant. You can fetch the participant ID using the add a participant API.

## Request body

_Required._

- `token` (`revoke_token.token`; string, required) — The participant authentication token to revoke.

## Example request

```json
{
  "token": "string"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings participants tokens revoke <participant-id> \
    --app-id <app-id> \
    --meeting-id <meeting-id> \
    --token <token>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/participants/$PARTICIPANT_ID/token \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"token":"<token>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.meetings.revokeParticipantToken('participant_id', {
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
response = client.realtime_kit.meetings.revoke_participant_token(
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
  response, err := client.RealtimeKit.Meetings.RevokeParticipantToken(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "participant_id",
    realtime_kit.MeetingRevokeParticipantTokenParams{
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

Success response

#### Example

```json
{
  "data": {
    "token": "string"
  },
  "success": true
}
```

- `data` (`revoke_token.response.200.data`; object, required)
  - `token` (`revoke_token.response.200.data.token`; string, required) — The revoked participant authentication token.
- `success` (`revoke_token.response.200.success`; boolean, required) — Success status of the operation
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

- `error` (`revoke_token.response.400.error`; object, required)
  - `code` (`revoke_token.response.400.error.code`; number, required) — HTTP status code of the error.
  - `message` (`revoke_token.response.400.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`revoke_token.response.400.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`revoke_token.response.400.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`revoke_token.response.400.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`revoke_token.response.400.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`revoke_token.response.400.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`revoke_token.response.400.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`revoke_token.response.400.success`; boolean, required) — Success status of the request.
  - default: `false`

### 403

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

- `error` (`revoke_token.response.403.error`; object, required)
  - `code` (`revoke_token.response.403.error.code`; number, required) — HTTP status code of the error.
  - `message` (`revoke_token.response.403.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`revoke_token.response.403.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`revoke_token.response.403.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`revoke_token.response.403.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`revoke_token.response.403.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`revoke_token.response.403.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`revoke_token.response.403.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`revoke_token.response.403.success`; boolean, required) — Success status of the request.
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

- `error` (`revoke_token.response.500.error`; object, required)
  - `code` (`revoke_token.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`revoke_token.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`revoke_token.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`revoke_token.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`revoke_token.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`revoke_token.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`revoke_token.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`revoke_token.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`revoke_token.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/participants/tokens/methods/revoke/index.md
