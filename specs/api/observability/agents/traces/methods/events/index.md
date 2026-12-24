---
title: "List Agent Trace events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Agent Trace events

Path: API Reference › Observability › Agents › Traces

`GET /accounts/{account_id}/observability/agents/traces/{traceId}/events`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/agents/traces/{traceId}/events`

Returns a page of a Trace's Agent spans (invoke_agent, chat, execute_tool), its MCP client spans and their events, newest first. The Trace's summary doesn't count MCP client spans that aren't Agent spans, such as initialize. Trace and span IDs are the same as in the Worker's trace, and a span's parentSpanId links it into the Agent tree when its parent is among these spans. A span whose parent is elsewhere is a root, such as an Agent run started inside an MCP server's tool. Searches the full 7-day retention unless from or to narrow it. Continue with result_info.cursors.after; one page may not hold the whole tree.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`agents.traces.events.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `traceId` (`agents.traces.events.path.traceId`; string, required) — Trace ID: 32 hexadecimal characters, matched case-insensitively.
  - pattern: `^[0-9a-f]{32}$`

## Query parameters

- `from` (`agents.traces.events.query.from`; integer, optional) — Optional. Narrows the search, which by default covers the full 7-day retention, so any retained Trace ID can be fetched without a window. Start as Unix epoch milliseconds; the effective value is in result_info.from.
  - minimum: `0`
- `to` (`agents.traces.events.query.to`; integer, optional) — Optional. Narrows the search; end as Unix epoch milliseconds. Defaults to now.
  - minimum: `0`
- `per_page` (`agents.traces.events.query.per_page`; integer, optional) — Maximum items to return per page. Defaults to 100.
  - maximum: `500` · minimum: `1`
- `cursor` (`agents.traces.events.query.cursor`; string, optional) — Opaque cursor from result_info.cursors.after in the previous response. Send it with the same filters; its window replaces from and to.
  - maxLength: `4096` · minLength: `1`

## Code samples

### cf CLI

```cf
cf o11y agents traces events <traceId>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/agents/traces/$TRACEID/events \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const response = await client.workers.observability.agents.traces.events('traceId', {
  account_id: 'account_id',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
response = client.workers.observability.agents.traces.events(
    trace_id="traceId",
    account_id="account_id",
)
print(response)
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
  response, err := client.Workers.Observability.Agents.Traces.Events(
    context.TODO(),
    "traceId",
    workers.ObservabilityAgentTraceEventsParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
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
  "result_info": {
    "count": 0,
    "cursors": {
      "after": "string"
    },
    "from": 0,
    "per_page": 1,
    "to": 0
  },
  "success": true
}
```

- `errors` (`agents.traces.events.response.200.errors`; array of object, required)
  - `message` (`agents.traces.events.response.200.errors.message`; string, required)
