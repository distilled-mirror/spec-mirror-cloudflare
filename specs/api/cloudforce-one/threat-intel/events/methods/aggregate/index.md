---
title: "Aggregate events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Aggregate events

Path: API Reference › Cloudforce One › Threat Intel › Events

`GET /accounts/{account_id}/cloudforce-one/events/aggregate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/aggregate`

Counts events grouped by one or more columns, such as `attacker` or `targetIndustry`. Optionally filter by date range and group the counts by day.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventAggregate.path.account_id`; string, required) — Account ID.

## Query parameters

- `aggregateBy` (`get_EventAggregate.query.aggregateBy`; string, required) — Column(s) to aggregate by - single column or comma-separated list (e.g., 'attacker', 'targetIndustry', 'attacker,targetIndustry'). With `tags`, an event counts once for each of its tags, in the bucket counts and in `total`, and events without tags count as `Unknown`; `tags` is not supported for analytics datasets.
- `datasetId` (`get_EventAggregate.query.datasetId`; array of string, optional) — Dataset UUIDs to filter by, or one standalone scope value: 'all'/'*' or 'operational' for readable intelligence datasets (isAnalytics=false), or 'analytics' for readable analytics datasets (isAnalytics=true). Scope values query at most 50 datasets. If not provided, uses the default dataset.
- `startDate` (`get_EventAggregate.query.startDate`; string, optional) — Start date for filtering (ISO 8601 format, e.g., '2024-01-01')
- `endDate` (`get_EventAggregate.query.endDate`; string, optional) — End date for filtering (ISO 8601 format, e.g., '2024-12-31')
- `groupByDate` (`get_EventAggregate.query.groupByDate`; boolean, optional) — Whether to group results by date (daily aggregation)
- `limit` (`get_EventAggregate.query.limit`; number, optional) — Maximum number of results to return
  - default: `100`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events aggregate \
    --aggregate-by <aggregate-by>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/aggregate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "aggregateBy=$AGGREGATEBY"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const aggregates = await client.cloudforceOne.threatEvents.aggregate.list({
  account_id: 'account_id',
  aggregateBy: 'aggregateBy',
});

console.log(aggregates.aggregateBy);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
aggregates = client.cloudforce_one.threat_events.aggregate.list(
    account_id="account_id",
    aggregate_by="aggregateBy",
)
print(aggregates.aggregate_by)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  aggregates, err := client.CloudforceOne.ThreatEvents.Aggregate.List(context.TODO(), cloudforce_one.ThreatEventAggregateListParams{
    AccountID: cloudflare.F("account_id"),
    AggregateBy: cloudflare.F("aggregateBy"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", aggregates.AggregateBy)
}

```

## Responses

### 200

Returns aggregated event data.

#### Example

```json
{
  "aggregateBy": "string",
  "aggregations": [
    {
      "property1": "string",
      "property2": "string",
      "count": 0,
      "date": "string"
    }
  ],
  "dateRange": {
    "endDate": "string",
    "startDate": "string"
  },
  "total": 0
}
```

- `aggregateBy` (`get_EventAggregate.response.200.aggregateBy`; string, required) — Column(s) that were aggregated by
- `aggregations` (`get_EventAggregate.response.200.aggregations`; array of unknown, required) — Array of aggregation results with dynamic fields based on aggregateBy columns
  - `count` (`get_EventAggregate.response.200.aggregations.count`; number, required) — Number of events for this aggregation
  - `date` (`get_EventAggregate.response.200.aggregations.date`; string, optional) — Date (if groupByDate is true)
- `total` (`get_EventAggregate.response.200.total`; number, required) — Total number of events in the aggregation
- `dateRange` (`get_EventAggregate.response.200.dateRange`; object, optional) — Date range used for filtering
  - `endDate` (`get_EventAggregate.response.200.dateRange.endDate`; string, optional)
  - `startDate` (`get_EventAggregate.response.200.dateRange.startDate`; string, optional)

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_EventAggregate.response.400.errors`; array of object, required)
  - `message` (`get_EventAggregate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventAggregate.response.400.result`; object, required)
- `success` (`get_EventAggregate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/aggregate/index.md
