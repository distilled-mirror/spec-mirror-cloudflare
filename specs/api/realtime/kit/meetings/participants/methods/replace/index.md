---
title: "Replace a participant's detail"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace a participant's detail

Path: API Reference › Realtime › Kit › Meetings › Participants

`PUT /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/participants/{participant_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/participants/{participant_id}`

Replaces a participant's details for the given meeting and participant ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`replace_participant.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`replace_participant.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`replace_participant.path.meeting_id`; string, required) — ID of the meeting. You can fetch the meeting ID using the create a meeting API.
  - format: `uuid`
- `participant_id` (`replace_participant.path.participant_id`; string, required) — ID of the participant. You can fetch the participant ID using the add a participant API.

## Request body

_Required._

- `custom_participant_id` (`replace_participant.custom_participant_id`; string, required) — Unique participant ID accepted by the replace participant API.
- `preset_name` (`replace_participant.preset_name`; string, required) — Name of the preset to apply to this participant.
- `name` (`replace_participant.name`; string, optional, nullable) — (Optional) Name of the participant.
- `picture` (`replace_participant.picture`; string, optional, nullable) — (Optional) A URL to a picture to be used for the participant.
  - format: `uri`

## Example request

```json
{
  "custom_participant_id": "string",
  "name": "string",
  "picture": "http://example.com",
  "preset_name": "string"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings participants replace <participant-id> \
    --app-id <app-id> \
    --meeting-id <meeting-id> \
    --custom-participant-id <custom-participant-id> \
    --preset-name <preset-name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/participants/$PARTICIPANT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"custom_participant_id":"<custom_participant_id>","preset_name":"<preset_name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.meetings.replaceParticipant('participant_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
  meeting_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  custom_participant_id: 'custom_participant_id',
  preset_name: 'preset_name',
});

console.log(response.success);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.meetings.replace_participant(
    participant_id="participant_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    meeting_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  response, err := client.RealtimeKit.Meetings.ReplaceParticipant(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "participant_id",
    realtime_kit.MeetingReplaceParticipantParams{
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

### 200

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

- `success` (`replace_participant.response.200.success`; boolean, required) — Success status of the operation
  - default: `true`
- `data` (`replace_participant.response.200.data`; object, optional) — Represents a participant.
  - `created_at` (`replace_participant.response.200.data.created_at`; string, required) — When this object was created. The time is returned in ISO format.
    - format: `date-time`
  - `custom_participant_id` (`replace_participant.response.200.data.custom_participant_id`; string, required) — A unique participant ID generated by the client.
  - `id` (`replace_participant.response.200.data.id`; string, required) — ID of the participant.
    - format: `uuid`
  - `preset_name` (`replace_participant.response.200.data.preset_name`; string, required) — Preset applied to the participant.
  - `updated_at` (`replace_participant.response.200.data.updated_at`; string, required) — When this object was updated. The time is returned in ISO format.
    - format: `date-time`
  - `token` (`replace_participant.response.200.data.token`; string, required) — The participant's auth token that can be used for joining a meeting from the client side.
  - `name` (`replace_participant.response.200.data.name`; string, optional, nullable) — Name of the participant.
  - `picture` (`replace_participant.response.200.data.picture`; string, optional, nullable) — URL to a picture of the participant.
    - format: `uri`
  - `expires_on` (`replace_participant.response.200.data.expires_on`; string, optional) — Time at which the token stops being valid, in UTC. Returned when adding a participant.
    - format: `date-time` · example: `"2026-10-01T11:00:00Z"`
  - `not_before` (`replace_participant.response.200.data.not_before`; string, optional) — Time from which the token is valid, in UTC. Returned when adding a participant.
    - format: `date-time` · example: `"2026-10-01T09:00:00Z"`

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

- `error` (`replace_participant.response.500.error`; object, required)
  - `code` (`replace_participant.response.500.error.code`; number, required) — HTTP status code of the error.
  - `message` (`replace_participant.response.500.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`replace_participant.response.500.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`replace_participant.response.500.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`replace_participant.response.500.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`replace_participant.response.500.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`replace_participant.response.500.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`replace_participant.response.500.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`replace_participant.response.500.success`; boolean, required) — Success status of the request.
  - default: `false`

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

- `error` (`replace_participant.response.4XX.error`; object, required)
  - `code` (`replace_participant.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`replace_participant.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`replace_participant.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`replace_participant.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`replace_participant.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`replace_participant.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`replace_participant.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`replace_participant.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`replace_participant.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/participants/methods/replace/index.md