- `messages` (`agents.traces.events.response.200.messages`; array of object, required)
  - `message` (`agents.traces.events.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`agents.traces.events.response.200.result`; array of object, required)
  - `$metadata` (`agents.traces.events.response.200.result.$metadata`; object, required) — Structured metadata extracted from the event. These fields are indexed and available for filtering and aggregation.
    - `id` (`agents.traces.events.response.200.result.$metadata.id`; string, required) — Unique event ID. Use as the cursor value for offset-based pagination.
    - `account` (`agents.traces.events.response.200.result.$metadata.account`; string, optional) — Cloudflare account identifier.
    - `cloudService` (`agents.traces.events.response.200.result.$metadata.cloudService`; string, optional) — Cloudflare product that generated this event (e.g. workers, pages).
    - `coldStart` (`agents.traces.events.response.200.result.$metadata.coldStart`; integer, optional)
      - minimum: `0`
    - `cost` (`agents.traces.events.response.200.result.$metadata.cost`; integer, optional) — Estimated cost units for this invocation.
      - minimum: `0`
    - `duration` (`agents.traces.events.response.200.result.$metadata.duration`; integer, optional) — Span duration in milliseconds.
      - minimum: `0`
    - `endTime` (`agents.traces.events.response.200.result.$metadata.endTime`; integer, optional) — Span end time as a Unix epoch in milliseconds.
      - minimum: `0`
    - `endTimeNs` (`agents.traces.events.response.200.result.$metadata.endTimeNs`; string, optional) — Span end time as a Unix epoch in nanoseconds.
    - `error` (`agents.traces.events.response.200.result.$metadata.error`; string, optional) — Error message, present when the log represents an error.
    - `errorTemplate` (`agents.traces.events.response.200.result.$metadata.errorTemplate`; string, optional) — Templatized version of the error message used for grouping similar errors.
    - `eventSize` (`agents.traces.events.response.200.result.$metadata.eventSize`; integer, optional) — Size of the stored telemetry event in bytes.
      - minimum: `0`
    - `fingerprint` (`agents.traces.events.response.200.result.$metadata.fingerprint`; string, optional) — Content-based fingerprint used to group similar events.
    - `level` (`agents.traces.events.response.200.result.$metadata.level`; string, optional) — Log level (e.g. log, debug, info, warn, error).
    - `message` (`agents.traces.events.response.200.result.$metadata.message`; string, optional) — Log message text.
    - `messageTemplate` (`agents.traces.events.response.200.result.$metadata.messageTemplate`; string, optional) — Templatized version of the log message used for grouping similar messages.
    - `metricName` (`agents.traces.events.response.200.result.$metadata.metricName`; string, optional) — Metric name when the event represents a metric data point.
    - `origin` (`agents.traces.events.response.200.result.$metadata.origin`; string, optional) — Origin of the event (e.g. fetch, scheduled, queue).
    - `parentSpanId` (`agents.traces.events.response.200.result.$metadata.parentSpanId`; string, optional) — Span ID of the parent span in the trace hierarchy.
    - `provider` (`agents.traces.events.response.200.result.$metadata.provider`; string, optional) — Infrastructure provider identifier.
    - `rayId` (`agents.traces.events.response.200.result.$metadata.rayId`; string, optional) — Cloudflare Ray ID from the `cf-ray` header of the request that triggered the invocation.
    - `region` (`agents.traces.events.response.200.result.$metadata.region`; string, optional) — Cloudflare data center / region that handled the request.
    - `requestId` (`agents.traces.events.response.200.result.$metadata.requestId`; string, optional) — Cloudflare request ID that ties all logs from a single invocation together.
    - `service` (`agents.traces.events.response.200.result.$metadata.service`; string, optional) — Worker script name that produced this event.
    - `spanId` (`agents.traces.events.response.200.result.$metadata.spanId`; string, optional) — Span ID for this individual unit of work within a trace.
    - `spanName` (`agents.traces.events.response.200.result.$metadata.spanName`; string, optional) — Human-readable name for this span.
    - `spanStatus` (`agents.traces.events.response.200.result.$metadata.spanStatus`; string, optional) — OpenTelemetry span status. Present only on spans. `unset` when the span did not set a status, including spans recorded before status was captured.
      - one of `"unset"`, `"ok"`, `"error"`
    - `spanStatusMessage` (`agents.traces.events.response.200.result.$metadata.spanStatusMessage`; string, optional) — OpenTelemetry span status message. Present only on spans when the status is `error` and a message was set.
    - `stackId` (`agents.traces.events.response.200.result.$metadata.stackId`; string, optional) — Stack / deployment identifier.
    - `startTime` (`agents.traces.events.response.200.result.$metadata.startTime`; integer, optional) — Span start time as a Unix epoch in milliseconds.
      - minimum: `0`
    - `startTimeNs` (`agents.traces.events.response.200.result.$metadata.startTimeNs`; string, optional) — Span start time as a Unix epoch in nanoseconds.
    - `statusCode` (`agents.traces.events.response.200.result.$metadata.statusCode`; integer, optional) — HTTP response status code returned by the Worker.
      - minimum: `0`
    - `timestampNs` (`agents.traces.events.response.200.result.$metadata.timestampNs`; string, optional) — Event time as a Unix epoch in nanoseconds.
    - `traceDuration` (`agents.traces.events.response.200.result.$metadata.traceDuration`; integer, optional) — Total duration of the entire trace in milliseconds.
      - minimum: `0`
    - `traceId` (`agents.traces.events.response.200.result.$metadata.traceId`; string, optional) — Distributed trace ID linking spans across services.
    - `transactionName` (`agents.traces.events.response.200.result.$metadata.transactionName`; string, optional) — Logical transaction name for this request.
    - `trigger` (`agents.traces.events.response.200.result.$metadata.trigger`; string, optional) — What triggered the invocation (e.g. GET /users, POST /orders, queue message).
    - `type` (`agents.traces.events.response.200.result.$metadata.type`; string, optional) — Event type classifier (e.g. cf-worker-event, cf-worker-log).
    - `url` (`agents.traces.events.response.200.result.$metadata.url`; string, optional) — Request URL that triggered the Worker invocation.
  - `dataset` (`agents.traces.events.response.200.result.dataset`; string, required) — The dataset this event belongs to (e.g. cloudflare-workers).
  - `source` (`agents.traces.events.response.200.result.source`; any of, required) — Raw log payload. May be a string or a structured object depending on how the log was emitted.
    - any of the following: `string`, `object`
  - `timestamp` (`agents.traces.events.response.200.result.timestamp`; integer, required) — Event timestamp as a Unix epoch in milliseconds.
    - minimum: `0`
  - `$containers` (`agents.traces.events.response.200.result.$containers`; object, optional) — Cloudflare Containers event information that enriches your logs for identifying and debugging issues.
  - `$workers` (`agents.traces.events.response.200.result.$workers`; any of, optional) — Cloudflare Workers event information that enriches your logs for identifying and debugging issues.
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
      - `object` (`agents.traces.events.response.200.result.$workers.1`)
        - `outcome` (`agents.traces.events.response.200.result.$workers.1.outcome`; string, optional)
      - `object` (`agents.traces.events.response.200.result.$workers.2`)
        - `cpuTimeMs` (`agents.traces.events.response.200.result.$workers.2.cpuTimeMs`; number, required)
        - `outcome` (`agents.traces.events.response.200.result.$workers.2.outcome`; string, required)
        - `wallTimeMs` (`agents.traces.events.response.200.result.$workers.2.wallTimeMs`; number, required)
        - `diagnosticsChannelEvents` (`agents.traces.events.response.200.result.$workers.2.diagnosticsChannelEvents`; array of object, optional)
          - `channel` (`agents.traces.events.response.200.result.$workers.2.diagnosticsChannelEvents.channel`; string, required)
          - `message` (`agents.traces.events.response.200.result.$workers.2.diagnosticsChannelEvents.message`; string, required)
          - `timestamp` (`agents.traces.events.response.200.result.$workers.2.diagnosticsChannelEvents.timestamp`; number, required)
        - `dispatchNamespace` (`agents.traces.events.response.200.result.$workers.2.dispatchNamespace`; string, optional)
  - `links` (`agents.traces.events.response.200.result.links`; array of object, optional) — Span links recorded on this span: the spans it points at, usually in another trace. Empty when it has none; absent where links aren't read, such as live tail.
    - `spanId` (`agents.traces.events.response.200.result.links.spanId`; string, required) — Span ID of the linked span.
    - `traceId` (`agents.traces.events.response.200.result.links.traceId`; string, required) — Trace ID of the linked span.
- `result_info` (`agents.traces.events.response.200.result_info`; object, required)
  - `count` (`agents.traces.events.response.200.result_info.count`; integer, required) — Items returned on this page. Not a total: a page can be short or empty while more results remain.
    - minimum: `0`
  - `cursors` (`agents.traces.events.response.200.result_info.cursors`; object, required)
    - `after` (`agents.traces.events.response.200.result_info.cursors.after`; string, required, nullable) — Opaque cursor for the next page. Only null means there are no more results; earlier pages can be short or empty.
  - `from` (`agents.traces.events.response.200.result_info.from`; integer, required) — Effective start of the time window, after defaults and retention clamping.
    - minimum: `0`
  - `per_page` (`agents.traces.events.response.200.result_info.per_page`; integer, required) — Maximum items requested for this page.
    - minimum: `1`
  - `to` (`agents.traces.events.response.200.result_info.to`; integer, required) — Effective end of the time window.
    - minimum: `0`
- `success` (`agents.traces.events.response.200.success`; boolean, required)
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

- `errors` (`agents.traces.events.response.400.errors`; array of object, required)
  - `message` (`agents.traces.events.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`agents.traces.events.response.400.errors.detail`; string, optional)
