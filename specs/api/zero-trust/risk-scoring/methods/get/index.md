---
title: "Get risk event/score information for a specific user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get risk event/score information for a specific user

Path: API Reference › Zero Trust › Risk Scoring

`GET /accounts/{account_id}/zt_risk_scoring/{user_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/{user_id}`

Gets the highest recorded risk level after the user's last reset, the reset time, and the
user's event history. History can include events before the reset, up to 180 days ago.
Returns 404 when the request reaches a server outside of the configured region of the account.

Accepted token permissions (at least one required): `Zero Trust: PII Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dlp-risk-score-summary-get-for-user.path.account_id`; string, required) — Cloudflare account tag.
  - example: `"0ee7ea44703746e777422a5a11d797b9"`
- `user_id` (`dlp-risk-score-summary-get-for-user.path.user_id`; string, required) — User ID (UUID v4).
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `timestamp.between` (`dlp-risk-score-summary-get-for-user.query.timestamp.between`; string, optional) — Time range as <start_seconds>:<end_seconds> in Unix epoch seconds. The start must be before the end.
  - example: `"1790812800:1790899200"`
- `time_zone` (`dlp-risk-score-summary-get-for-user.query.time_zone`; string, optional) — IANA time zone name. The server validates the value. The value does not change the response.
  - example: `"America/Chicago"`
- `page` (`dlp-risk-score-summary-get-for-user.query.page`; integer, optional) — Page number, starting at 1.
  - minimum: `1` · default: `1`
- `per_page` (`dlp-risk-score-summary-get-for-user.query.per_page`; integer, optional) — Number of results per page. The server uses 100 for a larger value.
  - maximum: `100` · minimum: `1` · default: `25`
- `order_by` (`dlp-risk-score-summary-get-for-user.query.order_by`; string, optional) — Field to sort the events by.
  - one of `"timestamp"`, `"risk_level"` · default: `"timestamp"`
- `direction` (`dlp-risk-score-summary-get-for-user.query.direction`; string, optional) — Sort direction.
  - one of `"asc"`, `"desc"` · default: `"desc"`

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring get <user-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/$USER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const riskScoring = await client.zeroTrust.riskScoring.get('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});

console.log(riskScoring.email);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
risk_scoring = client.zero_trust.risk_scoring.get(
    user_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(risk_scoring.email)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  riskScoring, err := client.ZeroTrust.RiskScoring.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.RiskScoringGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", riskScoring.Email)
}

```

## Responses

### 200

Risk events for the user.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "email": "jdoe@example.com",
    "events": [
      {
        "event_details": {},
        "id": "high_dlp",
        "name": "High number of DLP policies triggered",
        "points": 85,
        "risk_level": "info",
        "timestamp": "2026-04-08T13:48:01Z"
      }
    ],
    "last_reset_time": "2019-08-24T14:15:22Z",
    "name": "John Doe",
    "risk_level": "info"
  },
  "result_info": {
    "count": 25,
    "page": 1,
    "per_page": 25,
    "total_count": 2000
  }
}
```

- `errors` (`dlp-risk-score-summary-get-for-user.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-summary-get-for-user.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-summary-get-for-user.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-risk-score-summary-get-for-user.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-summary-get-for-user.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-risk-score-summary-get-for-user.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-risk-score-summary-get-for-user.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-summary-get-for-user.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-summary-get-for-user.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-risk-score-summary-get-for-user.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-summary-get-for-user.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-risk-score-summary-get-for-user.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-risk-score-summary-get-for-user.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-risk-score-summary-get-for-user.response.200.result`; object, optional) — Risk level, last reset time, and risk events of one user. The server omits risk_level when no event after the last reset has a recognized level.
  - `email` (`dlp-risk-score-summary-get-for-user.response.200.result.email`; string, required) — Email address of the user.
    - example: `"jdoe@example.com"`
  - `events` (`dlp-risk-score-summary-get-for-user.response.200.result.events`; array of object, required) — Risk events of the user on this page.
    - `id` (`dlp-risk-score-summary-get-for-user.response.200.result.events.id`; string, required) — ID of the behavior that caused the event.
      - example: `"high_dlp"`
    - `name` (`dlp-risk-score-summary-get-for-user.response.200.result.events.name`; string, required) — Name of the behavior that caused the event.
      - example: `"High number of DLP policies triggered"`
    - `points` (`dlp-risk-score-summary-get-for-user.response.200.result.events.points`; integer, required) — Risk score points of a behavior.
      - maximum: `100` · minimum: `1` · example: `85`
    - `risk_level` (`dlp-risk-score-summary-get-for-user.response.200.result.events.risk_level`; string, required) — Risk level of a behavior or an event.
      - one of `"info"`, `"low"`, `"medium"`, `"high"`
    - `timestamp` (`dlp-risk-score-summary-get-for-user.response.200.result.events.timestamp`; string, required) — Time of the event.
      - format: `date-time` · example: `"2026-04-08T13:48:01Z"`
    - `event_details` (`dlp-risk-score-summary-get-for-user.response.200.result.events.event_details`; object, optional) — Details of the event. The fields depend on the behavior. The server omits the field when the details are not valid JSON.
  - `last_reset_time` (`dlp-risk-score-summary-get-for-user.response.200.result.last_reset_time`; string, required, nullable) — Time of the last risk score reset of the user. The value is null when the score was never reset.
    - format: `date-time`
  - `name` (`dlp-risk-score-summary-get-for-user.response.200.result.name`; string, required) — Name of the user.
    - example: `"John Doe"`
  - `risk_level` (`dlp-risk-score-summary-get-for-user.response.200.result.risk_level`; string, optional) — Risk level of a behavior or an event.
    - one of `"info"`, `"low"`, `"medium"`, `"high"`
- `result_info` (`dlp-risk-score-summary-get-for-user.response.200.result_info`; object, optional) — Pagination information. The server always returns every field.
  - `count` (`dlp-risk-score-summary-get-for-user.response.200.result_info.count`; integer, required) — Number of results on this page.
    - example: `25`
  - `page` (`dlp-risk-score-summary-get-for-user.response.200.result_info.page`; integer, required) — Current page within the paginated list of results.
    - example: `1`
  - `per_page` (`dlp-risk-score-summary-get-for-user.response.200.result_info.per_page`; integer, required) — Number of results per page.
    - example: `25`
  - `total_count` (`dlp-risk-score-summary-get-for-user.response.200.result_info.total_count`; integer, required) — Total number of results that match the request.
    - example: `2000`

### 4XX

Failed to get the risk events for the user.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`dlp-risk-score-summary-get-for-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-risk-score-summary-get-for-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-risk-score-summary-get-for-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-risk-score-summary-get-for-user.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/methods/get/index.md
