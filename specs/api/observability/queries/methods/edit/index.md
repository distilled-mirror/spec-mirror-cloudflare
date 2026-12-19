---
title: "Update query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update query

Path: API Reference › Observability › Queries

`PATCH /accounts/{account_id}/workers/observability/queries/{queryId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/queries/{queryId}`

Update saved query.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`queries.patch.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `queryId` (`queries.patch.path.queryId`; string, required)

## Request body

_Required._

Specify the new contents of the query.

- `description` (`queries.patch.description`; string, required, nullable)
  - maxLength: `1000` · example: `"Query description"`
- `name` (`queries.patch.name`; string, required) — Query name
  - maxLength: `250` · minLength: `1`
- `parameters` (`queries.patch.parameters`; object, required)
  - `calculations` (`queries.patch.parameters.calculations`; array\<one of\>, optional) — Create Calculations to compute as part of the query.
    - every option has:
      - `alias` (`<option>.alias`; string, optional)
      - `keyType` (`<option>.keyType`; string, optional)
        - one of `"string"`, `"number"`, `"boolean"`
    - one of the following, each adding:
      - `object` (`queries.patch.parameters.calculations.1`)
        - `operator` (`queries.patch.parameters.calculations.1.operator`; string, required)
          - one of `"count"`, `"COUNT"`
        - `key` (`queries.patch.parameters.calculations.1.key`; string, optional)
      - `object` (`queries.patch.parameters.calculations.2`)
        - `key` (`queries.patch.parameters.calculations.2.key`; string, required)
          - pattern: `\S`
        - `operator` (`queries.patch.parameters.calculations.2.operator`; string, required)
          - one of `"uniq"`, `"max"`, `"min"`, `"sum"`, `"avg"`, `"median"`, `"p001"`, `"p01"`, `"p05"`, `"p10"`, `"p25"`, `"p75"`, `"p90"`, `"p95"`, `"p99"`, `"p999"`, `"stddev"`, `"variance"`, `"COUNT_DISTINCT"`, `"MAX"`, `"MIN"`, `"SUM"`, `"AVG"`, `"MEDIAN"`, `"P001"`, `"P01"`, `"P05"`, `"P10"`, `"P25"`, `"P75"`, `"P90"`, `"P95"`, `"P99"`, `"P999"`, `"STDDEV"`, `"VARIANCE"`
    - discriminator: `operator`
  - `datasets` (`queries.patch.parameters.datasets`; array of string, optional) — Set the Datasets to query. Leave it empty to query all the datasets.
    - example: `[]`
  - `filterCombination` (`queries.patch.parameters.filterCombination`; string, optional) — Set a Flag to describe how to combine the filters on the query.
    - one of `"and"`, `"or"`, `"AND"`, `"OR"`
  - `filters` (`queries.patch.parameters.filters`; array of workers-observability\_filter\_node, optional) — Configure the Filters to apply to the query. Supports nested groups via kind: 'group'.
    - any of the following:
      - `object`
        - `filterCombination` (`queries.patch.parameters.filters.1.filterCombination`; string, required)
          - one of `"and"`, `"or"`, `"AND"`, `"OR"`
        - `filters` (`queries.patch.parameters.filters.1.filters`; array of workers-observability\_filter\_node, required)
          - any of the following: `object`, `workers-observability_filter_leaf`
        - `kind` (`queries.patch.parameters.filters.1.kind`; string, required)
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
  - `groupBys` (`queries.patch.parameters.groupBys`; array of object, optional) — Define how to group the results of the query.
    - `type` (`queries.patch.parameters.groupBys.type`; string, required) — Data type of the group-by field.
      - one of `"string"`, `"number"`, `"boolean"`
    - `value` (`queries.patch.parameters.groupBys.value`; string, required) — Field name to group results by (e.g. $metadata.service, $metadata.statusCode). Group-bys name the field with `value`, not `key` as filters, calculations and havings do.
  - `havings` (`queries.patch.parameters.havings`; array of object, optional) — Configure the Having clauses that filter on calculations in the query result.
    - `key` (`queries.patch.parameters.havings.key`; string, required)
    - `operation` (`queries.patch.parameters.havings.operation`; string, required)
      - one of `"eq"`, `"neq"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
    - `value` (`queries.patch.parameters.havings.value`; number, required)
  - `limit` (`queries.patch.parameters.limit`; integer, optional) — Set a limit on the number of results / records returned by the query
    - maximum: `100` · minimum: `0`
  - `needle` (`queries.patch.parameters.needle`; object, optional) — Define an expression to search using full-text search.
    - `value` (`queries.patch.parameters.needle.value`; any of, required)
      - maxLength: `1000`
      - any of the following: `string`, `number`, `boolean`
    - `isRegex` (`queries.patch.parameters.needle.isRegex`; boolean, optional)
    - `matchCase` (`queries.patch.parameters.needle.matchCase`; boolean, optional)
  - `orderBy` (`queries.patch.parameters.orderBy`; object, optional) — Configure the order of the results returned by the query.
    - `value` (`queries.patch.parameters.orderBy.value`; string, required) — Configure which Calculation to order the results by.
    - `order` (`queries.patch.parameters.orderBy.order`; string, optional) — Set the order of the results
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
cf o11y queries edit <queryId> \
    --description <description> \
    --name <name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/queries/$QUERYID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"Query description","name":"<name>","parameters":{}}'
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

