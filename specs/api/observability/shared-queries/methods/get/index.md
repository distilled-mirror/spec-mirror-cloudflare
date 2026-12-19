---
title: "View a query that has been shared"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# View a query that has been shared

Path: API Reference › Observability › Shared Queries

`GET /accounts/{account_id}/workers/observability/shared/query/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/shared/query/{id}`

Shared queries store the results of a previously run query, allowing you to share the results with others.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`shared.query.get.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`shared.query.get.path.id`; string, required) — Specify the ID of the shared query.

## Query parameters

- `view` (`shared.query.get.query.view`; string, optional) — Select the view of the query result to return, defaults to events.
  - one of `"events"`, `"invocations"`, `"calculations"`

## Code samples

### cf CLI

```cf
cf o11y shared-queries get <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/shared/query/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const sharedQuery = await client.workers.observability.sharedQueries.get('id', {
  account_id: 'account_id',
});

console.log(sharedQuery.run);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
shared_query = client.workers.observability.shared_queries.get(
    id="id",
    account_id="account_id",
)
print(shared_query.run)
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
  sharedQuery, err := client.Workers.Observability.SharedQueries.Get(
    context.TODO(),
    "id",
    workers.ObservabilitySharedQueryGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sharedQuery.Run)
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
    "agents": [
      {
        "agentId": "string",
        "agentName": "string",
        "conversationId": "string",
        "errors": [
          "string"
        ],
        "id": "string",
        "inputTokens": 0,
        "models": [
          "string"
        ],
        "outputTokens": 0,
        "providers": [
          "string"
        ],
        "services": [
          "string"
        ],
        "spans": 0,
        "status": "completed",
        "traceDurationMs": 0,
        "traceEndMs": 0,
        "traceId": "string",
        "traceStartMs": 0
      }
    ],
    "calculations": [
      {
        "aggregates": [
          {
            "count": 0,
            "groups": [
              {}
            ],
            "interval": 0,
            "sampleInterval": 0,
            "value": 0
          }
        ],
        "alias": "string",
        "calculation": "string",
        "series": [
          {
            "data": [
              {
                "groups": []
              }
            ],
            "time": "string"
          }
        ]
      }
    ],
    "compare": [
      {
        "aggregates": [
          {
            "count": 0,
            "groups": [
              {}
            ],
            "interval": 0,
            "sampleInterval": 0,
            "value": 0
          }
        ],
        "alias": "string",
        "calculation": "string",
        "series": [
          {
            "data": [
              {
                "groups": []
              }
            ],
            "time": "string"
          }
        ]
      }
    ],
    "distribution": {
      "bins": [
        "string"
      ],
      "bucketBoundaries": [
        0
      ],
      "bucketMode": "log",
      "buckets": [
        "string"
      ],
      "matrix": [
        [
          0
        ]
      ]
    },
    "events": {
      "count": 0,
      "events": [
        {
          "$containers": {},
          "$metadata": {
            "account": "string",
            "cloudService": "string",
            "coldStart": 0,
            "cost": 0,
            "duration": 0,
            "endTime": 0,
            "endTimeNs": "string",
            "error": "string",
            "errorTemplate": "string",
            "eventSize": 0,
            "fingerprint": "string",
            "id": "string",
            "level": "string",
            "message": "string",
            "messageTemplate": "string",
            "metricName": "string",
            "origin": "string",
            "parentSpanId": "string",
            "provider": "string",
            "rayId": "string",
            "region": "string",
            "requestId": "string",
            "service": "string",
            "spanId": "string",
            "spanName": "string",
            "spanStatus": "unset",
            "spanStatusMessage": "string",
            "stackId": "string",
            "startTime": 0,
            "startTimeNs": "string",
            "statusCode": 0,
            "timestampNs": "string",
            "traceDuration": 0,
            "traceId": "string",
            "transactionName": "string",
            "trigger": "string",
            "type": "string",
            "url": "string"
          },
          "$workers": {
            "durableObjectId": "string",
            "entrypoint": "string",
            "event": {},
            "eventType": "fetch",
            "executionModel": "durableObject",
            "gateway": {
              "requestId": "string"
            },
            "outcome": "string",
            "preview": {
              "id": "string",
              "name": "string",
              "slug": "string"
            },
            "requestId": "string",
            "scriptName": "string",
            "scriptVersion": {
              "id": "string",
              "message": "string",
              "tag": "string"
            },
            "spanId": "string",
            "traceId": "string",
            "truncated": true
          },
          "dataset": "string",
          "links": [
            {
              "spanId": "string",
              "traceId": "string"
            }
          ],
          "source": "string",
          "timestamp": 0
        }
      ],
      "fields": [
        {
          "key": "string",
          "type": "string"
        }
      ],
      "series": [
        {
          "data": [
            {
              "aggregates": {
                "bin": {}
              },
              "count": 0,
              "errors": 0,
              "groups": {},
              "interval": 0,
              "sampleInterval": 0
            }
          ],
          "time": "string"
        }
      ]
    },
    "invocations": {
      "property1": [
        {
          "$containers": {},
          "$metadata": {
            "account": "string",
            "cloudService": "string",
            "coldStart": 0,
            "cost": 0,
            "duration": 0,
            "endTime": 0,
            "endTimeNs": "string",
            "error": "string",
            "errorTemplate": "string",
            "eventSize": 0,
            "fingerprint": "string",
            "id": "string",
            "level": "string",
            "message": "string",
            "messageTemplate": "string",
            "metricName": "string",
            "origin": "string",
            "parentSpanId": "string",
            "provider": "string",
            "rayId": "string",
            "region": "string",
            "requestId": "string",
            "service": "string",
            "spanId": "string",
            "spanName": "string",
            "spanStatus": "unset",
            "spanStatusMessage": "string",
            "stackId": "string",
            "startTime": 0,
            "startTimeNs": "string",
            "statusCode": 0,
            "timestampNs": "string",
            "traceDuration": 0,
            "traceId": "string",
            "transactionName": "string",
            "trigger": "string",
            "type": "string",
            "url": "string"
          },
          "$workers": {
            "durableObjectId": "string",
            "entrypoint": "string",
            "event": {},
            "eventType": "fetch",
            "executionModel": "durableObject",
            "gateway": {
              "requestId": "string"
            },
            "outcome": "string",
            "preview": {
              "id": "string",
              "name": "string",
              "slug": "string"
            },
            "requestId": "string",
            "scriptName": "string",
            "scriptVersion": {
              "id": "string",
              "message": "string",
              "tag": "string"
            },
            "spanId": "string",
            "traceId": "string",
            "truncated": true
          },
          "dataset": "string",
          "links": [
            {
              "spanId": "string",
              "traceId": "string"
            }
          ],
          "source": "string",
          "timestamp": 0
        }
      ],
      "property2": [
        {
          "$containers": {},
          "$metadata": {
            "account": "string",
            "cloudService": "string",
            "coldStart": 0,
            "cost": 0,
            "duration": 0,
            "endTime": 0,
            "endTimeNs": "string",
            "error": "string",
            "errorTemplate": "string",
            "eventSize": 0,
            "fingerprint": "string",
            "id": "string",
            "level": "string",
            "message": "string",
            "messageTemplate": "string",
            "metricName": "string",
            "origin": "string",
            "parentSpanId": "string",
            "provider": "string",
            "rayId": "string",
            "region": "string",
            "requestId": "string",
            "service": "string",
            "spanId": "string",
            "spanName": "string",
            "spanStatus": "unset",
            "spanStatusMessage": "string",
            "stackId": "string",
            "startTime": 0,
            "startTimeNs": "string",
            "statusCode": 0,
            "timestampNs": "string",
            "traceDuration": 0,
            "traceId": "string",
            "transactionName": "string",
            "trigger": "string",
            "type": "string",
            "url": "string"
          },
          "$workers": {
            "durableObjectId": "string",
            "entrypoint": "string",
            "event": {},
            "eventType": "fetch",
            "executionModel": "durableObject",
            "gateway": {
              "requestId": "string"
            },
            "outcome": "string",
            "preview": {
              "id": "string",
              "name": "string",
              "slug": "string"
            },
            "requestId": "string",
            "scriptName": "string",
            "scriptVersion": {
              "id": "string",
              "message": "string",
              "tag": "string"
            },
            "spanId": "string",
            "traceId": "string",
            "truncated": true
          },
          "dataset": "string",
          "links": [
            {
              "spanId": "string",
              "traceId": "string"
            }
          ],
          "source": "string",
          "timestamp": 0
        }
      ]
    },
    "run": {
      "accountId": "string",
      "created": "string",
      "dry": true,
      "granularity": 0,
      "id": "string",
      "query": {
        "adhoc": true,
        "created": "string",
        "createdBy": "string",
        "description": "Query description",
        "id": "string",
        "name": "string",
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
                {}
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
          "limit": 100,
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
        "updated": "string",
        "updatedBy": "string"
      },
      "statistics": {
        "abr_level": 0,
        "bytes_read": 0,
        "elapsed": 0,
        "rows_read": 0
      },
      "status": "STARTED",
      "timeframe": {
        "from": 253402300799999,
        "to": 253402300799999
      },
      "updated": "string",
      "userId": "string"
    },
    "statistics": {
      "abr_level": 0,
      "bytes_read": 0,
      "elapsed": 0,
      "rows_read": 0
    },
    "traces": [
      {
        "errors": [
          "string"
        ],
        "rootSpanName": "string",
        "rootTransactionName": "string",
        "service": [
          "string"
        ],
        "spans": 0,
        "traceDurationMs": 0,
        "traceEndMs": 0,
        "traceId": "string",
        "traceStartMs": 0
      }
    ]
  },
  "success": true
}
```

- `errors` (`shared.query.get.response.200.errors`; array of object, required)
  - `message` (`shared.query.get.response.200.errors.message`; string, required)
- `messages` (`shared.query.get.response.200.messages`; array of object, required)
  - `message` (`shared.query.get.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`shared.query.get.response.200.result`; object, required) — Complete results of a query run. The populated fields depend on the requested view type (events, calculations, invocations, traces, or agents).
  - `run` (`shared.query.get.response.200.result.run`; object, required) — Represents a single execution of a query against Workers Observability data, including the query definition, execution status, and performance statistics.
    - `accountId` (`shared.query.get.response.200.result.run.accountId`; string, required) — Cloudflare account ID that owns this query run.
    - `dry` (`shared.query.get.response.200.result.run.dry`; boolean, required) — Whether this was a dry run (results not persisted).
    - `granularity` (`shared.query.get.response.200.result.run.granularity`; number, required) — Time-series bucket size in milliseconds used for the query.
    - `id` (`shared.query.get.response.200.result.run.id`; string, required) — Unique identifier for this query run.
    - `query` (`shared.query.get.response.200.result.run.query`; object, required) — A saved query definition with its parameters, metadata, and ownership information.
      - `adhoc` (`shared.query.get.response.200.result.run.query.adhoc`; boolean, required) — If the query wasn't explcitly saved
      - `created` (`shared.query.get.response.200.result.run.query.created`; any of, required)
        - any of the following: `string`, `string`
      - `createdBy` (`shared.query.get.response.200.result.run.query.createdBy`; string, required)
      - `description` (`shared.query.get.response.200.result.run.query.description`; string, required, nullable)
        - maxLength: `1000` · example: `"Query description"`
      - `id` (`shared.query.get.response.200.result.run.query.id`; string, required)
      - `name` (`shared.query.get.response.200.result.run.query.name`; string, required) — Query name
        - maxLength: `250` · minLength: `1`
      - `parameters` (`shared.query.get.response.200.result.run.query.parameters`; object, required)
        - `calculations` (`shared.query.get.response.200.result.run.query.parameters.calculations`; array\<one of\>, optional) — Create Calculations to compute as part of the query.
          - every option has:
            - `alias` (`<option>.alias`; string, optional)
            - `keyType` (`<option>.keyType`; string, optional)
              - one of `"string"`, `"number"`, `"boolean"`
          - one of the following, each adding:
            - `object` (`shared.query.get.response.200.result.run.query.parameters.calculations.1`)
              - `operator` (`shared.query.get.response.200.result.run.query.parameters.calculations.1.operator`; string, required)
                - one of `"count"`, `"COUNT"`
              - `key` (`shared.query.get.response.200.result.run.query.parameters.calculations.1.key`; string, optional)
            - `object` (`shared.query.get.response.200.result.run.query.parameters.calculations.2`)
              - `key` (`shared.query.get.response.200.result.run.query.parameters.calculations.2.key`; string, required)
                - pattern: `\S`
              - `operator` (`shared.query.get.response.200.result.run.query.parameters.calculations.2.operator`; string, required)
                - one of `"uniq"`, `"max"`, `"min"`, `"sum"`, `"avg"`, `"median"`, `"p001"`, `"p01"`, `"p05"`, `"p10"`, `"p25"`, `"p75"`, `"p90"`, `"p95"`, `"p99"`, `"p999"`, `"stddev"`, `"variance"`, `"COUNT_DISTINCT"`, `"MAX"`, `"MIN"`, `"SUM"`, `"AVG"`, `"MEDIAN"`, `"P001"`, `"P01"`, `"P05"`, `"P10"`, `"P25"`, `"P75"`, `"P90"`, `"P95"`, `"P99"`, `"P999"`, `"STDDEV"`, `"VARIANCE"`
          - discriminator: `operator`
        - `datasets` (`shared.query.get.response.200.result.run.query.parameters.datasets`; array of string, optional) — Set the Datasets to query. Leave it empty to query all the datasets.
          - example: `[]`
        - `filterCombination` (`shared.query.get.response.200.result.run.query.parameters.filterCombination`; string, optional) — Set a Flag to describe how to combine the filters on the query.
          - one of `"and"`, `"or"`, `"AND"`, `"OR"`
        - `filters` (`shared.query.get.response.200.result.run.query.parameters.filters`; array of workers-observability\_filter\_node, optional) — Configure the Filters to apply to the query. Supports nested groups via kind: 'group'.
          - any of the following:
            - `object`
              - `filterCombination` (`shared.query.get.response.200.result.run.query.parameters.filters.1.filterCombination`; string, required)
                - one of `"and"`, `"or"`, `"AND"`, `"OR"`
              - `filters` (`shared.query.get.response.200.result.run.query.parameters.filters.1.filters`; array of workers-observability\_filter\_node, required)
                - any of the following: `object`, `workers-observability_filter_leaf`
              - `kind` (`shared.query.get.response.200.result.run.query.parameters.filters.1.kind`; string, required)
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
        - `groupBys` (`shared.query.get.response.200.result.run.query.parameters.groupBys`; array of object, optional) — Define how to group the results of the query.
          - `type` (`shared.query.get.response.200.result.run.query.parameters.groupBys.type`; string, required) — Data type of the group-by field.
            - one of `"string"`, `"number"`, `"boolean"`
          - `value` (`shared.query.get.response.200.result.run.query.parameters.groupBys.value`; string, required) — Field name to group results by (e.g. $metadata.service, $metadata.statusCode). Group-bys name the field with `value`, not `key` as filters, calculations and havings do.
        - `havings` (`shared.query.get.response.200.result.run.query.parameters.havings`; array of object, optional) — Configure the Having clauses that filter on calculations in the query result.
          - `key` (`shared.query.get.response.200.result.run.query.parameters.havings.key`; string, required)
          - `operation` (`shared.query.get.response.200.result.run.query.parameters.havings.operation`; string, required)
            - one of `"eq"`, `"neq"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
          - `value` (`shared.query.get.response.200.result.run.query.parameters.havings.value`; number, required)
        - `limit` (`shared.query.get.response.200.result.run.query.parameters.limit`; integer, optional) — Set a limit on the number of results / records returned by the query
          - maximum: `100` · minimum: `0`
        - `needle` (`shared.query.get.response.200.result.run.query.parameters.needle`; object, optional) — Define an expression to search using full-text search.
          - `value` (`shared.query.get.response.200.result.run.query.parameters.needle.value`; any of, required)
            - maxLength: `1000`
            - any of the following: `string`, `number`, `boolean`
          - `isRegex` (`shared.query.get.response.200.result.run.query.parameters.needle.isRegex`; boolean, optional)
          - `matchCase` (`shared.query.get.response.200.result.run.query.parameters.needle.matchCase`; boolean, optional)
        - `orderBy` (`shared.query.get.response.200.result.run.query.parameters.orderBy`; object, optional) — Configure the order of the results returned by the query.
          - `value` (`shared.query.get.response.200.result.run.query.parameters.orderBy.value`; string, required) — Configure which Calculation to order the results by.
          - `order` (`shared.query.get.response.200.result.run.query.parameters.orderBy.order`; string, optional) — Set the order of the results
            - one of `"asc"`, `"desc"`
      - `updated` (`shared.query.get.response.200.result.run.query.updated`; any of, required)
        - any of the following: `string`, `string`
      - `updatedBy` (`shared.query.get.response.200.result.run.query.updatedBy`; string, required)
    - `status` (`shared.query.get.response.200.result.run.status`; string, required) — Current execution status of the query run.
      - one of `"STARTED"`, `"COMPLETED"`
    - `timeframe` (`shared.query.get.response.200.result.run.timeframe`; object, required) — Time range for the query execution. 'from' must be earlier than 'to'. No fractional milliseconds.
      - `from` (`shared.query.get.response.200.result.run.timeframe.from`; integer, required) — Start timestamp for the query timeframe. Unix timestamp in milliseconds
        - maximum: `253402300799999` · minimum: `0`
      - `to` (`shared.query.get.response.200.result.run.timeframe.to`; integer, required) — End timestamp for the query timeframe. Unix timestamp in milliseconds
        - maximum: `253402300799999` · minimum: `0`
    - `userId` (`shared.query.get.response.200.result.run.userId`; string, required) — ID of the user who initiated the query run.
    - `created` (`shared.query.get.response.200.result.run.created`; string, optional) — ISO-8601 timestamp when the query run was created.
    - `statistics` (`shared.query.get.response.200.result.run.statistics`; object, optional) — Query performance statistics from the database (does not include network latency).
      - `bytes_read` (`shared.query.get.response.200.result.run.statistics.bytes_read`; number, required) — Number of uncompressed bytes read from the table.
      - `elapsed` (`shared.query.get.response.200.result.run.statistics.elapsed`; number, required) — Time in seconds for the query to run.
      - `rows_read` (`shared.query.get.response.200.result.run.statistics.rows_read`; number, required) — Number of rows scanned from the table.
      - `abr_level` (`shared.query.get.response.200.result.run.statistics.abr_level`; number, optional) — The level of Adaptive Bit Rate (ABR) sampling used for the query. If empty the ABR level is 1
    - `updated` (`shared.query.get.response.200.result.run.updated`; string, optional) — ISO-8601 timestamp when the query run was last updated.
  - `statistics` (`shared.query.get.response.200.result.statistics`; object, required) — Query performance statistics from the database. Includes execution time, rows scanned, and bytes read. Does not include network latency.
    - `bytes_read` (`shared.query.get.response.200.result.statistics.bytes_read`; number, required) — Number of uncompressed bytes read from the table.
    - `elapsed` (`shared.query.get.response.200.result.statistics.elapsed`; number, required) — Time in seconds for the query to run.
    - `rows_read` (`shared.query.get.response.200.result.statistics.rows_read`; number, required) — Number of rows scanned from the table.
    - `abr_level` (`shared.query.get.response.200.result.statistics.abr_level`; number, optional) — The level of Adaptive Bit Rate (ABR) sampling used for the query. If empty the ABR level is 1
  - `agents` (`shared.query.get.response.200.result.agents`; array of object, optional) — Agent run summaries. Present when the query view is 'agents'. Each entry represents one trace containing at least one agent invocation.
    - `errors` (`shared.query.get.response.200.result.agents.errors`; array of string, required) — Distinct errors reported by spans in the run.
    - `id` (`shared.query.get.response.200.result.agents.id`; string, required) — Stable pagination cursor for this agent run.
    - `models` (`shared.query.get.response.200.result.agents.models`; array of string, required) — Distinct models reported by chat spans across the run's trace.
    - `providers` (`shared.query.get.response.200.result.agents.providers`; array of string, required) — Distinct GenAI providers reported by chat spans in the run.
    - `services` (`shared.query.get.response.200.result.agents.services`; array of string, required) — Worker services represented in the run's trace.
    - `spans` (`shared.query.get.response.200.result.agents.spans`; number, required) — Number of spans in the run's trace.
    - `status` (`shared.query.get.response.200.result.agents.status`; string, required) — Observed run status.
      - one of `"completed"`, `"error"`
    - `traceDurationMs` (`shared.query.get.response.200.result.agents.traceDurationMs`; number, required) — Total trace duration in milliseconds.
    - `traceEndMs` (`shared.query.get.response.200.result.agents.traceEndMs`; number, required) — End of the run's trace as a Unix epoch in milliseconds.
    - `traceId` (`shared.query.get.response.200.result.agents.traceId`; string, required) — Trace identifier for this agent run.
    - `traceStartMs` (`shared.query.get.response.200.result.agents.traceStartMs`; number, required) — Start of the run's trace as a Unix epoch in milliseconds.
    - `agentId` (`shared.query.get.response.200.result.agents.agentId`; string, optional) — ID from the earliest agent invocation that provides one.
    - `agentName` (`shared.query.get.response.200.result.agents.agentName`; string, optional) — Name from the earliest agent invocation that provides one.
    - `conversationId` (`shared.query.get.response.200.result.agents.conversationId`; string, optional) — Conversation ID from the earliest invocation that provides one.
    - `inputTokens` (`shared.query.get.response.200.result.agents.inputTokens`; number, optional) — Input tokens summed across chat spans in the run's trace; informational, not billing data.
    - `outputTokens` (`shared.query.get.response.200.result.agents.outputTokens`; number, optional) — Output tokens summed across chat spans in the run's trace; informational, not billing data.
  - `calculations` (`shared.query.get.response.200.result.calculations`; array of object, optional) — Aggregated calculation results. Present when the query view is 'calculations'. Contains computed metrics (count, avg, p99, etc.) with optional group-by breakdowns and time-series data.
    - `aggregates` (`shared.query.get.response.200.result.calculations.aggregates`; array of object, required)
      - `count` (`shared.query.get.response.200.result.calculations.aggregates.count`; number, required) — Estimated number of matching events: the sum of the sample intervals of the stored events. It equals the number of stored events when sampleInterval is 1.
      - `interval` (`shared.query.get.response.200.result.calculations.aggregates.interval`; number, required, deprecated) — Deprecated alias of sampleInterval. Always has the same value; use sampleInterval instead.
      - `sampleInterval` (`shared.query.get.response.200.result.calculations.aggregates.sampleInterval`; number, required) — Average sample interval of the matched events. Each stored event has a sample interval of 1 / (the sampling rate applied when it was ingested): the Worker's head_sampling_rate multiplied by any platform sampling applied to the account or script. A value of 1 means none of the matched events were sampled. A value above 1 means count and value are estimated from sampled data, not exact. This is independent of statistics.abr_level.
      - `value` (`shared.query.get.response.200.result.calculations.aggregates.value`; number, required) — Result of the calculation. count, sum, avg, median, and percentiles are weighted by each event's sample interval
      - `groups` (`shared.query.get.response.200.result.calculations.aggregates.groups`; array of object, optional)
        - `key` (`shared.query.get.response.200.result.calculations.aggregates.groups.key`; string, required)
        - `value` (`shared.query.get.response.200.result.calculations.aggregates.groups.value`; any of, required)
          - any of the following: `string`, `number`, `boolean`
    - `calculation` (`shared.query.get.response.200.result.calculations.calculation`; string, required)
    - `series` (`shared.query.get.response.200.result.calculations.series`; array of object, required)
      - `data` (`shared.query.get.response.200.result.calculations.series.data`; array of object, required)
        - `count` (`shared.query.get.response.200.result.calculations.series.data.count`; number, required) — Estimated number of matching events: the sum of the sample intervals of the stored events. It equals the number of stored events when sampleInterval is 1.
        - `interval` (`shared.query.get.response.200.result.calculations.series.data.interval`; number, required, deprecated) — Deprecated alias of sampleInterval. Always has the same value; use sampleInterval instead.
        - `sampleInterval` (`shared.query.get.response.200.result.calculations.series.data.sampleInterval`; number, required) — Average sample interval of the matched events. Each stored event has a sample interval of 1 / (the sampling rate applied when it was ingested): the Worker's head_sampling_rate multiplied by any platform sampling applied to the account or script. A value of 1 means none of the matched events were sampled. A value above 1 means count and value are estimated from sampled data, not exact. This is independent of statistics.abr_level.
        - `value` (`shared.query.get.response.200.result.calculations.series.data.value`; number, required) — Result of the calculation. count, sum, avg, median, and percentiles are weighted by each event's sample interval
        - `firstSeen` (`shared.query.get.response.200.result.calculations.series.data.firstSeen`; string, optional)
        - `groups` (`shared.query.get.response.200.result.calculations.series.data.groups`; array of object, optional)
          - `key` (`shared.query.get.response.200.result.calculations.series.data.groups.key`; string, required)
          - `value` (`shared.query.get.response.200.result.calculations.series.data.groups.value`; any of, required)
            - any of the following: `string`, `number`, `boolean`
        - `lastSeen` (`shared.query.get.response.200.result.calculations.series.data.lastSeen`; string, optional)
      - `time` (`shared.query.get.response.200.result.calculations.series.time`; string, required)
    - `alias` (`shared.query.get.response.200.result.calculations.alias`; string, optional)
  - `compare` (`shared.query.get.response.200.result.compare`; array of object, optional) — Comparison calculation results from the previous time period. Present when the compare option is enabled. Same structure as calculations.
    - `aggregates` (`shared.query.get.response.200.result.compare.aggregates`; array of object, required)
      - `count` (`shared.query.get.response.200.result.compare.aggregates.count`; number, required) — Estimated number of matching events: the sum of the sample intervals of the stored events. It equals the number of stored events when sampleInterval is 1.
      - `interval` (`shared.query.get.response.200.result.compare.aggregates.interval`; number, required, deprecated) — Deprecated alias of sampleInterval. Always has the same value; use sampleInterval instead.
      - `sampleInterval` (`shared.query.get.response.200.result.compare.aggregates.sampleInterval`; number, required) — Average sample interval of the matched events. Each stored event has a sample interval of 1 / (the sampling rate applied when it was ingested): the Worker's head_sampling_rate multiplied by any platform sampling applied to the account or script. A value of 1 means none of the matched events were sampled. A value above 1 means count and value are estimated from sampled data, not exact. This is independent of statistics.abr_level.
      - `value` (`shared.query.get.response.200.result.compare.aggregates.value`; number, required) — Result of the calculation. count, sum, avg, median, and percentiles are weighted by each event's sample interval
      - `groups` (`shared.query.get.response.200.result.compare.aggregates.groups`; array of object, optional)
        - `key` (`shared.query.get.response.200.result.compare.aggregates.groups.key`; string, required)
        - `value` (`shared.query.get.response.200.result.compare.aggregates.groups.value`; any of, required)
          - any of the following: `string`, `number`, `boolean`
    - `calculation` (`shared.query.get.response.200.result.compare.calculation`; string, required)
    - `series` (`shared.query.get.response.200.result.compare.series`; array of object, required)
      - `data` (`shared.query.get.response.200.result.compare.series.data`; array of object, required)
        - `count` (`shared.query.get.response.200.result.compare.series.data.count`; number, required) — Estimated number of matching events: the sum of the sample intervals of the stored events. It equals the number of stored events when sampleInterval is 1.
        - `interval` (`shared.query.get.response.200.result.compare.series.data.interval`; number, required, deprecated) — Deprecated alias of sampleInterval. Always has the same value; use sampleInterval instead.
        - `sampleInterval` (`shared.query.get.response.200.result.compare.series.data.sampleInterval`; number, required) — Average sample interval of the matched events. Each stored event has a sample interval of 1 / (the sampling rate applied when it was ingested): the Worker's head_sampling_rate multiplied by any platform sampling applied to the account or script. A value of 1 means none of the matched events were sampled. A value above 1 means count and value are estimated from sampled data, not exact. This is independent of statistics.abr_level.
        - `value` (`shared.query.get.response.200.result.compare.series.data.value`; number, required) — Result of the calculation. count, sum, avg, median, and percentiles are weighted by each event's sample interval
        - `firstSeen` (`shared.query.get.response.200.result.compare.series.data.firstSeen`; string, optional)
        - `groups` (`shared.query.get.response.200.result.compare.series.data.groups`; array of object, optional)
          - `key` (`shared.query.get.response.200.result.compare.series.data.groups.key`; string, required)
          - `value` (`shared.query.get.response.200.result.compare.series.data.groups.value`; any of, required)
            - any of the following: `string`, `number`, `boolean`
        - `lastSeen` (`shared.query.get.response.200.result.compare.series.data.lastSeen`; string, optional)
      - `time` (`shared.query.get.response.200.result.compare.series.time`; string, required)
    - `alias` (`shared.query.get.response.200.result.compare.alias`; string, optional)
  - `distribution` (`shared.query.get.response.200.result.distribution`; object, optional) — Bucketed 2D histogram of a numeric field over time. Present when chartType is 'distribution'.
    - `bins` (`shared.query.get.response.200.result.distribution.bins`; array of string, required) — Time-bucket labels (ISO-8601 strings), one per matrix column.
    - `bucketBoundaries` (`shared.query.get.response.200.result.distribution.bucketBoundaries`; array of number, required) — Raw bucket edges in the value's native unit, length buckets.length + 1. Used for the colour scale and percentile mapping.
    - `bucketMode` (`shared.query.get.response.200.result.distribution.bucketMode`; string, required) — Bucketing scheme used to derive the boundaries. 'log' produces geometric edges; 'linear' produces fixed-width edges.
      - one of `"log"`, `"linear"`
    - `buckets` (`shared.query.get.response.200.result.distribution.buckets`; array of string, required) — Value-range labels, one per matrix row (e.g. '50–100ms').
    - `matrix` (`shared.query.get.response.200.result.distribution.matrix`; array of array\<number\>, required) — Sampling-corrected counts. matrix[bucketIdx][binIdx] is the estimated number of events in value-bucket 'bucketIdx' during time-bin 'binIdx'.
  - `events` (`shared.query.get.response.200.result.events`; object, optional) — Individual event results. Present when the query view is 'events'. Contains the matching log lines and their metadata.
    - `count` (`shared.query.get.response.200.result.events.count`; number, optional) — Total number of events matching the query (may exceed the number returned due to limits).
    - `events` (`shared.query.get.response.200.result.events.events`; array of object, optional) — List of individual telemetry events matching the query.
      - `$metadata` (`shared.query.get.response.200.result.events.events.$metadata`; object, required) — Structured metadata extracted from the event. These fields are indexed and available for filtering and aggregation.
        - `id` (`shared.query.get.response.200.result.events.events.$metadata.id`; string, required) — Unique event ID. Use as the cursor value for offset-based pagination.
        - `account` (`shared.query.get.response.200.result.events.events.$metadata.account`; string, optional) — Cloudflare account identifier.
        - `cloudService` (`shared.query.get.response.200.result.events.events.$metadata.cloudService`; string, optional) — Cloudflare product that generated this event (e.g. workers, pages).
        - `coldStart` (`shared.query.get.response.200.result.events.events.$metadata.coldStart`; integer, optional)
          - minimum: `0`
        - `cost` (`shared.query.get.response.200.result.events.events.$metadata.cost`; integer, optional) — Estimated cost units for this invocation.
          - minimum: `0`
        - `duration` (`shared.query.get.response.200.result.events.events.$metadata.duration`; integer, optional) — Span duration in milliseconds.
          - minimum: `0`
        - `endTime` (`shared.query.get.response.200.result.events.events.$metadata.endTime`; integer, optional) — Span end time as a Unix epoch in milliseconds.
          - minimum: `0`
        - `endTimeNs` (`shared.query.get.response.200.result.events.events.$metadata.endTimeNs`; string, optional) — Span end time as a Unix epoch in nanoseconds.
        - `error` (`shared.query.get.response.200.result.events.events.$metadata.error`; string, optional) — Error message, present when the log represents an error.
        - `errorTemplate` (`shared.query.get.response.200.result.events.events.$metadata.errorTemplate`; string, optional) — Templatized version of the error message used for grouping similar errors.
        - `eventSize` (`shared.query.get.response.200.result.events.events.$metadata.eventSize`; integer, optional) — Size of the stored telemetry event in bytes.
          - minimum: `0`
        - `fingerprint` (`shared.query.get.response.200.result.events.events.$metadata.fingerprint`; string, optional) — Content-based fingerprint used to group similar events.
        - `level` (`shared.query.get.response.200.result.events.events.$metadata.level`; string, optional) — Log level (e.g. log, debug, info, warn, error).
        - `message` (`shared.query.get.response.200.result.events.events.$metadata.message`; string, optional) — Log message text.
        - `messageTemplate` (`shared.query.get.response.200.result.events.events.$metadata.messageTemplate`; string, optional) — Templatized version of the log message used for grouping similar messages.
        - `metricName` (`shared.query.get.response.200.result.events.events.$metadata.metricName`; string, optional) — Metric name when the event represents a metric data point.
        - `origin` (`shared.query.get.response.200.result.events.events.$metadata.origin`; string, optional) — Origin of the event (e.g. fetch, scheduled, queue).
        - `parentSpanId` (`shared.query.get.response.200.result.events.events.$metadata.parentSpanId`; string, optional) — Span ID of the parent span in the trace hierarchy.
        - `provider` (`shared.query.get.response.200.result.events.events.$metadata.provider`; string, optional) — Infrastructure provider identifier.
        - `rayId` (`shared.query.get.response.200.result.events.events.$metadata.rayId`; string, optional) — Cloudflare Ray ID from the `cf-ray` header of the request that triggered the invocation.
        - `region` (`shared.query.get.response.200.result.events.events.$metadata.region`; string, optional) — Cloudflare data center / region that handled the request.
        - `requestId` (`shared.query.get.response.200.result.events.events.$metadata.requestId`; string, optional) — Cloudflare request ID that ties all logs from a single invocation together.
        - `service` (`shared.query.get.response.200.result.events.events.$metadata.service`; string, optional) — Worker script name that produced this event.
        - `spanId` (`shared.query.get.response.200.result.events.events.$metadata.spanId`; string, optional) — Span ID for this individual unit of work within a trace.
        - `spanName` (`shared.query.get.response.200.result.events.events.$metadata.spanName`; string, optional) — Human-readable name for this span.
        - `spanStatus` (`shared.query.get.response.200.result.events.events.$metadata.spanStatus`; string, optional) — OpenTelemetry span status. Present only on spans. `unset` when the span did not set a status, including spans recorded before status was captured.
          - one of `"unset"`, `"ok"`, `"error"`
        - `spanStatusMessage` (`shared.query.get.response.200.result.events.events.$metadata.spanStatusMessage`; string, optional) — OpenTelemetry span status message. Present only on spans when the status is `error` and a message was set.
        - `stackId` (`shared.query.get.response.200.result.events.events.$metadata.stackId`; string, optional) — Stack / deployment identifier.
        - `startTime` (`shared.query.get.response.200.result.events.events.$metadata.startTime`; integer, optional) — Span start time as a Unix epoch in milliseconds.
          - minimum: `0`
        - `startTimeNs` (`shared.query.get.response.200.result.events.events.$metadata.startTimeNs`; string, optional) — Span start time as a Unix epoch in nanoseconds.
        - `statusCode` (`shared.query.get.response.200.result.events.events.$metadata.statusCode`; integer, optional) — HTTP response status code returned by the Worker.
          - minimum: `0`
        - `timestampNs` (`shared.query.get.response.200.result.events.events.$metadata.timestampNs`; string, optional) — Event time as a Unix epoch in nanoseconds.
        - `traceDuration` (`shared.query.get.response.200.result.events.events.$metadata.traceDuration`; integer, optional) — Total duration of the entire trace in milliseconds.
          - minimum: `0`
        - `traceId` (`shared.query.get.response.200.result.events.events.$metadata.traceId`; string, optional) — Distributed trace ID linking spans across services.
        - `transactionName` (`shared.query.get.response.200.result.events.events.$metadata.transactionName`; string, optional) — Logical transaction name for this request.
        - `trigger` (`shared.query.get.response.200.result.events.events.$metadata.trigger`; string, optional) — What triggered the invocation (e.g. GET /users, POST /orders, queue message).
        - `type` (`shared.query.get.response.200.result.events.events.$metadata.type`; string, optional) — Event type classifier (e.g. cf-worker-event, cf-worker-log).
        - `url` (`shared.query.get.response.200.result.events.events.$metadata.url`; string, optional) — Request URL that triggered the Worker invocation.
      - `dataset` (`shared.query.get.response.200.result.events.events.dataset`; string, required) — The dataset this event belongs to (e.g. cloudflare-workers).
      - `source` (`shared.query.get.response.200.result.events.events.source`; any of, required) — Raw log payload. May be a string or a structured object depending on how the log was emitted.
        - any of the following: `string`, `object`
      - `timestamp` (`shared.query.get.response.200.result.events.events.timestamp`; integer, required) — Event timestamp as a Unix epoch in milliseconds.
        - minimum: `0`
      - `$containers` (`shared.query.get.response.200.result.events.events.$containers`; object, optional) — Cloudflare Containers event information that enriches your logs for identifying and debugging issues.
      - `$workers` (`shared.query.get.response.200.result.events.events.$workers`; any of, optional) — Cloudflare Workers event information that enriches your logs for identifying and debugging issues.
        - every option has:
          - `eventType` (`<option>.eventType`; string, required)
            - one of `"fetch"`, `"scheduled"`, `"alarm"`, `"cron"`, `"queue"`, `"email"`, `"tail"`, `"rpc"`, `"jsrpc"`, `"websocket"`, `"workflow"`, `"connect"`, `"custom"`, `"hibernate"`, `"unknown"`
          - `scriptName` (`<option>.scriptName`; string, required)
          - `durableObjectId` (`<option>.durableObjectId`; string, optional)
          - `entrypoint` (`<option>.entrypoint`; string, optional)
          - `event` (`<option>.event`; object, optional)
          - `executionModel` (`<option>.executionModel`; string, optional)
            - one of `"durableObject"`, `"stateless"`
          - `gateway` (`<option>.gateway`; object, optional)
            - `requestId` (`<option>.gateway.requestId`; string, required)
          - `preview` (`<option>.preview`; object, optional)
            - `id` (`<option>.preview.id`; string, optional)
            - `name` (`<option>.preview.name`; string, optional)
            - `slug` (`<option>.preview.slug`; string, optional)
          - `requestId` (`<option>.requestId`; string, optional)
          - `scriptVersion` (`<option>.scriptVersion`; object, optional)
            - `id` (`<option>.scriptVersion.id`; string, optional)
            - `message` (`<option>.scriptVersion.message`; string, optional)
            - `tag` (`<option>.scriptVersion.tag`; string, optional)
          - `spanId` (`<option>.spanId`; string, optional)
          - `traceId` (`<option>.traceId`; string, optional)
          - `truncated` (`<option>.truncated`; boolean, optional)
        - any of the following, each adding:
          - `object` (`shared.query.get.response.200.result.events.events.$workers.1`)
            - `outcome` (`shared.query.get.response.200.result.events.events.$workers.1.outcome`; string, optional)
          - `object` (`shared.query.get.response.200.result.events.events.$workers.2`)
            - `cpuTimeMs` (`shared.query.get.response.200.result.events.events.$workers.2.cpuTimeMs`; number, required)
            - `outcome` (`shared.query.get.response.200.result.events.events.$workers.2.outcome`; string, required)
            - `wallTimeMs` (`shared.query.get.response.200.result.events.events.$workers.2.wallTimeMs`; number, required)
            - `diagnosticsChannelEvents` (`shared.query.get.response.200.result.events.events.$workers.2.diagnosticsChannelEvents`; array of object, optional)
              - `channel` (`shared.query.get.response.200.result.events.events.$workers.2.diagnosticsChannelEvents.channel`; string, required)
              - `message` (`shared.query.get.response.200.result.events.events.$workers.2.diagnosticsChannelEvents.message`; string, required)
              - `timestamp` (`shared.query.get.response.200.result.events.events.$workers.2.diagnosticsChannelEvents.timestamp`; number, required)
            - `dispatchNamespace` (`shared.query.get.response.200.result.events.events.$workers.2.dispatchNamespace`; string, optional)
      - `links` (`shared.query.get.response.200.result.events.events.links`; array of object, optional) — Span links recorded on this span: the spans it points at, usually in another trace. Empty when it has none; absent where links aren't read, such as live tail.
        - `spanId` (`shared.query.get.response.200.result.events.events.links.spanId`; string, required) — Span ID of the linked span.
        - `traceId` (`shared.query.get.response.200.result.events.events.links.traceId`; string, required) — Trace ID of the linked span.
    - `fields` (`shared.query.get.response.200.result.events.fields`; array of object, optional) — List of fields discovered in the matched events. Useful for building dynamic UIs.
      - `key` (`shared.query.get.response.200.result.events.fields.key`; string, required) — Field name present in the matched events.
      - `type` (`shared.query.get.response.200.result.events.fields.type`; string, required) — Data type of the field (string, number, or boolean).
    - `series` (`shared.query.get.response.200.result.events.series`; array of object, optional) — Time-series data for the matched events, bucketed by the query granularity.
      - `data` (`shared.query.get.response.200.result.events.series.data`; array of object, required)
        - `aggregates` (`shared.query.get.response.200.result.events.series.data.aggregates`; object, required)
          - `_count` (`shared.query.get.response.200.result.events.series.data.aggregates._count`; integer, required, deprecated)
            - minimum: `0`
          - `_interval` (`shared.query.get.response.200.result.events.series.data.aggregates._interval`; number, required, deprecated)
            - minimum: `0`
          - `_firstSeen` (`shared.query.get.response.200.result.events.series.data.aggregates._firstSeen`; string, optional, deprecated)
          - `_lastSeen` (`shared.query.get.response.200.result.events.series.data.aggregates._lastSeen`; string, optional, deprecated)
          - `bin` (`shared.query.get.response.200.result.events.series.data.aggregates.bin`; object, optional, deprecated)
        - `count` (`shared.query.get.response.200.result.events.series.data.count`; number, required) — Estimated number of matching events: the sum of the sample intervals of the stored events. It equals the number of stored events when sampleInterval is 1.
        - `interval` (`shared.query.get.response.200.result.events.series.data.interval`; number, required, deprecated) — Deprecated alias of sampleInterval. Always has the same value; use sampleInterval instead.
        - `sampleInterval` (`shared.query.get.response.200.result.events.series.data.sampleInterval`; number, required) — Average sample interval of the matched events. Each stored event has a sample interval of 1 / (the sampling rate applied when it was ingested): the Worker's head_sampling_rate multiplied by any platform sampling applied to the account or script. A value of 1 means none of the matched events were sampled. A value above 1 means count and value are estimated from sampled data, not exact. This is independent of statistics.abr_level.
        - `errors` (`shared.query.get.response.200.result.events.series.data.errors`; number, optional)
        - `groups` (`shared.query.get.response.200.result.events.series.data.groups`; map of any of, optional) — Groups in the query results.
      - `time` (`shared.query.get.response.200.result.events.series.time`; string, required)
  - `invocations` (`shared.query.get.response.200.result.invocations`; map of array\<object\>, optional) — Events grouped by invocation (request ID). Present when the query view is 'invocations'. Each key is a request ID mapping to all events from that invocation.
  - `traces` (`shared.query.get.response.200.result.traces`; array of object, optional) — Trace summaries matching the query. Present when the query view is 'traces'. Each entry represents a distributed trace with its spans, duration, and services involved.
    - `rootSpanName` (`shared.query.get.response.200.result.traces.rootSpanName`; string, required) — Name of the root span that initiated the trace.
    - `rootTransactionName` (`shared.query.get.response.200.result.traces.rootTransactionName`; string, required) — Logical transaction name for the root span.
    - `service` (`shared.query.get.response.200.result.traces.service`; array of string, required) — List of Worker services involved in the trace.
    - `spans` (`shared.query.get.response.200.result.traces.spans`; number, required) — Total number of spans in the trace.
    - `traceDurationMs` (`shared.query.get.response.200.result.traces.traceDurationMs`; number, required) — Total duration of the trace in milliseconds.
    - `traceEndMs` (`shared.query.get.response.200.result.traces.traceEndMs`; number, required) — Trace end time as a Unix epoch in milliseconds.
    - `traceId` (`shared.query.get.response.200.result.traces.traceId`; string, required) — Unique identifier for the distributed trace.
    - `traceStartMs` (`shared.query.get.response.200.result.traces.traceStartMs`; number, required) — Trace start time as a Unix epoch in milliseconds.
    - `errors` (`shared.query.get.response.200.result.traces.errors`; array of string, optional) — Error messages encountered during the trace, if any.
- `success` (`shared.query.get.response.200.success`; boolean, required)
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

- `errors` (`shared.query.get.response.400.errors`; array of object, required)
  - `message` (`shared.query.get.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`shared.query.get.response.400.errors.detail`; string, optional)
