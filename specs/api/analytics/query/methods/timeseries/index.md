---
title: "Query analytics timeseries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query analytics timeseries

Path: API Reference › Analytics › Query

`POST /accounts/{account_id}/analytics/query/{dataset}/timeseries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/analytics/query/{dataset}/timeseries`

Returns time-bucketed analytics data for a dataset. Includes time slots, each containing the requested stats, group-by dimensions, and resolution-controlled bucket size (e.g. `hour`, `day`).

Accepted token permissions (at least one required): `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`art-analytics-query-timeseries.path.account_id`; string, required) — Cloudflare account identifier.
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dataset` (`art-analytics-query-timeseries.path.dataset`; string, required) — Dataset name to query. Examples: `access-logins`, `gateway-http`, `gateway-dns`, `gateway-http`, `shadow-it`.
  - example: `"shadow_it"`

## Request body

_Required._

- `filters` (`art-analytics-query-timeseries.filters`; array of object, required) — Filters to apply before aggregating results.
  - example: `[]`
  - `name` (`art-analytics-query-timeseries.filters.name`; string, required) — Specifies the column name to filter on. Requires a valid column for the target dataset (e.g. `country`, `allowed`, `appId`).
    - example: `"country"`
  - `op` (`art-analytics-query-timeseries.filters.op`; string, required) — Filter operator. Common values: `eq`, `neq`, `in`, `not_in`, `gt`, `lt`, `gte`, `lte`.
    - example: `"in"`
  - `values` (`art-analytics-query-timeseries.filters.values`; array\<one of\>, required) — Values to match against. Type depends on the column.
    - example: `["US","CA","GB"]`
    - one of the following: `string`, `boolean`, `integer`, `number`
- `from` (`art-analytics-query-timeseries.from`; string, required) — The start of the query time range (inclusive). RFC3339 format with timezone is required (e.g. `2024-11-05T00:00:00Z`).
  - format: `date-time` · example: `"2024-11-05T00:00:00Z"`
- `groupBy` (`art-analytics-query-timeseries.groupBy`; array of string, required) — Specifies the column names to group results by. Requires valid columns for the target dataset.
  - example: `["country","allowed"]`
- `stats` (`art-analytics-query-timeseries.stats`; array of string, required) — Specifies the stat names to include in results. Requires valid stats for the target dataset (e.g. `attemptsTotal`, `bytesTotal`).
  - example: `["attemptsTotal"]`
- `to` (`art-analytics-query-timeseries.to`; string, required) — Specifies the end of the query time range (exclusive). Requires RFC3339 format with timezone.
  - format: `date-time` · example: `"2024-11-06T00:00:00Z"`
- `resolution` (`art-analytics-query-timeseries.resolution`; string, required) — Time bucket size for grouping results. Controls the granularity of the returned time slots.
  - example: `"hour"`

## Example requests

### Access logins daily timeseries with filter

```json
{
  "filters": [
    {
      "name": "allowed",
      "op": "eq",
      "values": [
        true
      ]
    }
  ],
  "from": "2024-11-01T00:00:00Z",
  "groupBy": [
    "country",
    "allowed"
  ],
  "resolution": "day",
  "stats": [
    "attemptsTotal"
  ],
  "to": "2024-11-08T00:00:00Z"
}
```

### Shadow IT hourly timeseries

```json
{
  "filters": [],
  "from": "2024-11-05T00:00:00Z",
  "groupBy": [
    "appName"
  ],
  "resolution": "hour",
  "stats": [
    "bytesTotal"
  ],
  "to": "2024-11-06T00:00:00Z"
}
```

## Code samples

### cf CLI

```cf
cf analytics query timeseries <dataset> \
    --filters <filters> \
    --from <from> \
    --group-by <group-by> \
    --stats <stats> \
    --to <to> \
    --resolution <resolution>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/analytics/query/$DATASET/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"filters":[{"name":"allowed","op":"eq","values":[true]}],"from":"2024-11-01T00:00:00Z","groupBy":["country","allowed"],"resolution":"day","stats":["attemptsTotal"],"to":"2024-11-08T00:00:00Z"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.analyticsQuery.timeseries('shadow_it', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  filters: [
    {
      name: 'allowed',
      op: 'eq',
      values: [true],
    },
  ],
  from: '2024-11-01T00:00:00Z',
  groupBy: ['country', 'allowed'],
  resolution: 'day',
  stats: ['attemptsTotal'],
  to: '2024-11-08T00:00:00Z',
});

console.log(response.resolution);
```

### Python

