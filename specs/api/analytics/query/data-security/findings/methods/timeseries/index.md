---
title: "Data security findings timeseries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Data security findings timeseries

Path: API Reference › Analytics › Query › Data Security › Findings

`POST /accounts/{account_id}/analytics/query/data-security/findings/timeseries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/analytics/query/data-security/findings/timeseries`

Returns merged time-bucketed CASB findings.

Accepted token permissions (at least one required): `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`data-security-findings-timeseries.path.account_id`; string, required) — Cloudflare account identifier.
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `filters` (`data-security-findings-timeseries.filters`; array of object, required) — Filters to apply.
  - example: `[]`
  - `name` (`data-security-findings-timeseries.filters.name`; string, required) — Specifies the column name to filter on. Requires a valid column for the target dataset (e.g. `country`, `allowed`, `appId`).
    - example: `"country"`
  - `op` (`data-security-findings-timeseries.filters.op`; string, required) — Filter operator. Common values: `eq`, `neq`, `in`, `not_in`, `gt`, `lt`, `gte`, `lte`.
    - example: `"in"`
  - `values` (`data-security-findings-timeseries.filters.values`; array\<one of\>, required) — Values to match against. Type depends on the column.
    - example: `["US","CA","GB"]`
    - one of the following: `string`, `boolean`, `integer`, `number`
- `from` (`data-security-findings-timeseries.from`; string, required) — Start of the query time range (inclusive). RFC3339.
  - format: `date-time` · example: `"2024-11-01T00:00:00Z"`
- `to` (`data-security-findings-timeseries.to`; string, required) — End of the query time range (exclusive). RFC3339.
  - format: `date-time` · example: `"2024-11-08T00:00:00Z"`

## Example requests

### Weekly findings timeseries

```json
{
  "filters": [],
  "from": "2024-11-01T00:00:00Z",
  "to": "2024-11-08T00:00:00Z"
}
```

## Code samples

### cf CLI

```cf
cf analytics query data-security findings timeseries \
    --filters <filters> \
    --from <from> \
    --to <to>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/analytics/query/data-security/findings/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"filters":[],"from":"2024-11-01T00:00:00Z","to":"2024-11-08T00:00:00Z"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.analyticsQuery.dataSecurity.findings.timeseries({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  filters: [],
  from: '2024-11-01T00:00:00Z',
  to: '2024-11-08T00:00:00Z',
});

console.log(response.slots);
```

### Python

```python
import os
from datetime import datetime
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.analytics_query.data_security.findings.timeseries(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    filters=[],
    from_=datetime.fromisoformat("2024-11-01T00:00:00"),
    to=datetime.fromisoformat("2024-11-08T00:00:00"),
)
print(response.slots)
```

### Go

```go
package main

import (
  "context"
  "fmt"
  "time"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AnalyticsQuery.DataSecurity.Findings.Timeseries(context.TODO(), cloudflare.AnalyticsQueryDataSecurityFindingTimeseriesParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Filters: cloudflare.F([]cloudflare.AnalyticsQueryDataSecurityFindingTimeseriesParamsFilter{}),
    From: cloudflare.F(time.Now()),
    To: cloudflare.F(time.Now()),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Slots)
}

```

## Responses

### 200

Findings timeseries result.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 1000,
      "message": "API in beta: expect breaking changes."
    }
  ],
  "result": {
    "slots": [
      {
        "content": {
          "cloud": 150,
          "saas": 23
        },
        "posture": {
          "cloud": 0,
          "saas": 5
        },
        "timestamp": "2024-11-05T00:00:00Z"
      },
      {
        "content": {
          "cloud": 180,
          "saas": 30
        },
        "posture": {
          "cloud": 0,
          "saas": 7
        },
        "timestamp": "2024-11-06T00:00:00Z"
      }
    ]
  },
  "success": true
}
```

