---
title: "Get risk score info for all users in the account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get risk score info for all users in the account

Path: API Reference › Zero Trust › Risk Scoring › Summary

`GET /accounts/{account_id}/zt_risk_scoring/summary`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zt_risk_scoring/summary`

Gets the users in an account that have risk events, with the highest recorded risk level, the event
count, and the time of the last event for each user. The server reads risk events from at most
180 days before the current time, and after the last reset of each user.
Returns 404 when the request reaches a server outside of the configured region of the account.

Accepted token permissions (at least one required): `Zero Trust: PII Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dlp-risk-score-summary-get.path.account_id`; string, required) — Cloudflare account tag.
  - example: `"0ee7ea44703746e777422a5a11d797b9"`

## Query parameters

- `page` (`dlp-risk-score-summary-get.query.page`; integer, optional) — Page number, starting at 1.
  - minimum: `1` · default: `1`
- `per_page` (`dlp-risk-score-summary-get.query.per_page`; integer, optional) — Number of results per page. The server uses 100 for a larger value.
  - maximum: `100` · minimum: `1` · default: `25`
- `order_by` (`dlp-risk-score-summary-get.query.order_by`; string, optional) — Field to sort the users by.
  - one of `"last_event"`, `"event_count"`, `"max_risk_level"` · default: `"last_event"`
- `direction` (`dlp-risk-score-summary-get.query.direction`; string, optional) — Sort direction.
  - one of `"asc"`, `"desc"` · default: `"desc"`

## Code samples

### cf CLI

```cf
cf zero-trust risk-scoring summary get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zt_risk_scoring/summary \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const summary = await client.zeroTrust.riskScoring.summary.get({ account_id: 'account_id' });

console.log(summary.users);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
summary = client.zero_trust.risk_scoring.summary.get(
    account_id="account_id",
)
print(summary.users)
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
  summary, err := client.ZeroTrust.RiskScoring.Summary.Get(context.TODO(), zero_trust.RiskScoringSummaryGetParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", summary.Users)
}

```

## Responses

### 200

Risk score summary for the account.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "users": [
      {
        "email": "string",
        "event_count": 0,
        "last_event": "2019-08-24T14:15:22Z",
        "max_risk_level": "unset",
        "name": "string",
        "user_id": "a169451c-8525-4352-b8ca-070dd449a1a5"
      }
    ]
  },
  "result_info": {
    "count": 25,
    "page": 1,
    "per_page": 25,
    "total_count": 2000
  }
}
```

- `errors` (`dlp-risk-score-summary-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-summary-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-summary-get.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-risk-score-summary-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-summary-get.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-risk-score-summary-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-risk-score-summary-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-risk-score-summary-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-risk-score-summary-get.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-risk-score-summary-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-risk-score-summary-get.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-risk-score-summary-get.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-risk-score-summary-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-risk-score-summary-get.response.200.result`; object, optional) — Risk summary of the users in an account.
  - `users` (`dlp-risk-score-summary-get.response.200.result.users`; array of object, required) — Users on this page, with their risk summary.
    - `email` (`dlp-risk-score-summary-get.response.200.result.users.email`; string, required) — Email address of the user.
    - `event_count` (`dlp-risk-score-summary-get.response.200.result.users.event_count`; integer, required) — Number of risk events of the user.
      - minimum: `0`
    - `last_event` (`dlp-risk-score-summary-get.response.200.result.users.last_event`; string, required) — Time of the most recent risk event of the user.
      - format: `date-time`
    - `max_risk_level` (`dlp-risk-score-summary-get.response.200.result.users.max_risk_level`; string, required) — Highest recorded risk level. The value is unset when no event has a recognized level.
      - one of `"unset"`, `"info"`, `"low"`, `"medium"`, `"high"`
    - `name` (`dlp-risk-score-summary-get.response.200.result.users.name`; string, required) — Name of the user.
    - `user_id` (`dlp-risk-score-summary-get.response.200.result.users.user_id`; string, required) — User ID (UUID v4).
      - format: `uuid`
- `result_info` (`dlp-risk-score-summary-get.response.200.result_info`; object, optional) — Pagination information. The server always returns every field.
  - `count` (`dlp-risk-score-summary-get.response.200.result_info.count`; integer, required) — Number of results on this page.
    - example: `25`
  - `page` (`dlp-risk-score-summary-get.response.200.result_info.page`; integer, required) — Current page within the paginated list of results.
    - example: `1`
  - `per_page` (`dlp-risk-score-summary-get.response.200.result_info.per_page`; integer, required) — Number of results per page.
    - example: `25`
  - `total_count` (`dlp-risk-score-summary-get.response.200.result_info.total_count`; integer, required) — Total number of results that match the request.
    - example: `2000`

### 4XX

Failed to get the risk score summary.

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

- `errors` (`dlp-risk-score-summary-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-risk-score-summary-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-risk-score-summary-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-risk-score-summary-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/risk-scoring/summary/methods/get/index.md
