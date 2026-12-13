---
title: "Fetch day-wise session and recording analytics data for an App"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch day-wise session and recording analytics data for an App

Path: API Reference › Realtime › Kit › Analytics › Usage

`GET /accounts/{account_id}/realtime/kit/{app_id}/analytics/daywise`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/analytics/daywise`

Returns day-wise session and recording analytics data of an App for the specified time range start_date to end_date. If start_date and end_date are not provided, the default time range is set from 30 days ago to the current date.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get-org-analytics.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get-org-analytics.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Query parameters

- `start_date` (`get-org-analytics.query.start_date`; string, optional) — start date in YYYY-MM-DD format
  - example: `"2022-09-01T00:00:00Z"`
- `end_date` (`get-org-analytics.query.end_date`; string, optional) — end date in YYYY-MM-DD format
  - example: `"2022-09-22T00:00:00Z"`

## Code samples

### cf CLI

```cf
cf realtime kit analytics usage get <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/analytics/daywise \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.analytics.getOrgAnalytics(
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
response = client.realtime_kit.analytics.get_org_analytics(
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
  response, err := client.RealtimeKit.Analytics.GetOrgAnalytics(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.AnalyticsGetOrgAnalyticsParams{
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
    "recording_stats": {
      "day_stats": [
        {
          "day": "string",
          "total_recording_minutes": 0,
          "total_recordings": 0
        }
      ],
      "recording_count": 0,
      "recording_minutes_consumed": 0
    },
    "session_stats": {
      "day_stats": [
        {
          "day": "string",
          "total_session_minutes": 0,
          "total_sessions": 0
        }
      ],
      "sessions_count": 0,
      "sessions_minutes_consumed": 0
    }
  },
  "success": true
}
```

- `data` (`get-org-analytics.response.200.data`; object, optional)
  - `recording_stats` (`get-org-analytics.response.200.data.recording_stats`; object, optional) — Recording statistics of an App during the range specified
    - `day_stats` (`get-org-analytics.response.200.data.recording_stats.day_stats`; array of object, optional) — Day wise recording stats
      - `day` (`get-org-analytics.response.200.data.recording_stats.day_stats.day`; string, optional)
      - `total_recording_minutes` (`get-org-analytics.response.200.data.recording_stats.day_stats.total_recording_minutes`; integer, optional) — Total recording minutes for a specific day
      - `total_recordings` (`get-org-analytics.response.200.data.recording_stats.day_stats.total_recordings`; integer, optional) — Total number of recordings for a specific day
    - `recording_count` (`get-org-analytics.response.200.data.recording_stats.recording_count`; integer, optional) — Total number of recordings during the range specified
    - `recording_minutes_consumed` (`get-org-analytics.response.200.data.recording_stats.recording_minutes_consumed`; number, optional) — Total recording minutes during the range specified
  - `session_stats` (`get-org-analytics.response.200.data.session_stats`; object, optional) — Session statistics of an App during the range specified
    - `day_stats` (`get-org-analytics.response.200.data.session_stats.day_stats`; array of object, optional) — Day wise session stats
      - `day` (`get-org-analytics.response.200.data.session_stats.day_stats.day`; string, optional)
      - `total_session_minutes` (`get-org-analytics.response.200.data.session_stats.day_stats.total_session_minutes`; number, optional) — Total session minutes for a specific day
      - `total_sessions` (`get-org-analytics.response.200.data.session_stats.day_stats.total_sessions`; integer, optional) — Total number of sessions for a specific day
    - `sessions_count` (`get-org-analytics.response.200.data.session_stats.sessions_count`; integer, optional) — Total number of sessions during the range specified
    - `sessions_minutes_consumed` (`get-org-analytics.response.200.data.session_stats.sessions_minutes_consumed`; number, optional) — Total session minutes during the range specified
- `success` (`get-org-analytics.response.200.success`; boolean, optional)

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

- `error` (`get-org-analytics.response.4XX.error`; object, required)
  - `code` (`get-org-analytics.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`get-org-analytics.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`get-org-analytics.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`get-org-analytics.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`get-org-analytics.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`get-org-analytics.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`get-org-analytics.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`get-org-analytics.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`get-org-analytics.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/analytics/usage/methods/get/index.md
