---
title: "Save query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Save query

Path: API Reference › Observability › Queries

`POST /accounts/{account_id}/workers/observability/queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/queries`

Persist query for later use.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`queries.post.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Specify the new contents of the query.

- `description` (`queries.post.description`; string, required, nullable)
  - maxLength: `1000` · example: `"Query description"`
- `name` (`queries.post.name`; string, required) — Query name
  - maxLength: `250` · minLength: `1`
- `parameters` (`queries.post.parameters`; object, required)
  - `calculations` (`queries.post.parameters.calculations`; array\<one of\>, optional) — Create Calculations to compute as part of the query.
    - every option has:
      - `alias` (`<option>.alias`; string, optional)
      - `keyType` (`<option>.keyType`; string, optional)
        - one of `"string"`, `"number"`, `"boolean"`
    - one of the following, each adding:
      - `object` (`queries.post.parameters.calculations.1`)
        - `operator` (`queries.post.parameters.calculations.1.operator`; string, required)
          - one of `"count"`, `"COUNT"`
        - `key` (`queries.post.parameters.calculations.1.key`; string, optional)
      - `object` (`queries.post.parameters.calculations.2`)
        - `key` (`queries.post.parameters.calculations.2.key`; string, required)
          - pattern: `\S`
        - `operator` (`queries.post.parameters.calculations.2.operator`; string, required)
          - one of `"uniq"`, `"max"`, `"min"`, `"sum"`, `"avg"`, `"median"`, `"p001"`, `"p01"`, `"p05"`, `"p10"`, `"p25"`, `"p75"`, `"p90"`, `"p95"`, `"p99"`, `"p999"`, `"stddev"`, `"variance"`, `"COUNT_DISTINCT"`, `"MAX"`, `"MIN"`, `"SUM"`, `"AVG"`, `"MEDIAN"`, `"P001"`, `"P01"`, `"P05"`, `"P10"`, `"P25"`, `"P75"`, `"P90"`, `"P95"`, `"P99"`, `"P999"`, `"STDDEV"`, `"VARIANCE"`
    - discriminator: `operator`
  - `datasets` (`queries.post.parameters.datasets`; array of string, optional) — Set the Datasets to query. Leave it empty to query all the datasets.
    - example: `[]`
  - `filterCombination` (`queries.post.parameters.filterCombination`; string, optional) — Set a Flag to describe how to combine the filters on the query.
    - one of `"and"`, `"or"`, `"AND"`, `"OR"`
  - `filters` (`queries.post.parameters.filters`; array of workers-observability\_filter\_node, optional) — Configure the Filters to apply to the query. Supports nested groups via kind: 'group'.
    - any of the following:
      - `object`
        - `filterCombination` (`queries.post.parameters.filters.1.filterCombination`; string, required)
          - one of `"and"`, `"or"`, `"AND"`, `"OR"`
        - `filters` (`queries.post.parameters.filters.1.filters`; array of workers-observability\_filter\_node, required)
          - any of the following: `object`, `workers-observability_filter_leaf`
        - `kind` (`queries.post.parameters.filters.1.kind`; string, required)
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
  - `groupBys` (`queries.post.parameters.groupBys`; array of object, optional) — Define how to group the results of the query.
    - `type` (`queries.post.parameters.groupBys.type`; string, required) — Data type of the group-by field.
      - one of `"string"`, `"number"`, `"boolean"`
    - `value` (`queries.post.parameters.groupBys.value`; string, required) — Field name to group results by (e.g. $metadata.service, $metadata.statusCode). Group-bys name the field with `value`, not `key` as filters, calculations and havings do.
  - `havings` (`queries.post.parameters.havings`; array of object, optional) — Configure the Having clauses that filter on calculations in the query result.
    - `key` (`queries.post.parameters.havings.key`; string, required)
    - `operation` (`queries.post.parameters.havings.operation`; string, required)
      - one of `"eq"`, `"neq"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
    - `value` (`queries.post.parameters.havings.value`; number, required)
  - `limit` (`queries.post.parameters.limit`; integer, optional) — Set a limit on the number of results / records returned by the query
    - maximum: `100` · minimum: `0`
  - `needle` (`queries.post.parameters.needle`; object, optional) — Define an expression to search using full-text search.
    - `value` (`queries.post.parameters.needle.value`; any of, required)
      - maxLength: `1000`
      - any of the following: `string`, `number`, `boolean`
    - `isRegex` (`queries.post.parameters.needle.isRegex`; boolean, optional)
    - `matchCase` (`queries.post.parameters.needle.matchCase`; boolean, optional)
  - `orderBy` (`queries.post.parameters.orderBy`; object, optional) — Configure the order of the results returned by the query.
    - `value` (`queries.post.parameters.orderBy.value`; string, required) — Configure which Calculation to order the results by.
    - `order` (`queries.post.parameters.orderBy.order`; string, optional) — Set the order of the results
      - one of `"asc"`, `"desc"`