- `errors` (`data-security-findings-timeseries.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`data-security-findings-timeseries.response.200.errors.code`; integer, optional)
    - example: `11005`
  - `message` (`data-security-findings-timeseries.response.200.errors.message`; string, optional)
    - example: `"art.api.parameter.invalid"`
- `messages` (`data-security-findings-timeseries.response.200.messages`; array of object, required)
  - `code` (`data-security-findings-timeseries.response.200.messages.code`; integer, optional)
    - example: `1000`
  - `message` (`data-security-findings-timeseries.response.200.messages.message`; string, optional)
    - example: `"API in beta: expect breaking changes."`
- `result` (`data-security-findings-timeseries.response.200.result`; object, required) — Merged CASB and CDE findings timeseries result.
  - `slots` (`data-security-findings-timeseries.response.200.result.slots`; array of object, required) — Contains time-bucketed result rows. Each slot includes a `timestamp` plus `content` and `posture` maps with `cloud` and `saas` keys.
    - example: `[{"content":{"cloud":150,"saas":23},"posture":{"cloud":0,"saas":5},"timestamp":"2024-11-05T00:00:00Z"}]`
  - `resolution` (`data-security-findings-timeseries.response.200.result.resolution`; string, optional, nullable) — Always null for this endpoint.
- `success` (`data-security-findings-timeseries.response.200.success`; boolean, required)
  - example: `true`

### 400

Invalid request body. Common causes: missing required fields, invalid timestamp format (must be RFC3339), or unknown dataset/column/stat names.

#### Example

```json
{
  "errors": [
    {
      "code": 11005,
      "message": "art.api.parameter.invalid"
    }
  ],
  "messages": [
    {
      "code": 1002,
      "message": "Parameter 'from' has invalid value '2024-11-05 00:00:00'. Should be of type: 'RFC3339'"
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`data-security-findings-timeseries.response.400.errors`; array of object, required)
  - `code` (`data-security-findings-timeseries.response.400.errors.code`; integer, optional)
    - example: `11005`
  - `message` (`data-security-findings-timeseries.response.400.errors.message`; string, optional)
    - example: `"art.api.parameter.invalid"`
- `messages` (`data-security-findings-timeseries.response.400.messages`; array of object, required)
  - `code` (`data-security-findings-timeseries.response.400.messages.code`; integer, optional)
    - example: `1000`
  - `message` (`data-security-findings-timeseries.response.400.messages.message`; string, optional)
    - example: `"API in beta: expect breaking changes."`
- `success` (`data-security-findings-timeseries.response.400.success`; boolean, required)
  - example: `false`
- `result` (`data-security-findings-timeseries.response.400.result`; object, optional, nullable)

### 401

Authentication required. Provide a valid API token or key.

Invalid API token response:
```json
{"success":false,"errors":[{"code":10000,"message":"Authentication error"}],"messages":[],"result":null}
```

#### Example

```json
{
  "errors": [
    {
      "code": 11005,
      "message": "art.api.parameter.invalid"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "API in beta: expect breaking changes."
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`data-security-findings-timeseries.response.401.errors`; array of object, required)
  - `code` (`data-security-findings-timeseries.response.401.errors.code`; integer, optional)
    - example: `11005`
  - `message` (`data-security-findings-timeseries.response.401.errors.message`; string, optional)
    - example: `"art.api.parameter.invalid"`
- `messages` (`data-security-findings-timeseries.response.401.messages`; array of object, required)
  - `code` (`data-security-findings-timeseries.response.401.messages.code`; integer, optional)
    - example: `1000`
  - `message` (`data-security-findings-timeseries.response.401.messages.message`; string, optional)
    - example: `"API in beta: expect breaking changes."`
- `success` (`data-security-findings-timeseries.response.401.success`; boolean, required)
  - example: `false`
- `result` (`data-security-findings-timeseries.response.401.result`; object, optional, nullable)

### 403

Insufficient permissions. The authenticated user does not have access to the requested dataset or account. An account tag mismatch returns this error with an empty `messages` array.

#### Example

```json
{
  "errors": [
    {
      "code": 11003,
      "message": "art.api.resource.insufficient_permissions"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "API in beta: expect breaking changes."
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`data-security-findings-timeseries.response.403.errors`; array of object, required)
  - `code` (`data-security-findings-timeseries.response.403.errors.code`; integer, optional)
    - example: `11005`
  - `message` (`data-security-findings-timeseries.response.403.errors.message`; string, optional)
    - example: `"art.api.parameter.invalid"`
- `messages` (`data-security-findings-timeseries.response.403.messages`; array of object, required)
  - `code` (`data-security-findings-timeseries.response.403.messages.code`; integer, optional)
    - example: `1000`
  - `message` (`data-security-findings-timeseries.response.403.messages.message`; string, optional)
    - example: `"API in beta: expect breaking changes."`
- `success` (`data-security-findings-timeseries.response.403.success`; boolean, required)
  - example: `false`
- `result` (`data-security-findings-timeseries.response.403.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/analytics/query/data-security/findings/methods/timeseries/index.md