- `messages` (`shared.query.get.response.400.messages`; array of object, required)
  - `message` (`shared.query.get.response.400.messages.message`; string, required)
- `success` (`shared.query.get.response.400.success`; boolean, required)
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

- `errors` (`shared.query.get.response.401.errors`; array of object, required)
  - `message` (`shared.query.get.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`shared.query.get.response.401.errors.detail`; string, optional)
- `messages` (`shared.query.get.response.401.messages`; array of object, required)
  - `message` (`shared.query.get.response.401.messages.message`; string, required)
- `success` (`shared.query.get.response.401.success`; boolean, required)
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

- `errors` (`shared.query.get.response.403.errors`; array of object, required)
  - `message` (`shared.query.get.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`shared.query.get.response.403.errors.detail`; string, optional)
- `messages` (`shared.query.get.response.403.messages`; array of object, required)
  - `message` (`shared.query.get.response.403.messages.message`; string, required)
- `success` (`shared.query.get.response.403.success`; boolean, required)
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

- `errors` (`shared.query.get.response.500.errors`; array of object, required)
  - `message` (`shared.query.get.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`shared.query.get.response.500.errors.detail`; string, optional)
- `messages` (`shared.query.get.response.500.messages`; array of object, required)
  - `message` (`shared.query.get.response.500.messages.message`; string, required)
- `success` (`shared.query.get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/shared-queries/methods/get/index.md