## Example request

```json
{
  "description": "Query description",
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
          {
            "filterCombination": "and",
            "filters": [],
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
  }
}
```

## Code samples

### cf CLI

```cf
cf o11y queries create \
    --description <description> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"Query description","name":"<name>","parameters":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const query = await client.workers.observability.queries.create({
  account_id: 'account_id',
  description: 'Query description',
  name: 'x',
  parameters: {},
});

console.log(query.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
query = client.workers.observability.queries.create(
    account_id="account_id",
    description="Query description",
    name="x",
    parameters={},
)
print(query.id)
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
  query, err := client.Workers.Observability.Queries.New(context.TODO(), workers.ObservabilityQueryNewParams{
    AccountID: cloudflare.F("account_id"),
    Description: cloudflare.F("Query description"),
    Name: cloudflare.F("x"),
    Parameters: cloudflare.F(workers.ObservabilityQueryNewParamsParameters{

    }),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", query.ID)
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
    "adhoc": true,
    "created": "2019-08-24T14:15:22Z",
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
            {
              "filterCombination": "and",
              "filters": [],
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
    "updated": "2019-08-24T14:15:22Z",
    "updatedBy": "string"
  },
  "success": true
}
```

- `errors` (`queries.post.response.200.errors`; array of object, required)
  - `message` (`queries.post.response.200.errors.message`; string, required)