- `messages` (`agents.traces.events.response.400.messages`; array of object, required)
  - `message` (`agents.traces.events.response.400.messages.message`; string, required)
- `success` (`agents.traces.events.response.400.success`; boolean, required)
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

- `errors` (`agents.traces.events.response.401.errors`; array of object, required)
  - `message` (`agents.traces.events.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`agents.traces.events.response.401.errors.detail`; string, optional)
- `messages` (`agents.traces.events.response.401.messages`; array of object, required)
  - `message` (`agents.traces.events.response.401.messages.message`; string, required)
- `success` (`agents.traces.events.response.401.success`; boolean, required)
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

- `errors` (`agents.traces.events.response.403.errors`; array of object, required)
  - `message` (`agents.traces.events.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`agents.traces.events.response.403.errors.detail`; string, optional)
- `messages` (`agents.traces.events.response.403.messages`; array of object, required)
  - `message` (`agents.traces.events.response.403.messages.message`; string, required)
- `success` (`agents.traces.events.response.403.success`; boolean, required)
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

- `errors` (`agents.traces.events.response.404.errors`; array of object, required)
  - `message` (`agents.traces.events.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`agents.traces.events.response.404.errors.detail`; string, optional)
- `messages` (`agents.traces.events.response.404.messages`; array of object, required)
  - `message` (`agents.traces.events.response.404.messages.message`; string, required)
- `success` (`agents.traces.events.response.404.success`; boolean, required)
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

- `errors` (`agents.traces.events.response.429.errors`; array of object, required)
  - `message` (`agents.traces.events.response.429.errors.message`; string, required)
    - one of `"Too many requests"`
  - `detail` (`agents.traces.events.response.429.errors.detail`; string, optional)
- `messages` (`agents.traces.events.response.429.messages`; array of object, required)
  - `message` (`agents.traces.events.response.429.messages.message`; string, required)
- `success` (`agents.traces.events.response.429.success`; boolean, required)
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

- `errors` (`agents.traces.events.response.500.errors`; array of object, required)
  - `message` (`agents.traces.events.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`agents.traces.events.response.500.errors.detail`; string, optional)
- `messages` (`agents.traces.events.response.500.messages`; array of object, required)
  - `message` (`agents.traces.events.response.500.messages.message`; string, required)
- `success` (`agents.traces.events.response.500.success`; boolean, required)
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

- `errors` (`agents.traces.events.response.504.errors`; array of object, required)
  - `message` (`agents.traces.events.response.504.errors.message`; string, required)
    - one of `"Gateway timeout"`
  - `detail` (`agents.traces.events.response.504.errors.detail`; string, optional)
- `messages` (`agents.traces.events.response.504.messages`; array of object, required)
  - `message` (`agents.traces.events.response.504.messages.message`; string, required)
- `success` (`agents.traces.events.response.504.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/agents/traces/methods/events/index.md
