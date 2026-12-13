---
title: "Aggregate indicators by column(s)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Aggregate indicators by column(s)

Path: API Reference › Cloudforce One › Stakeout › Indicators

`GET /accounts/{account_id}/cloudforce-one/events/indicators/aggregate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/indicators/aggregate`

Aggregate threat indicators by one or more columns (e.g., indicatorType, value) across datasets. Returns top-N groups ordered by count.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_IndicatorAggregate.path.account_id`; string, required) — Account ID.

## Query parameters

- `aggregateBy` (`get_IndicatorAggregate.query.aggregateBy`; string, required) — Column(s) to aggregate by - single column or comma-separated list (e.g., 'indicatorType', 'value', 'indicatorType,value')
- `measure` (`get_IndicatorAggregate.query.measure`; string, optional) — What to count per group: 'indicators' (catalog rows, default) or 'relationships' (linked events per indicator). Use 'relationships' for 'top indicator by event activity'.
  - one of `"indicators"`, `"relationships"` · default: `"indicators"`
- `tagUuid` (`get_IndicatorAggregate.query.tagUuid`; string, optional) — Scope to indicators associated with this tag/actor UUID. Combine with measure=relationships for 'top indicator for an actor'.
- `datasetIds` (`get_IndicatorAggregate.query.datasetIds`; array of string, optional) — Dataset UUIDs to filter by, or one standalone scope value: 'operational' for readable intelligence datasets (isAnalytics=false), 'analytics' for readable analytics datasets (isAnalytics=true), or 'all'/'*' for every readable dataset including analytics datasets. If not provided, aggregates across all accessible datasets, including analytics datasets.
- `createdAfter` (`get_IndicatorAggregate.query.createdAfter`; any of, optional) — Filter indicators created after this date/datetime (ISO 8601, e.g., '2024-01-01' or '2024-01-01T00:00:00Z')
  - any of the following: `string`, `string`
- `createdBefore` (`get_IndicatorAggregate.query.createdBefore`; any of, optional) — Filter indicators created before this date/datetime (ISO 8601, e.g., '2024-12-31' or '2024-12-31T23:59:59Z')
  - any of the following: `string`, `string`
- `eventDateAfter` (`get_IndicatorAggregate.query.eventDateAfter`; string, optional) — For measure=relationships: only count indicator→event links whose relationship was created/observed on or after this date (ISO 8601). Bounds the activity view to recently-observed links. Note: this filters by the relationship's createdAt (link-observation time), not the underlying event's business date.
- `eventDateBefore` (`get_IndicatorAggregate.query.eventDateBefore`; string, optional) — For measure=relationships: only count indicator→event links whose relationship was created/observed on or before this date (ISO 8601). Bounds the activity view by the relationship's createdAt (link-observation time), not the underlying event's business date.
- `limit` (`get_IndicatorAggregate.query.limit`; number, optional) — Maximum number of aggregation results to return (1-100)
  - maximum: `100` · minimum: `1` · default: `10`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/indicators/aggregate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "aggregateBy=$AGGREGATEBY"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const aggregates = await client.cloudforceOne.threatEvents.indicators.aggregate.list({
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
aggregates = client.cloudforce_one.threat_events.indicators.aggregate.list(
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
  aggregates, err := client.CloudforceOne.ThreatEvents.Indicators.Aggregate.List(context.TODO(), cloudforce_one.ThreatEventIndicatorAggregateListParams{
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

Returns aggregated indicator data.

#### Example

```json
{
  "aggregateBy": "string",
  "aggregations": [
    {
      "property1": "string",
      "property2": "string",
      "count": 0
    }
  ],
  "failedDatasets": 0,
  "total": 0
}
```

- `aggregateBy` (`get_IndicatorAggregate.response.200.aggregateBy`; string, required) — Column(s) that were aggregated by
- `aggregations` (`get_IndicatorAggregate.response.200.aggregations`; array of unknown, required) — Array of aggregation results with dynamic fields based on aggregateBy columns
  - `count` (`get_IndicatorAggregate.response.200.aggregations.count`; number, required) — Number of indicators for this aggregation
- `failedDatasets` (`get_IndicatorAggregate.response.200.failedDatasets`; number, required) — Number of datasets whose aggregation failed and were excluded from the result
- `total` (`get_IndicatorAggregate.response.200.total`; number, required) — Total count in the aggregation: indicator rows when measure=indicators, or linked-event rows when measure=relationships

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

- `errors` (`get_IndicatorAggregate.response.400.errors`; array of object, required)
  - `message` (`get_IndicatorAggregate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_IndicatorAggregate.response.400.result`; object, required)
- `success` (`get_IndicatorAggregate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/indicators/methods/aggregate/index.md
