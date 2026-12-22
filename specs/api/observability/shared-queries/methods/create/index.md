---
title: "Create a sharable link to a query result"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a sharable link to a query result

Path: API Reference › Observability › Shared Queries

`POST /accounts/{account_id}/workers/observability/shared/query`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/shared/query`

Shared queries store the results of a previously run query, allowing you to share the results with others.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`shared.query.post.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Create a sharable link to a query result.

- `queryId` (`shared.query.post.queryId`; string, required) — Identifier for the query. Always required, including for ad-hoc queries that provide parameters inline. When parameters are omitted, this ID is used to load a previously saved query's parameters. When providing parameters inline, pass any identifier (e.g. an ad-hoc ID); it is not used to look up a saved query.
- `timeframe` (`shared.query.post.timeframe`; object, required) — Timeframe for the query using Unix timestamps in milliseconds. 'from' must be earlier than 'to'. Narrower timeframes produce faster responses and more specific results.
  - `from` (`shared.query.post.timeframe.from`; integer, required) — Start timestamp for the query timeframe. Unix timestamp in milliseconds
    - maximum: `253402300799999` · minimum: `0`
  - `to` (`shared.query.post.timeframe.to`; integer, required) — End timestamp for the query timeframe. Unix timestamp in milliseconds
    - maximum: `253402300799999` · minimum: `0`
- `chart` (`shared.query.post.chart`; boolean, optional) — When true, includes time-series data in the response.
- `chartType` (`shared.query.post.chartType`; string, optional) — Controls the SQL shape and response payload for the 'calculations' view. Omitted or 'timeseries_and_aggregate': current behaviour — both the time-series and aggregate queries. 'timeseries': time-series only. 'aggregate': aggregate only. 'distribution': a bucketed 2D histogram (time × value buckets) returned in 'distribution' instead of 'calculations'. 'distribution' is not compatible with 'compare' — combining them returns a 400.
  - one of `"timeseries_and_aggregate"`, `"timeseries"`, `"aggregate"`, `"distribution"`
- `compare` (`shared.query.post.compare`; boolean, optional) — When true, includes a comparison dataset from the previous time period of equal length.
- `distributionScale` (`shared.query.post.distributionScale`; string, optional) — Value-axis bucketing for chartType 'distribution'. Omitted or 'log': geometric buckets, best for heavy-tailed latency. 'linear': fixed-width buckets, clearer for narrow or additive ranges. Ignored for other chartTypes. The response echoes the scheme used in distribution.bucketMode.
  - one of `"log"`, `"linear"`
- `dry` (`shared.query.post.dry`; boolean, optional) — When true, executes the query without persisting the results. Useful for validation or previewing.
  - default: `false`
- `granularity` (`shared.query.post.granularity`; number, optional) — Time-series bucket size in milliseconds (minimum 1000ms, clamped to at most 2000 buckets for the requested timeframe). Omit to auto-detect (~60 buckets).
- `ignoreSeries` (`shared.query.post.ignoreSeries`; boolean, optional) — When true, omits time-series data from the response and returns only aggregated values. Reduces response size when series are not needed.
  - default: `false`
- `limit` (`shared.query.post.limit`; number, optional) — Maximum number of events to return when view is 'events'. Also controls the number of group-by rows when view is 'calculations'.
  - maximum: `2000` · default: `50`