- `messages` (`queries.post.response.200.messages`; array of object, required)
  - `message` (`queries.post.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`queries.post.response.200.result`; object, required)
  - `adhoc` (`queries.post.response.200.result.adhoc`; boolean, required) — If the query wasn't explcitly saved
  - `created` (`queries.post.response.200.result.created`; string, required)
    - format: `date-time`
  - `createdBy` (`queries.post.response.200.result.createdBy`; string, required)
  - `description` (`queries.post.response.200.result.description`; string, required, nullable)
    - maxLength: `1000` · example: `"Query description"`
  - `id` (`queries.post.response.200.result.id`; string, required)
  - `name` (`queries.post.response.200.result.name`; string, required) — Query name
    - maxLength: `250` · minLength: `1`
  - `parameters` (`queries.post.response.200.result.parameters`; object, required)
    - `calculations` (`queries.post.response.200.result.parameters.calculations`; array\<one of\>, optional) — Create Calculations to compute as part of the query.
      - every option has:
        - `alias` (`<option>.alias`; string, optional)
        - `keyType` (`<option>.keyType`; string, optional)
          - one of `"string"`, `"number"`, `"boolean"`
      - one of the following, each adding:
        - `object` (`queries.post.response.200.result.parameters.calculations.1`)
          - `operator` (`queries.post.response.200.result.parameters.calculations.1.operator`; string, required)
            - one of `"count"`, `"COUNT"`
          - `key` (`queries.post.response.200.result.parameters.calculations.1.key`; string, optional)
        - `object` (`queries.post.response.200.result.parameters.calculations.2`)
          - `key` (`queries.post.response.200.result.parameters.calculations.2.key`; string, required)
            - pattern: `\S`
          - `operator` (`queries.post.response.200.result.parameters.calculations.2.operator`; string, required)
            - one of `"uniq"`, `"max"`, `"min"`, `"sum"`, `"avg"`, `"median"`, `"p001"`, `"p01"`, `"p05"`, `"p10"`, `"p25"`, `"p75"`, `"p90"`, `"p95"`, `"p99"`, `"p999"`, `"stddev"`, `"variance"`, `"COUNT_DISTINCT"`, `"MAX"`, `"MIN"`, `"SUM"`, `"AVG"`, `"MEDIAN"`, `"P001"`, `"P01"`, `"P05"`, `"P10"`, `"P25"`, `"P75"`, `"P90"`, `"P95"`, `"P99"`, `"P999"`, `"STDDEV"`, `"VARIANCE"`
      - discriminator: `operator`
    - `datasets` (`queries.post.response.200.result.parameters.datasets`; array of string, optional) — Set the Datasets to query. Leave it empty to query all the datasets.
      - example: `[]`
    - `filterCombination` (`queries.post.response.200.result.parameters.filterCombination`; string, optional) — Set a Flag to describe how to combine the filters on the query.
      - one of `"and"`, `"or"`, `"AND"`, `"OR"`
    - `filters` (`queries.post.response.200.result.parameters.filters`; array of workers-observability\_filter\_node, optional) — Configure the Filters to apply to the query. Supports nested groups via kind: 'group'.
      - any of the following:
        - `object`
          - `filterCombination` (`queries.post.response.200.result.parameters.filters.1.filterCombination`; string, required)
            - one of `"and"`, `"or"`, `"AND"`, `"OR"`
          - `filters` (`queries.post.response.200.result.parameters.filters.1.filters`; array of workers-observability\_filter\_node, required)
            - any of the following: `object`, `workers-observability_filter_leaf`
          - `kind` (`queries.post.response.200.result.parameters.filters.1.kind`; string, required)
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
    - `groupBys` (`queries.post.response.200.result.parameters.groupBys`; array of object, optional) — Define how to group the results of the query.
      - `type` (`queries.post.response.200.result.parameters.groupBys.type`; string, required) — Data type of the group-by field.
        - one of `"string"`, `"number"`, `"boolean"`
      - `value` (`queries.post.response.200.result.parameters.groupBys.value`; string, required) — Field name to group results by (e.g. $metadata.service, $metadata.statusCode). Group-bys name the field with `value`, not `key` as filters, calculations and havings do.
    - `havings` (`queries.post.response.200.result.parameters.havings`; array of object, optional) — Configure the Having clauses that filter on calculations in the query result.
      - `key` (`queries.post.response.200.result.parameters.havings.key`; string, required)
      - `operation` (`queries.post.response.200.result.parameters.havings.operation`; string, required)
        - one of `"eq"`, `"neq"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
      - `value` (`queries.post.response.200.result.parameters.havings.value`; number, required)
    - `limit` (`queries.post.response.200.result.parameters.limit`; integer, optional) — Set a limit on the number of results / records returned by the query
      - maximum: `100` · minimum: `0`
    - `needle` (`queries.post.response.200.result.parameters.needle`; object, optional) — Define an expression to search using full-text search.
      - `value` (`queries.post.response.200.result.parameters.needle.value`; any of, required)
        - maxLength: `1000`
        - any of the following: `string`, `number`, `boolean`
      - `isRegex` (`queries.post.response.200.result.parameters.needle.isRegex`; boolean, optional)
      - `matchCase` (`queries.post.response.200.result.parameters.needle.matchCase`; boolean, optional)
    - `orderBy` (`queries.post.response.200.result.parameters.orderBy`; object, optional) — Configure the order of the results returned by the query.
      - `value` (`queries.post.response.200.result.parameters.orderBy.value`; string, required) — Configure which Calculation to order the results by.
      - `order` (`queries.post.response.200.result.parameters.orderBy.order`; string, optional) — Set the order of the results
        - one of `"asc"`, `"desc"`
  - `updated` (`queries.post.response.200.result.updated`; string, required)
    - format: `date-time`
  - `updatedBy` (`queries.post.response.200.result.updatedBy`; string, required)
- `success` (`queries.post.response.200.success`; boolean, required)
  - one of `true`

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

- `errors` (`queries.post.response.401.errors`; array of object, required)
  - `message` (`queries.post.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`queries.post.response.401.errors.detail`; string, optional)
- `messages` (`queries.post.response.401.messages`; array of object, required)
  - `message` (`queries.post.response.401.messages.message`; string, required)
- `success` (`queries.post.response.401.success`; boolean, required)
  - one of `false`

### 409

Conflict

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Conflict"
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

- `errors` (`queries.post.response.409.errors`; array of object, required)
  - `message` (`queries.post.response.409.errors.message`; string, required)
    - one of `"Conflict"`
  - `detail` (`queries.post.response.409.errors.detail`; string, optional)
- `messages` (`queries.post.response.409.messages`; array of object, required)
  - `message` (`queries.post.response.409.messages.message`; string, required)
- `success` (`queries.post.response.409.success`; boolean, required)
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

- `errors` (`queries.post.response.500.errors`; array of object, required)
  - `message` (`queries.post.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`queries.post.response.500.errors.detail`; string, optional)
- `messages` (`queries.post.response.500.messages`; array of object, required)
  - `message` (`queries.post.response.500.messages.message`; string, required)
- `success` (`queries.post.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/queries/methods/create/index.md
