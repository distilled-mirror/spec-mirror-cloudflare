---
title: "Prepare live tail"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Prepare live tail

Path: API Reference › Observability › Telemetry

`POST /accounts/{account_id}/workers/observability/telemetry/live-tail`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/telemetry/live-tail`

Prepare websocket server for live tail.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`telemetry.live-tail.post.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Create websocket server for live tail.

- `filterCombination` (`telemetry.live-tail.post.filterCombination`; string, optional) — Set a flag to describe how to combine the filters on the query.
  - one of `"and"`, `"or"`, `"AND"`, `"OR"` · default: `"and"`
- `filters` (`telemetry.live-tail.post.filters`; array\<unknown\>, optional) — Apply filters to the query. Supports nested groups via kind: 'group'.
  - default: `[]`
  - any of the following:
    - `object`
      - `filterCombination` (`telemetry.live-tail.post.filters.1.filterCombination`; string, required) — Logical operator for combining child filters: 'and' (all must match) or 'or' (any must match).
        - one of `"and"`, `"or"`, `"AND"`, `"OR"`
      - `filters` (`telemetry.live-tail.post.filters.1.filters`; array of workers-observability\_filter\_node, required) — Child filter nodes. Each can be a leaf filter or another nested group.
        - any of the following:
          - `object`
            - `filterCombination` (`telemetry.live-tail.post.filters.1.filters.1.filterCombination`; string, required)
              - one of `"and"`, `"or"`, `"AND"`, `"OR"`
            - `filters` (`telemetry.live-tail.post.filters.1.filters.1.filters`; array of workers-observability\_filter\_node, required)
              - any of the following: `object`, `workers-observability_filter_leaf`
            - `kind` (`telemetry.live-tail.post.filters.1.filters.1.kind`; string, required)
              - one of `"group"`
          - `workers-observability_filter_leaf`
      - `kind` (`telemetry.live-tail.post.filters.1.kind`; string, required) — Discriminator indicating this is a nested filter group.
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
- `scriptId` (`telemetry.live-tail.post.scriptId`; string, optional)

## Example request

```json
{
  "filterCombination": "and",
  "filters": [],
  "scriptId": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/telemetry/live-tail \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const response = await client.workers.observability.telemetry.liveTail({
  account_id: 'account_id',
});

console.log(response.wsUrl);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
response = client.workers.observability.telemetry.live_tail(
    account_id="account_id",
)
print(response.ws_url)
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
  response, err := client.Workers.Observability.Telemetry.LiveTail(context.TODO(), workers.ObservabilityTelemetryLiveTailParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.WsURL)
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
    "wsUrl": "http://example.com"
  },
  "success": true
}
```

- `errors` (`telemetry.live-tail.post.response.200.errors`; array of object, required)
  - `message` (`telemetry.live-tail.post.response.200.errors.message`; string, required)
- `messages` (`telemetry.live-tail.post.response.200.messages`; array of object, required)
  - `message` (`telemetry.live-tail.post.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`telemetry.live-tail.post.response.200.result`; object, required)
  - `wsUrl` (`telemetry.live-tail.post.response.200.result.wsUrl`; string, required) — WebSocket URL clients connect to in order to stream live tail events.
    - format: `uri`
- `success` (`telemetry.live-tail.post.response.200.success`; boolean, required)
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

- `errors` (`telemetry.live-tail.post.response.401.errors`; array of object, required)
  - `message` (`telemetry.live-tail.post.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`telemetry.live-tail.post.response.401.errors.detail`; string, optional)
- `messages` (`telemetry.live-tail.post.response.401.messages`; array of object, required)
  - `message` (`telemetry.live-tail.post.response.401.messages.message`; string, required)
- `success` (`telemetry.live-tail.post.response.401.success`; boolean, required)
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

- `errors` (`telemetry.live-tail.post.response.403.errors`; array of object, required)
  - `message` (`telemetry.live-tail.post.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`telemetry.live-tail.post.response.403.errors.detail`; string, optional)
- `messages` (`telemetry.live-tail.post.response.403.messages`; array of object, required)
  - `message` (`telemetry.live-tail.post.response.403.messages.message`; string, required)
- `success` (`telemetry.live-tail.post.response.403.success`; boolean, required)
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

- `errors` (`telemetry.live-tail.post.response.500.errors`; array of object, required)
  - `message` (`telemetry.live-tail.post.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`telemetry.live-tail.post.response.500.errors.detail`; string, optional)
- `messages` (`telemetry.live-tail.post.response.500.messages`; array of object, required)
  - `message` (`telemetry.live-tail.post.response.500.messages.message`; string, required)
- `success` (`telemetry.live-tail.post.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/telemetry/methods/live-tail/index.md