- `offset` (`shared.query.post.offset`; string, optional) — Cursor for pagination in event, trace, invocation, and agent views. Pass the $metadata.id of the last event, the trace cursor, or AgentRun.id to fetch the next page.
- `offsetBy` (`shared.query.post.offsetBy`; number, optional) — Numeric offset for paginating grouped/pattern results (top-N lists). Use together with limit. Not used by cursor-based pagination.
- `offsetDirection` (`shared.query.post.offsetDirection`; string, optional) — Pagination direction: 'next' for forward, 'prev' for backward.
- `parameters` (`shared.query.post.parameters`; object, optional) — Query parameters defining what data to retrieve — filters, calculations, group-bys, and ordering. In practice this should always be provided for ad-hoc queries. Only omit when executing a previously saved query by queryId. Use the keys and values endpoints to discover available fields before building filters.
  - `calculations` (`shared.query.post.parameters.calculations`; array\<one of\>, optional) — Aggregation calculations to compute (e.g. count, avg, p99). Each calculation produces aggregate values and optional time-series data.
    - every option has:
      - `alias` (`<option>.alias`; string, optional) — Custom label for this calculation in the results. Useful for distinguishing multiple calculations.
      - `keyType` (`<option>.keyType`; string, optional) — Data type of the key. Required when key is provided to ensure correct aggregation.
        - one of `"string"`, `"number"`, `"boolean"`
    - one of the following, each adding:
      - `object` (`shared.query.post.parameters.calculations.1`)
        - `operator` (`shared.query.post.parameters.calculations.1.operator`; string, required) — Aggregation operator to apply. Examples: count, avg, sum, min, max, median, p90, p95, p99, uniq, stddev, variance.
          - one of `"count"`, `"COUNT"`
        - `key` (`shared.query.post.parameters.calculations.1.key`; string, optional) — Field name to calculate over. Must exist in the data. Verify with the keys endpoint. Required for every operator except `count`, which aggregates whole rows and may omit it.
      - `object` (`shared.query.post.parameters.calculations.2`)
        - `key` (`shared.query.post.parameters.calculations.2.key`; string, required) — Field name to calculate over. Must exist in the data. Verify with the keys endpoint. Required for every operator except `count`, which aggregates whole rows and may omit it.
          - pattern: `\S`
        - `operator` (`shared.query.post.parameters.calculations.2.operator`; string, required) — Aggregation operator to apply. Examples: count, avg, sum, min, max, median, p90, p95, p99, uniq, stddev, variance.
          - one of `"uniq"`, `"max"`, `"min"`, `"sum"`, `"avg"`, `"median"`, `"p001"`, `"p01"`, `"p05"`, `"p10"`, `"p25"`, `"p75"`, `"p90"`, `"p95"`, `"p99"`, `"p999"`, `"stddev"`, `"variance"`, `"COUNT_DISTINCT"`, `"MAX"`, `"MIN"`, `"SUM"`, `"AVG"`, `"MEDIAN"`, `"P001"`, `"P01"`, `"P05"`, `"P10"`, `"P25"`, `"P75"`, `"P90"`, `"P95"`, `"P99"`, `"P999"`, `"STDDEV"`, `"VARIANCE"`
    - discriminator: `operator`
  - `datasets` (`shared.query.post.parameters.datasets`; array of string, optional) — Datasets to query. Leave empty to query all available datasets.
    - example: `[]`
  - `filterCombination` (`shared.query.post.parameters.filterCombination`; string, optional) — Logical operator for combining top-level filters: 'and' (all must match) or 'or' (any must match). Defaults to 'and'.
    - one of `"and"`, `"or"`, `"AND"`, `"OR"`
  - `filters` (`shared.query.post.parameters.filters`; array\<unknown\>, optional) — Filters to narrow query results. Use the keys and values endpoints to discover available fields before building filters. Supports nested groups via kind: 'group'. Maximum nesting depth is 4.
    - any of the following:
      - `object`
        - `filterCombination` (`shared.query.post.parameters.filters.1.filterCombination`; string, required) — Logical operator for combining child filters: 'and' (all must match) or 'or' (any must match).
          - one of `"and"`, `"or"`, `"AND"`, `"OR"`
        - `filters` (`shared.query.post.parameters.filters.1.filters`; array of workers-observability\_filter\_node, required) — Child filter nodes. Each can be a leaf filter or another nested group.
          - any of the following:
            - `object`
              - `filterCombination` (`shared.query.post.parameters.filters.1.filters.1.filterCombination`; string, required)
                - one of `"and"`, `"or"`, `"AND"`, `"OR"`
              - `filters` (`shared.query.post.parameters.filters.1.filters.1.filters`; array of workers-observability\_filter\_node, required)
                - any of the following: `object`, `workers-observability_filter_leaf`
              - `kind` (`shared.query.post.parameters.filters.1.filters.1.kind`; string, required)
                - one of `"group"`
            - `workers-observability_filter_leaf`
        - `kind` (`shared.query.post.parameters.filters.1.kind`; string, required) — Discriminator indicating this is a nested filter group.
          - one of `"group"`
      - `workers-observability_filter_leaf`
        - `key` (`workers-observability_filter_leaf.key`; string, required) — Filter field name. Use verified keys from previous query results or the keys endpoint. Common keys include $metadata.service, $metadata.origin, $metadata.trigger, $metadata.message, and $metadata.error.
        - `operation` (`workers-observability_filter_leaf.operation`; string, required) — Comparison operator. String operators: includes, not_includes, starts_with, ends_with, regex. Existence: exists, is_null. Set membership: in, not_in (comma-separated values). Numeric: eq, neq, gt, gte, lt, lte.
          - one of `"includes"`, `"not_includes"`, `"starts_with"`, `"ends_with"`, `"regex"`, `"exists"`, `"is_null"`, `"in"`, `"not_in"`, `"eq"`, `"neq"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"="`, `"!="`, `">"`, `">="`, `"<"`, `"<="`, `"INCLUDES"`, `"DOES_NOT_INCLUDE"`, `"MATCH_REGEX"`, `"EXISTS"`, `"DOES_NOT_EXIST"`, `"IN"`, `"NOT_IN"`, `"STARTS_WITH"`, `"ENDS_WITH"`
        - `type` (`workers-observability_filter_leaf.type`; string, required) — Data type of the filter field. Must match the actual type of the key being filtered.
          - one of `"string"`, `"number"`, `"boolean"`
        - `kind` (`workers-observability_filter_leaf.kind`; string, optional) — Discriminator for leaf filter nodes. Always 'filter' when present; may be omitted.
          - one of `"filter"`
        - `value` (`workers-observability_filter_leaf.value`; any of, optional) — Comparison value. Must match actual values in your data — verify with the values endpoint. Ensure the value type (string/number/boolean) matches the field type. String comparisons are case-sensitive. Regex uses RE2 syntax (no lookaheads/lookbehinds).
          - any of the following: `string`, `number`, `boolean`
  - `groupBys` (`shared.query.post.parameters.groupBys`; array of object, optional) — Fields to group calculation results by. Only applicable when the query view is 'calculations'. Produces per-group aggregate values.
    - `type` (`shared.query.post.parameters.groupBys.type`; string, required) — Data type of the group-by field.
      - one of `"string"`, `"number"`, `"boolean"`
    - `value` (`shared.query.post.parameters.groupBys.value`; string, required) — Field name to group results by (e.g. $metadata.service, $metadata.statusCode). Group-bys name the field with `value`, not `key` as filters, calculations and havings do.
  - `havings` (`shared.query.post.parameters.havings`; array of object, optional) — Post-aggregation filters applied to calculation results. Use to filter groups after aggregation (e.g. only groups where count > 100).
    - `key` (`shared.query.post.parameters.havings.key`; string, required) — Calculation alias or operator to filter on after aggregation.
    - `operation` (`shared.query.post.parameters.havings.operation`; string, required) — Numeric comparison operator: eq, neq, gt, gte, lt, lte.
      - one of `"eq"`, `"neq"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
    - `value` (`shared.query.post.parameters.havings.value`; number, required) — Threshold value to compare the calculation result against.
  - `limit` (`shared.query.post.parameters.limit`; integer, optional) — Maximum number of group-by rows to return in calculation results. A value of 10 is a sensible default for most use cases.
    - maximum: `2000` · minimum: `0`
  - `needle` (`shared.query.post.parameters.needle`; object, optional) — Full-text search expression applied across all event fields. Matches events containing the specified text.
    - `value` (`shared.query.post.parameters.needle.value`; any of, required) — The text or pattern to search for.
      - maxLength: `1000`
      - any of the following: `string`, `number`, `boolean`
    - `isRegex` (`shared.query.post.parameters.needle.isRegex`; boolean, optional) — When true, treats the value as a regular expression (RE2 syntax).
    - `matchCase` (`shared.query.post.parameters.needle.matchCase`; boolean, optional) — When true, performs a case-sensitive search. Defaults to case-insensitive.
  - `orderBy` (`shared.query.post.parameters.orderBy`; object, optional) — Ordering for grouped calculation results. Only effective when a group-by is present.
    - `value` (`shared.query.post.parameters.orderBy.value`; string, required) — Alias of the calculation to order results by. Must match the alias (or operator) of a calculation in the query.
    - `order` (`shared.query.post.parameters.orderBy.order`; string, optional) — Sort direction: 'asc' for ascending, 'desc' for descending.
      - one of `"asc"`, `"desc"`
- `view` (`shared.query.post.view`; string, optional) — Controls the shape of the response. 'events': individual log lines matching the query. 'calculations': aggregated metrics (count, avg, p99, etc.) with optional group-by breakdowns and time-series. 'invocations': events grouped by request ID. 'traces': distributed trace list (and optionally summaries when chart is true). 'trace-summaries': slowest distributed trace summaries for the scatter chart. 'agents': agent-specific trace summaries.
  - one of `"traces"`, `"trace-summaries"`, `"events"`, `"calculations"`, `"invocations"`, `"requests"`, `"agents"` · default: `"calculations"`

## Example request

```json
{
  "chart": true,
  "chartType": "timeseries_and_aggregate",
  "compare": true,
  "distributionScale": "log",
  "dry": false,
  "granularity": 0,
  "ignoreSeries": false,
  "limit": 50,
  "offset": "string",
  "offsetBy": 0,
  "offsetDirection": "string",
  "parameters": {
    "calculations": [
      {
        "alias": "string",
        "key": "string",
        "keyType": "string",
        "operator": "count"
      }
    ],
    "datasets": [],
    "filterCombination": "and",
    "filters": [
      {
        "filterCombination": "and",
        "filters": [
          {
            "filterCombination": "and",
            "filters": [
              {
                "filters": []
              }
            ],
            "kind": "group"
          }
        ],
        "kind": "group"
      }
    ],
    "groupBys": [
      {
        "type": "string",
        "value": "string"
      }
    ],
    "havings": [
      {
        "key": "string",
        "operation": "eq",
        "value": 0
      }
    ],
    "limit": 2000,
    "needle": {
      "isRegex": true,
      "matchCase": true,
      "value": "string"
    },
    "orderBy": {
      "order": "asc",
      "value": "string"
    }
  },
  "queryId": "string",
  "timeframe": {
    "from": 253402300799999,
    "to": 253402300799999
  },
  "view": "traces"
}
```

## Code samples

### cf CLI

```cf
cf o11y shared-queries create \
    --query-id <query-id> \
    --timeframe-from <timeframe-from> \
    --timeframe-to <timeframe-to>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/shared/query \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"queryId":"<queryId>","timeframe":{"from":0,"to":0}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const sharedQuery = await client.workers.observability.sharedQueries.create({
  account_id: 'account_id',
  queryId: 'queryId',
  timeframe: { from: 0, to: 0 },
});

