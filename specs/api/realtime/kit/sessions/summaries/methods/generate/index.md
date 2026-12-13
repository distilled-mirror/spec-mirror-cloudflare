---
title: "Generate summary of Transcripts for the session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate summary of Transcripts for the session

Path: API Reference › Realtime › Kit › Sessions › Summaries

`POST /accounts/{account_id}/realtime/kit/{app_id}/sessions/{session_id}/summary`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/sessions/{session_id}/summary`

Trigger Summary generation of Transcripts for the session ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`post-sessions-session_id-summary.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`post-sessions-session_id-summary.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `session_id` (`post-sessions-session_id-summary.path.session_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf realtime kit sessions summaries generate <session-id> \
    --app-id <app-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/sessions/$SESSION_ID/summary \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.sessions.generateSummaryOfTranscripts(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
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
response = client.realtime_kit.sessions.generate_summary_of_transcripts(
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  response, err := client.RealtimeKit.Sessions.GenerateSummaryOfTranscripts(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.SessionGenerateSummaryOfTranscriptsParams{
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

Success

#### Example

```json
{
  "data": {
    "session_id": "1ffd059c-17ea-40a8-8aef-70fd0307db82",
    "status": "string"
  },
  "success": true
}
```

- `data` (`post-sessions-session_id-summary.response.200.data`; object, optional)
  - `session_id` (`post-sessions-session_id-summary.response.200.data.session_id`; string, optional)
    - format: `uuid`
  - `status` (`post-sessions-session_id-summary.response.200.data.status`; string, optional)
- `success` (`post-sessions-session_id-summary.response.200.success`; boolean, optional)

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

- `error` (`post-sessions-session_id-summary.response.4XX.error`; object, required)
  - `code` (`post-sessions-session_id-summary.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`post-sessions-session_id-summary.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`post-sessions-session_id-summary.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`post-sessions-session_id-summary.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`post-sessions-session_id-summary.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`post-sessions-session_id-summary.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`post-sessions-session_id-summary.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`post-sessions-session_id-summary.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`post-sessions-session_id-summary.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/sessions/summaries/methods/generate/index.md