- `errors` (`queries.patch.response.200.errors`; array of object, required)
  - `message` (`queries.patch.response.200.errors.message`; string, required)
- `messages` (`queries.patch.response.200.messages`; array of object, required)
  - `message` (`queries.patch.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`queries.patch.response.200.result`; object, required)
  - `adhoc` (`queries.patch.response.200.result.adhoc`; boolean, required) — If the query wasn't explcitly saved
  - `created` (`queries.patch.response.200.result.created`; string, required)
    - format: `date-time`
  - `createdBy` (`queries.patch.response.200.result.createdBy`; string, required)
  - `description` (`queries.patch.response.200.result.description`; string, required, nullable)
    - maxLength: `1000` · example: `"Query description"`
  - `id` (`queries.patch.response.200.result.id`; string, required)
  - `name` (`queries.patch.response.200.result.name`; string, required) — Query name
    - maxLength: `250` · minLength: `1`
  - `parameters` (`queries.patch.response.200.result.parameters`; object, required)
    - `calculations` (`queries.patch.response.200.result.parameters.calculations`; array\<one of\>, optional) — Create Calculations to compute as part of the query.
      - every option has:
        - `alias` (`<option>.alias`; string, optional)
        - `keyType` (`<option>.keyType`; string, optional)
          - one of `"string"`, `"number"`, `"boolean"`
      - one of the following, each adding:
        - `object` (`queries.patch.response.200.result.parameters.calculations.1`)
          - `operator` (`queries.patch.response.200.result.parameters.calculations.1.operator`; string, required)
            - one of `"count"`, `"COUNT"`
          - `key` (`queries.patch.response.200.result.parameters.calculations.1.key`; string, optional)
        - `object` (`queries.patch.response.200.result.parameters.calculations.2`)
          - `key` (`queries.patch.response.200.result.parameters.calculations.2.key`; string, required)
            - pattern: `\S`
          - `operator` (`queries.patch.response.200.result.parameters.calculations.2.operator`; string, required)
            - one of `"uniq"`, `"max"`, `"min"`, `"sum"`, `"avg"`, `"median"`, `"p001"`, `"p01"`, `"p05"`, `"p10"`, `"p25"`, `"p75"`, `"p90"`, `"p95"`, `"p99"`, `"p999"`, `"stddev"`, `"variance"`, `"COUNT_DISTINCT"`, `"MAX"`, `"MIN"`, `"SUM"`, `"AVG"`, `"MEDIAN"`, `"P001"`, `"P01"`, `"P05"`, `"P10"`, `"P25"`, `"P75"`, `"P90"`, `"P95"`, `"P99"`, `"P999"`, `"STDDEV"`, `"VARIANCE"`
      - discriminator: `operator`
    - `datasets` (`queries.patch.response.200.result.parameters.datasets`; array of string, optional) — Set the Datasets to query. Leave it empty to query all the datasets.
      - example: `[]`
    - `filterCombination` (`queries.patch.response.200.result.parameters.filterCombination`; string, optional) — Set a Flag to describe how to combine the filters on the query.
      - one of `"and"`, `"or"`, `"AND"`, `"OR"`
    - `filters` (`queries.patch.response.200.result.parameters.filters`; array of workers-observability\_filter\_node, optional) — Configure the Filters to apply to the query. Supports nested groups via kind: 'group'.
      - any of the following:
        - `object`
          - `filterCombination` (`queries.patch.response.200.result.parameters.filters.1.filterCombination`; string, required)
            - one of `"and"`, `"or"`, `"AND"`, `"OR"`
          - `filters` (`queries.patch.response.200.result.parameters.filters.1.filters`; array of workers-observability\_filter\_node, required)
            - any of the following: `object`, `workers-observability_filter_leaf`
          - `kind` (`queries.patch.response.200.result.parameters.filters.1.kind`; string, required)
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
    - `groupBys` (`queries.patch.response.200.result.parameters.groupBys`; array of object, optional) — Define how to group the results of the query.
      - `type` (`queries.patch.response.200.result.parameters.groupBys.type`; string, required) — Data type of the group-by field.
        - one of `"string"`, `"number"`, `"boolean"`
      - `value` (`queries.patch.response.200.result.parameters.groupBys.value`; string, required) — Field name to group results by (e.g. $metadata.service, $metadata.statusCode). Group-bys name the field with `value`, not `key` as filters, calculations and havings do.
    - `havings` (`queries.patch.response.200.result.parameters.havings`; array of object, optional) — Configure the Having clauses that filter on calculations in the query result.
      - `key` (`queries.patch.response.200.result.parameters.havings.key`; string, required)
      - `operation` (`queries.patch.response.200.result.parameters.havings.operation`; string, required)
        - one of `"eq"`, `"neq"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
      - `value` (`queries.patch.response.200.result.parameters.havings.value`; number, required)
    - `limit` (`queries.patch.response.200.result.parameters.limit`; integer, optional) — Set a limit on the number of results / records returned by the query
      - maximum: `100` · minimum: `0`
    - `needle` (`queries.patch.response.200.result.parameters.needle`; object, optional) — Define an expression to search using full-text search.
      - `value` (`queries.patch.response.200.result.parameters.needle.value`; any of, required)
        - maxLength: `1000`
        - any of the following: `string`, `number`, `boolean`
      - `isRegex` (`queries.patch.response.200.result.parameters.needle.isRegex`; boolean, optional)
      - `matchCase` (`queries.patch.response.200.result.parameters.needle.matchCase`; boolean, optional)
    - `orderBy` (`queries.patch.response.200.result.parameters.orderBy`; object, optional) — Configure the order of the results returned by the query.
      - `value` (`queries.patch.response.200.result.parameters.orderBy.value`; string, required) — Configure which Calculation to order the results by.
      - `order` (`queries.patch.response.200.result.parameters.orderBy.order`; string, optional) — Set the order of the results
        - one of `"asc"`, `"desc"`
  - `updated` (`queries.patch.response.200.result.updated`; string, required)
    - format: `date-time`
  - `updatedBy` (`queries.patch.response.200.result.updatedBy`; string, required)
- `success` (`queries.patch.response.200.success`; boolean, required)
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

- `errors` (`queries.patch.response.401.errors`; array of object, required)
  - `message` (`queries.patch.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`queries.patch.response.401.errors.detail`; string, optional)
- `messages` (`queries.patch.response.401.messages`; array of object, required)
  - `message` (`queries.patch.response.401.messages.message`; string, required)
- `success` (`queries.patch.response.401.success`; boolean, required)
  - one of `false`

### 404

Not found

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Not found"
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

- `errors` (`queries.patch.response.404.errors`; array of object, required)
  - `message` (`queries.patch.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`queries.patch.response.404.errors.detail`; string, optional)
- `messages` (`queries.patch.response.404.messages`; array of object, required)
  - `message` (`queries.patch.response.404.messages.message`; string, required)
- `success` (`queries.patch.response.404.success`; boolean, required)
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

- `errors` (`queries.patch.response.500.errors`; array of object, required)
  - `message` (`queries.patch.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`queries.patch.response.500.errors.detail`; string, optional)
- `messages` (`queries.patch.response.500.messages`; array of object, required)
  - `message` (`queries.patch.response.500.messages.message`; string, required)
- `success` (`queries.patch.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/queries/methods/edit/index.md
