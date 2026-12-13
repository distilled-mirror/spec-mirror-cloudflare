---
title: "Add a participant"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add a participant

Path: API Reference › Realtime › Kit › Meetings › Participants

`POST /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/participants`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/participants`

Adds a participant to the given meeting ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`add_participant.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`add_participant.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`add_participant.path.meeting_id`; string, required) — ID of the meeting. Fetch the meeting ID using the create a meeting API.
  - format: `uuid`

## Request body

_Required._

- `custom_participant_id` (`add_participant.custom_participant_id`; string, required) — A unique participant ID. You must specify a unique ID for the participant, for example, UUID, email address, and so on.
- `preset_name` (`add_participant.preset_name`; string, required) — Name of the preset to apply to this participant.
  - default: `"group_call_host"`
- `name` (`add_participant.name`; string, optional, nullable) — (Optional) Name of the participant.
  - example: `"Mary Sue"`
- `picture` (`add_participant.picture`; string, optional, nullable) — (Optional) A URL to a picture to be used for the participant.
  - format: `uri` · example: `"https://i.imgur.com/test.jpg"`
- `token` (`add_participant.token`; object, optional) — Validity window of the participant authentication token. The window is [not_before, expires_on) and cannot be longer than 100 days. Defaults to a token valid from now for 100 days.
  - `expires_on` (`add_participant.token.expires_on`; string, optional) — RFC 3339 timestamp with a timezone at or after which the token cannot be used. Must be in the future. Defaults to not_before plus 100 days.
    - format: `date-time` · example: `"2026-10-01T11:00:00Z"`
  - `not_before` (`add_participant.token.not_before`; string, optional) — RFC 3339 timestamp with a timezone before which the token cannot be used. Defaults to the current time. May be in the past.
    - format: `date-time` · example: `"2026-10-01T09:00:00Z"`

## Example request

```json
{
  "custom_participant_id": "string",
  "name": "Mary Sue",
  "picture": "https://i.imgur.com/test.jpg",
  "preset_name": "group_call_host",
  "token": {
    "expires_on": "2026-10-01T11:00:00Z",
    "not_before": "2026-10-01T09:00:00Z"
  }
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings participants create <meeting-id> \
    --app-id <app-id> \
    --custom-participant-id <custom-participant-id> \
    --preset-name <preset-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/participants \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"custom_participant_id":"<custom_participant_id>","preset_name":"group_call_host"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.meetings.addParticipant(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
    custom_participant_id: 'custom_participant_id',
    preset_name: 'preset_name',
  },
);

console.log(response.success);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.meetings.add_participant(
    meeting_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    custom_participant_id="custom_participant_id",
    preset_name="preset_name",
)
print(response.success)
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
  response, err := client.RealtimeKit.Meetings.AddParticipant(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.MeetingAddParticipantParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      CustomParticipantID: cloudflare.F("custom_participant_id"),
      PresetName: cloudflare.F("preset_name"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Success)
}

```

## Responses

### 201

Success response

#### Example

```json
{
  "data": {
    "created_at": "2019-08-24T14:15:22Z",
    "custom_participant_id": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "picture": "http://example.com",
    "preset_name": "string",
    "updated_at": "2019-08-24T14:15:22Z",
    "expires_on": "2026-10-01T11:00:00Z",
    "not_before": "2026-10-01T09:00:00Z",
    "token": "string"
  },
  "success": true
}
```

- `success` (`add_participant.response.201.success`; boolean, required) — Success status of the operation
  - default: `true`
- `data` (`add_participant.response.201.data`; object, optional) — Represents a participant.
  - `created_at` (`add_participant.response.201.data.created_at`; string, required) — When this object was created. The time is returned in ISO format.
    - format: `date-time`
  - `custom_participant_id` (`add_participant.response.201.data.custom_participant_id`; string, required) — A unique participant ID generated by the client.
  - `id` (`add_participant.response.201.data.id`; string, required) — ID of the participant.
    - format: `uuid`
  - `preset_name` (`add_participant.response.201.data.preset_name`; string, required) — Preset applied to the participant.
  - `updated_at` (`add_participant.response.201.data.updated_at`; string, required) — When this object was updated. The time is returned in ISO format.
    - format: `date-time`
  - `token` (`add_participant.response.201.data.token`; string, required) — The participant's auth token that can be used for joining a meeting from the client side.
  - `name` (`add_participant.response.201.data.name`; string, optional, nullable) — Name of the participant.
  - `picture` (`add_participant.response.201.data.picture`; string, optional, nullable) — URL to a picture of the participant.
    - format: `uri`
  - `expires_on` (`add_participant.response.201.data.expires_on`; string, optional) — Time at which the token stops being valid, in UTC. Returned when adding a participant.
    - format: `date-time` · example: `"2026-10-01T11:00:00Z"`
  - `not_before` (`add_participant.response.201.data.not_before`; string, optional) — Time from which the token is valid, in UTC. Returned when adding a participant.
    - format: `date-time` · example: `"2026-10-01T09:00:00Z"`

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

- `error` (`add_participant.response.400.error`; object, required)
  - `code` (`add_participant.response.400.error.code`; number, required) — HTTP status code of the error.
  - `message` (`add_participant.response.400.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`add_participant.response.400.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`add_participant.response.400.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`add_participant.response.400.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`add_participant.response.400.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`add_participant.response.400.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`add_participant.response.400.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`add_participant.response.400.success`; boolean, required) — Success status of the request.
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

- `error` (`add_participant.response.500.error`; object, required)
  - `code` (`add_participant.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`add_participant.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`add_participant.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`add_participant.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`add_participant.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`add_participant.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`add_participant.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`add_participant.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`add_participant.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/participants/methods/create/index.md