```python
import os
from datetime import datetime
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.analytics_query.timeseries(
    dataset="shadow_it",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    filters=[{
        "name": "allowed",
        "op": "eq",
        "values": [True],
    }],
    from_=datetime.fromisoformat("2024-11-01T00:00:00"),
    group_by=["country", "allowed"],
    resolution="day",
    stats=["attemptsTotal"],
    to=datetime.fromisoformat("2024-11-08T00:00:00"),
)
print(response.resolution)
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
  "github.com/cloudflare/cloudflare-go/shared"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AnalyticsQuery.Timeseries(
    context.TODO(),
    "shadow_it",
    cloudflare.AnalyticsQueryTimeseriesParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Filters: cloudflare.F([]cloudflare.AnalyticsQueryTimeseriesParamsFilter{cloudflare.AnalyticsQueryTimeseriesParamsFilter{
        Name: cloudflare.F("allowed"),
        Op: cloudflare.F("eq"),
        Values: cloudflare.F([]cloudflare.AnalyticsQueryTimeseriesParamsFiltersValueUnion{shared.UnionBool(true)}),
      }}),
      From: cloudflare.F(time.Now()),
      GroupBy: cloudflare.F([]string{"country", "allowed"}),
      Resolution: cloudflare.F("day"),
      Stats: cloudflare.F([]string{"attemptsTotal"}),
      To: cloudflare.F(time.Now()),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Resolution)
}

```

## Responses

### 200

Timeseries query result.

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
    "resolution": "hour",
    "slots": [
      {
        "appName": "Slack",
        "bytesTotal": 1048576,
        "time_bucket": "2024-11-05T00:00:00Z"
      },
      {
        "appName": "Slack",
        "bytesTotal": 2097152,
        "time_bucket": "2024-11-05T01:00:00Z"
      }
    ]
  },
  "success": true
}
```

- `errors` (`art-analytics-query-timeseries.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`art-analytics-query-timeseries.response.200.errors.code`; integer, optional)
    - example: `11005`
  - `message` (`art-analytics-query-timeseries.response.200.errors.message`; string, optional)
    - example: `"art.api.parameter.invalid"`
- `messages` (`art-analytics-query-timeseries.response.200.messages`; array of object, required)
  - `code` (`art-analytics-query-timeseries.response.200.messages.code`; integer, optional)
    - example: `1000`
  - `message` (`art-analytics-query-timeseries.response.200.messages.message`; string, optional)
    - example: `"API in beta: expect breaking changes."`
- `result` (`art-analytics-query-timeseries.response.200.result`; object, required)
  - `resolution` (`art-analytics-query-timeseries.response.200.result.resolution`; string, required) — The resolution used for time bucketing.
    - example: `"hour"`
  - `slots` (`art-analytics-query-timeseries.response.200.result.slots`; array of object, required) — Time-bucketed result rows. Each slot contains a `time_bucket` field plus the requested stats and group-by dimensions.
    - example: `[{"attemptsTotal":1234,"country":"US","time_bucket":"2024-11-05T00:00:00Z"}]`
- `success` (`art-analytics-query-timeseries.response.200.success`; boolean, required)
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

- `errors` (`art-analytics-query-timeseries.response.400.errors`; array of object, required)
  - `code` (`art-analytics-query-timeseries.response.400.errors.code`; integer, optional)
    - example: `11005`
  - `message` (`art-analytics-query-timeseries.response.400.errors.message`; string, optional)
    - example: `"art.api.parameter.invalid"`
- `messages` (`art-analytics-query-timeseries.response.400.messages`; array of object, required)
  - `code` (`art-analytics-query-timeseries.response.400.messages.code`; integer, optional)
    - example: `1000`
  - `message` (`art-analytics-query-timeseries.response.400.messages.message`; string, optional)
    - example: `"API in beta: expect breaking changes."`
- `success` (`art-analytics-query-timeseries.response.400.success`; boolean, required)
  - example: `false`
- `result` (`art-analytics-query-timeseries.response.400.result`; object, optional, nullable)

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

- `errors` (`art-analytics-query-timeseries.response.401.errors`; array of object, required)
  - `code` (`art-analytics-query-timeseries.response.401.errors.code`; integer, optional)
    - example: `11005`
  - `message` (`art-analytics-query-timeseries.response.401.errors.message`; string, optional)
    - example: `"art.api.parameter.invalid"`
- `messages` (`art-analytics-query-timeseries.response.401.messages`; array of object, required)
  - `code` (`art-analytics-query-timeseries.response.401.messages.code`; integer, optional)
    - example: `1000`
  - `message` (`art-analytics-query-timeseries.response.401.messages.message`; string, optional)
    - example: `"API in beta: expect breaking changes."`
- `success` (`art-analytics-query-timeseries.response.401.success`; boolean, required)
  - example: `false`
- `result` (`art-analytics-query-timeseries.response.401.result`; object, optional, nullable)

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

- `errors` (`art-analytics-query-timeseries.response.403.errors`; array of object, required)
  - `code` (`art-analytics-query-timeseries.response.403.errors.code`; integer, optional)
    - example: `11005`
  - `message` (`art-analytics-query-timeseries.response.403.errors.message`; string, optional)
    - example: `"art.api.parameter.invalid"`
- `messages` (`art-analytics-query-timeseries.response.403.messages`; array of object, required)
  - `code` (`art-analytics-query-timeseries.response.403.messages.code`; integer, optional)
    - example: `1000`
  - `message` (`art-analytics-query-timeseries.response.403.messages.message`; string, optional)
    - example: `"API in beta: expect breaking changes."`
- `success` (`art-analytics-query-timeseries.response.403.success`; boolean, required)
  - example: `false`
- `result` (`art-analytics-query-timeseries.response.403.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/analytics/query/methods/timeseries/index.md
