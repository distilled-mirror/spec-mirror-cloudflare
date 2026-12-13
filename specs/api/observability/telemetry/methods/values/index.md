---
title: "List values"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List values

Path: API Reference › Observability › Telemetry

`POST /accounts/{account_id}/workers/observability/telemetry/values`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/telemetry/values`

List unique values found in your events.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`telemetry.values.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Retrieve values from your telemetry events.

- `datasets` (`telemetry.values.list.datasets`; array of string, required) — Leave this empty to use the default datasets
- `key` (`telemetry.values.list.key`; string, required)
- `timeframe` (`telemetry.values.list.timeframe`; object, required)
  - `from` (`telemetry.values.list.timeframe.from`; number, required)
  - `to` (`telemetry.values.list.timeframe.to`; number, required)
- `type` (`telemetry.values.list.type`; string, required)
  - one of `"string"`, `"boolean"`, `"number"`
- `filters` (`telemetry.values.list.filters`; array\<unknown\>, optional) — Apply filters before listing values. Supports nested groups via kind: 'group'. Maximum nesting depth is 4.
  - default: `[]`
  - any of the following:
    - `object`
      - `filterCombination` (`telemetry.values.list.filters.1.filterCombination`; string, required) — Logical operator for combining child filters: 'and' (all must match) or 'or' (any must match).
        - one of `"and"`, `"or"`, `"AND"`, `"OR"`
      - `filters` (`telemetry.values.list.filters.1.filters`; array of workers-observability\_filter\_node, required) — Child filter nodes. Each can be a leaf filter or another nested group.
        - any of the following:
          - `object`
            - `filterCombination` (`telemetry.values.list.filters.1.filters.1.filterCombination`; string, required)
              - one of `"and"`, `"or"`, `"AND"`, `"OR"`
            - `filters` (`telemetry.values.list.filters.1.filters.1.filters`; array of workers-observability\_filter\_node, required)
              - any of the following: `object`, `workers-observability_filter_leaf`
            - `kind` (`telemetry.values.list.filters.1.filters.1.kind`; string, required)
              - one of `"group"`
          - `workers-observability_filter_leaf`
      - `kind` (`telemetry.values.list.filters.1.kind`; string, required) — Discriminator indicating this is a nested filter group.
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
- `limit` (`telemetry.values.list.limit`; number, optional)
  - default: `50`
- `needle` (`telemetry.values.list.needle`; object, optional) — Full-text search expression to match events containing the specified text or pattern.
  - `value` (`telemetry.values.list.needle.value`; any of, required) — The text or pattern to search for.
    - maxLength: `1000`
    - any of the following: `string`, `number`, `boolean`
  - `isRegex` (`telemetry.values.list.needle.isRegex`; boolean, optional) — When true, treats the value as a regular expression (RE2 syntax).
  - `matchCase` (`telemetry.values.list.needle.matchCase`; boolean, optional) — When true, performs a case-sensitive search. Defaults to case-insensitive.

## Example request

```json
{
  "datasets": [
    "string"
  ],
  "filters": [],
  "key": "string",
  "limit": 50,
  "needle": {
    "isRegex": true,
    "matchCase": true,
    "value": "string"
  },
  "timeframe": {
    "from": 0,
    "to": 0
  },
  "type": "string"
}
```

## Code samples

### cf CLI

```cf
cf o11y telemetry values \
    --datasets <datasets> \
    --key <key> \
    --timeframe-from <timeframe-from> \
    --timeframe-to <timeframe-to> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/telemetry/values \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"datasets":["<value>"],"key":"<key>","timeframe":{"from":0,"to":0},"type":"string"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const telemetryValuesResponse of client.workers.observability.telemetry.values({
  account_id: 'account_id',
  datasets: ['string'],
  key: 'key',
  timeframe: { from: 0, to: 0 },
  type: 'string',
})) {
  console.log(telemetryValuesResponse.dataset);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.workers.observability.telemetry.values(
    account_id="account_id",
    datasets=["string"],
    key="key",
    timeframe={
        "from": 0,
        "to": 0,
    },
    type="string",
)
page = page.result[0]
print(page.dataset)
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
  page, err := client.Workers.Observability.Telemetry.Values(context.TODO(), workers.ObservabilityTelemetryValuesParams{
    AccountID: cloudflare.F("account_id"),
    Datasets: cloudflare.F([]string{"string"}),
    Key: cloudflare.F("key"),
    Timeframe: cloudflare.F(workers.ObservabilityTelemetryValuesParamsTimeframe{
      From: cloudflare.F(0.000000),
      To: cloudflare.F(0.000000),
    }),
    Type: cloudflare.F(workers.ObservabilityTelemetryValuesParamsTypeString),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
  "result": [
    {
      "dataset": "string",
      "key": "string",
      "type": "string",
      "value": "string"
    }
  ],
  "success": true
}
```

