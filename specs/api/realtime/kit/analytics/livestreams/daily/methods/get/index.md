---
title: "Fetch day-wise analytics data for your livestreams"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch day-wise analytics data for your livestreams

Path: API Reference › Realtime › Kit › Analytics › Livestreams › Daily

`GET /accounts/{account_id}/realtime/kit/{app_id}/analytics/livestreams/daywise`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/analytics/livestreams/daywise`

Returns day-wise livestream analytics for the specified time range.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get-livestream-analytics-daywise.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get-livestream-analytics-daywise.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Query parameters

- `start_time` (`get-livestream-analytics-daywise.query.start_time`; integer, optional) — Specify the start time as a Unix timestamp in seconds to access the livestream analytics.
  - format: `int64`
- `end_time` (`get-livestream-analytics-daywise.query.end_time`; integer, optional) — Specify the end time as a Unix timestamp in seconds to access the livestream analytics.
  - format: `int64`
- `filters` (`get-livestream-analytics-daywise.query.filters`; string, optional) — Optional filters for livestream analytics.

## Code samples

### cf CLI

```cf
cf realtime kit analytics livestreams daily get <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/analytics/livestreams/daywise \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.livestreams.getLivestreamAnalyticsDaywise(
  '14a396e7-ca44-4937-bf1f-050a69118543',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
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
response = client.realtime_kit.livestreams.get_livestream_analytics_daywise(
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  response, err := client.RealtimeKit.Livestreams.GetLivestreamAnalyticsDaywise(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.LivestreamGetLivestreamAnalyticsDaywiseParams{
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
  "data": [
    {
      "count": 4,
      "date": "2023-07-15T00:00:00Z",
      "total_ingest_seconds": 531,
      "total_viewer_seconds": 116
    }
  ],
  "success": true
}
```

- `data` (`get-livestream-analytics-daywise.response.200.data`; array of object, optional)
  - `count` (`get-livestream-analytics-daywise.response.200.data.count`; integer, optional) — Count of total livestream sessions.
  - `date` (`get-livestream-analytics-daywise.response.200.data.date`; string, optional, nullable) — Analytics date.
  - `total_ingest_seconds` (`get-livestream-analytics-daywise.response.200.data.total_ingest_seconds`; number, optional) — Total time duration for which the input was given or the meeting was streamed.
  - `total_viewer_seconds` (`get-livestream-analytics-daywise.response.200.data.total_viewer_seconds`; number, optional) — Total view time for which the viewers watched the stream.
- `success` (`get-livestream-analytics-daywise.response.200.success`; boolean, optional)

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

- `error` (`get-livestream-analytics-daywise.response.4XX.error`; object, required)
  - `code` (`get-livestream-analytics-daywise.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get-livestream-analytics-daywise.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get-livestream-analytics-daywise.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get-livestream-analytics-daywise.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get-livestream-analytics-daywise.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get-livestream-analytics-daywise.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get-livestream-analytics-daywise.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get-livestream-analytics-daywise.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get-livestream-analytics-daywise.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/analytics/livestreams/daily/methods/get/index.md
