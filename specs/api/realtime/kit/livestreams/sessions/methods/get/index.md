---
title: "Fetch livestream session details using livestream session ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch livestream session details using livestream session ID

Path: API Reference › Realtime › Kit › Livestreams › Sessions

`GET /accounts/{account_id}/realtime/kit/{app_id}/livestreams/sessions/{livestream-session-id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/livestreams/sessions/{livestream-session-id}`

Returns livestream session details for the given livestream session ID. Retrieve the `livestream_session_id`using the `Fetch livestream session details using a session ID` API.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get-v2-livestreams-livestream-session-id.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get-v2-livestreams-livestream-session-id.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `livestream-session-id` (`get-v2-livestreams-livestream-session-id.path.livestream-session-id`; string, required)

## Code samples

### cf CLI

```cf
cf realtime kit livestreams sessions get <livestream-session-id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/livestreams/sessions/$LIVESTREAM_SESSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.livestreams.getLivestreamSessionDetailsForSessionID(
  'livestream-session-id',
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
response = client.realtime_kit.livestreams.get_livestream_session_details_for_session_id(
    livestream_session_id="livestream-session-id",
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
  response, err := client.RealtimeKit.Livestreams.GetLivestreamSessionDetailsForSessionID(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "livestream-session-id",
    realtime_kit.LivestreamGetLivestreamSessionDetailsForSessionIDParams{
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

OK

#### Example

```json
{
  "data": {
    "created_at": "2023-07-15T07:08:40.742Z",
    "err_message": null,
    "id": "cf55a850-c3fd-46b5-b5d2-25b3b9aa1686",
    "ingest_seconds": 600,
    "invoked_time": "2023-07-15T07:08:26.634Z",
    "livestream_id": "b60ef3da-fbbb-441b-9168-8235b0035248",
    "started_time": "2023-07-15T07:08:39.000Z",
    "stopped_time": "2023-07-15T07:18:39.000Z",
    "updated_at": "2023-07-15T07:18:40.742Z",
    "viewer_seconds": 1200
  },
  "success": true
}
```

- `data` (`get-v2-livestreams-livestream-session-id.response.200.data`; object, required)
  - `created_at` (`get-v2-livestreams-livestream-session-id.response.200.data.created_at`; string, required) — Timestamp the livestream session was created at, in ISO format.
    - format: `date-time`
  - `err_message` (`get-v2-livestreams-livestream-session-id.response.200.data.err_message`; string, required, nullable) — Error message, if the livestream session failed.
  - `id` (`get-v2-livestreams-livestream-session-id.response.200.data.id`; string, required) — ID of the livestream session.
    - format: `uuid`
  - `ingest_seconds` (`get-v2-livestreams-livestream-session-id.response.200.data.ingest_seconds`; number, required) — The time duration for which the input was given or the meeting was streamed.
  - `invoked_time` (`get-v2-livestreams-livestream-session-id.response.200.data.invoked_time`; string, required, nullable) — Timestamp the livestream session was invoked at, in ISO format.
    - format: `date-time`
  - `livestream_id` (`get-v2-livestreams-livestream-session-id.response.200.data.livestream_id`; string, required) — ID of the livestream.
    - format: `uuid`
  - `started_time` (`get-v2-livestreams-livestream-session-id.response.200.data.started_time`; string, required, nullable) — Timestamp the livestream session started at, in ISO format.
    - format: `date-time`
  - `stopped_time` (`get-v2-livestreams-livestream-session-id.response.200.data.stopped_time`; string, required, nullable) — Timestamp the livestream session stopped at, in ISO format.
    - format: `date-time`
  - `updated_at` (`get-v2-livestreams-livestream-session-id.response.200.data.updated_at`; string, required) — Timestamp the livestream session was last updated at, in ISO format.
    - format: `date-time`
  - `viewer_seconds` (`get-v2-livestreams-livestream-session-id.response.200.data.viewer_seconds`; number, required) — The total view time for which the viewers watched the stream.
- `success` (`get-v2-livestreams-livestream-session-id.response.200.success`; boolean, required)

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

- `error` (`get-v2-livestreams-livestream-session-id.response.4XX.error`; object, required)
  - `code` (`get-v2-livestreams-livestream-session-id.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get-v2-livestreams-livestream-session-id.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get-v2-livestreams-livestream-session-id.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get-v2-livestreams-livestream-session-id.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get-v2-livestreams-livestream-session-id.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get-v2-livestreams-livestream-session-id.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get-v2-livestreams-livestream-session-id.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get-v2-livestreams-livestream-session-id.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get-v2-livestreams-livestream-session-id.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/livestreams/sessions/methods/get/index.md