- `errors` (`telemetry.values.list.response.200.errors`; array of object, required)
  - `message` (`telemetry.values.list.response.200.errors.message`; string, required)
- `messages` (`telemetry.values.list.response.200.messages`; array of object, required)
  - `message` (`telemetry.values.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`telemetry.values.list.response.200.result`; array of object, required)
  - `dataset` (`telemetry.values.list.response.200.result.dataset`; string, required)
  - `key` (`telemetry.values.list.response.200.result.key`; string, required)
  - `type` (`telemetry.values.list.response.200.result.type`; string, required)
    - one of `"string"`, `"boolean"`, `"number"`
  - `value` (`telemetry.values.list.response.200.result.value`; any of, required)
    - any of the following: `string`, `number`, `boolean`
- `success` (`telemetry.values.list.response.200.success`; boolean, required)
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

- `errors` (`telemetry.values.list.response.400.errors`; array of object, required)
  - `message` (`telemetry.values.list.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`telemetry.values.list.response.400.errors.detail`; string, optional)
- `messages` (`telemetry.values.list.response.400.messages`; array of object, required)
  - `message` (`telemetry.values.list.response.400.messages.message`; string, required)
- `success` (`telemetry.values.list.response.400.success`; boolean, required)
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

- `errors` (`telemetry.values.list.response.401.errors`; array of object, required)
  - `message` (`telemetry.values.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`telemetry.values.list.response.401.errors.detail`; string, optional)
- `messages` (`telemetry.values.list.response.401.messages`; array of object, required)
  - `message` (`telemetry.values.list.response.401.messages.message`; string, required)
- `success` (`telemetry.values.list.response.401.success`; boolean, required)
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

- `errors` (`telemetry.values.list.response.403.errors`; array of object, required)
  - `message` (`telemetry.values.list.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`telemetry.values.list.response.403.errors.detail`; string, optional)
- `messages` (`telemetry.values.list.response.403.messages`; array of object, required)
  - `message` (`telemetry.values.list.response.403.messages.message`; string, required)
- `success` (`telemetry.values.list.response.403.success`; boolean, required)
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

- `errors` (`telemetry.values.list.response.429.errors`; array of object, required)
  - `message` (`telemetry.values.list.response.429.errors.message`; string, required)
    - one of `"Too many requests"`
  - `detail` (`telemetry.values.list.response.429.errors.detail`; string, optional)
- `messages` (`telemetry.values.list.response.429.messages`; array of object, required)
  - `message` (`telemetry.values.list.response.429.messages.message`; string, required)
- `success` (`telemetry.values.list.response.429.success`; boolean, required)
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

- `errors` (`telemetry.values.list.response.500.errors`; array of object, required)
  - `message` (`telemetry.values.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`telemetry.values.list.response.500.errors.detail`; string, optional)
- `messages` (`telemetry.values.list.response.500.messages`; array of object, required)
  - `message` (`telemetry.values.list.response.500.messages.message`; string, required)
- `success` (`telemetry.values.list.response.500.success`; boolean, required)
  - one of `false`

### 504

Gateway timeout

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Gateway timeout"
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

- `errors` (`telemetry.values.list.response.504.errors`; array of object, required)
  - `message` (`telemetry.values.list.response.504.errors.message`; string, required)
    - one of `"Gateway timeout"`
  - `detail` (`telemetry.values.list.response.504.errors.detail`; string, optional)
- `messages` (`telemetry.values.list.response.504.messages`; array of object, required)
  - `message` (`telemetry.values.list.response.504.messages.message`; string, required)
- `success` (`telemetry.values.list.response.504.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/telemetry/methods/values/index.md