console.log(sharedQuery.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
shared_query = client.workers.observability.shared_queries.create(
    account_id="account_id",
    query_id="queryId",
    timeframe={
        "from": 0,
        "to": 0,
    },
)
print(shared_query.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  sharedQuery, err := client.Workers.Observability.SharedQueries.New(context.TODO(), workers.ObservabilitySharedQueryNewParams{
    AccountID: cloudflare.F("account_id"),
    QueryID: cloudflare.F("queryId"),
    Timeframe: cloudflare.F(workers.ObservabilitySharedQueryNewParamsTimeframe{
      From: cloudflare.F(int64(0)),
      To: cloudflare.F(int64(0)),
    }),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sharedQuery.ID)
}

```

## Responses

### 200

Successful request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "Successful request"
    }
  ],
  "result": {
    "id": "string"
  },
  "success": true
}
```

- `errors` (`shared.query.post.response.200.errors`; array of object, required)
  - `message` (`shared.query.post.response.200.errors.message`; string, required)
- `messages` (`shared.query.post.response.200.messages`; array of object, required)
  - `message` (`shared.query.post.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`shared.query.post.response.200.result`; object, required)
  - `id` (`shared.query.post.response.200.result.id`; string, required) — Specify the ID of the shared query.
- `success` (`shared.query.post.response.200.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Bad Request"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`shared.query.post.response.400.errors`; array of object, required)
  - `message` (`shared.query.post.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`shared.query.post.response.400.errors.detail`; string, optional)
- `messages` (`shared.query.post.response.400.messages`; array of object, required)
  - `message` (`shared.query.post.response.400.messages.message`; string, required)
- `success` (`shared.query.post.response.400.success`; boolean, required)
  - one of `false`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Unauthorized"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`shared.query.post.response.401.errors`; array of object, required)
  - `message` (`shared.query.post.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`shared.query.post.response.401.errors.detail`; string, optional)
- `messages` (`shared.query.post.response.401.messages`; array of object, required)
  - `message` (`shared.query.post.response.401.messages.message`; string, required)
- `success` (`shared.query.post.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Forbidden"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`shared.query.post.response.403.errors`; array of object, required)
  - `message` (`shared.query.post.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`shared.query.post.response.403.errors.detail`; string, optional)
- `messages` (`shared.query.post.response.403.messages`; array of object, required)
  - `message` (`shared.query.post.response.403.messages.message`; string, required)
- `success` (`shared.query.post.response.403.success`; boolean, required)
  - one of `false`

### 429

Too many requests

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Too many requests"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`shared.query.post.response.429.errors`; array of object, required)
  - `message` (`shared.query.post.response.429.errors.message`; string, required)
    - one of `"Too many requests"`
  - `detail` (`shared.query.post.response.429.errors.detail`; string, optional)
- `messages` (`shared.query.post.response.429.messages`; array of object, required)
  - `message` (`shared.query.post.response.429.messages.message`; string, required)
- `success` (`shared.query.post.response.429.success`; boolean, required)
  - one of `false`

### 500

Internal error

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Internal error"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`shared.query.post.response.500.errors`; array of object, required)
  - `message` (`shared.query.post.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`shared.query.post.response.500.errors.detail`; string, optional)
- `messages` (`shared.query.post.response.500.messages`; array of object, required)
  - `message` (`shared.query.post.response.500.messages.message`; string, required)
- `success` (`shared.query.post.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/shared-queries/methods/create/index.md
