---
title: "List Agent Traces"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Agent Traces

Path: API Reference › Observability › Agents › Traces

`GET /accounts/{account_id}/observability/agents/traces`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/agents/traces`

Lists Traces with Agent activity in the window, newest activity first, including work without a Conversation ID. Optionally filter by Conversation ID. The window defaults to the last 24 hours. Each summary covers all of the Trace's Agent spans (invoke_agent, chat, execute_tool): the Agents and Conversation IDs seen, duration, token usage, models, providers, and LLM call, tool call and error counts.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`agents.traces.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `service` (`agents.traces.list.query.service`; string, optional) — Only include work in which an Agent of this Worker service took part.
  - maxLength: `512` · minLength: `1`
- `agent` (`agents.traces.list.query.agent`; string, optional) — Only include work in which an Agent with this gen_ai.agent.name took part. With service, both must match the same Agent.
  - maxLength: `512` · minLength: `1`
- `conversation_id` (`agents.traces.list.query.conversation_id`; string, optional) — Only include Traces in which an authorized Agent invocation recorded this gen_ai.conversation.id. Independent of service and agent filters; each summary still covers the whole Trace.
  - maxLength: `512` · minLength: `1`
- `from` (`agents.traces.list.query.from`; integer, optional) — Start of the search window, as Unix epoch milliseconds. Defaults to 24 hours before to. Clamped to the 7-day retention boundary; the effective value is in result_info.from.
  - minimum: `0`
- `to` (`agents.traces.list.query.to`; integer, optional) — End of the search window, as Unix epoch milliseconds. Defaults to now.
  - minimum: `0`
- `per_page` (`agents.traces.list.query.per_page`; integer, optional) — Maximum items to return per page. Defaults to 20.
  - maximum: `100` · minimum: `1`
- `cursor` (`agents.traces.list.query.cursor`; string, optional) — Opaque cursor from result_info.cursors.after in the previous response. Send it with the same filters; its window replaces from and to.
  - maxLength: `4096` · minLength: `1`

## Code samples

### cf CLI

```cf
cf o11y agents traces list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/agents/traces \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const traceListResponse of client.workers.observability.agents.traces.list({
  account_id: 'account_id',
})) {
  console.log(traceListResponse.providers);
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
page = client.workers.observability.agents.traces.list(
    account_id="account_id",
)
page = page.result[0]
print(page.providers)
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
  page, err := client.Workers.Observability.Agents.Traces.List(context.TODO(), workers.ObservabilityAgentTraceListParams{
    AccountID: cloudflare.F("account_id"),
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
      "cachedInputTokens": 0,
      "errorCount": 0,
      "errors": [
        "string"
      ],
      "inputTokens": 0,
      "llmCallCount": 0,
      "llmErrorCount": 0,
      "models": [
        "string"
      ],
      "outputTokens": 0,
      "providers": [
        "string"
      ],
      "rootSpanName": "string",
      "rootTransactionName": "string",
      "services": [
        "string"
      ],
      "spans": 0,
      "toolCallCount": 0,
      "toolErrorCount": 0,
      "totalTokens": 0,
      "traceDurationMs": 0,
      "traceEndMs": 0,
      "traceId": "string",
      "traceStartMs": 0,
      "agents": [
        "string"
      ],
      "conversationIds": [
        "string"
      ],
      "lastActivityMs": 0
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

- `errors` (`agents.traces.list.response.200.errors`; array of object, required)
  - `message` (`agents.traces.list.response.200.errors.message`; string, required)
- `messages` (`agents.traces.list.response.200.messages`; array of object, required)
  - `message` (`agents.traces.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`agents.traces.list.response.200.result`; array of unknown, required)
  - `errorCount` (`agents.traces.list.response.200.result.errorCount`; integer, required) — Agent spans that recorded an error. An MCP request made by a tool is not counted.
    - minimum: `0`
  - `inputTokens` (`agents.traces.list.response.200.result.inputTokens`; number, required, nullable) — Input tokens reported by chat spans in the authorized Trace window; null when none report input usage. Informational, not billing data.
    - minimum: `0`
  - `llmCallCount` (`agents.traces.list.response.200.result.llmCallCount`; integer, required) — Recorded chat spans in the authorized Trace window.
    - minimum: `0`
  - `llmErrorCount` (`agents.traces.list.response.200.result.llmErrorCount`; integer, required) — Recorded chat spans with a nonempty error or ERROR status.
    - minimum: `0`
  - `models` (`agents.traces.list.response.200.result.models`; array of string, required) — Sorted distinct response models, falling back to request models, from chat spans in the authorized Trace window.
  - `outputTokens` (`agents.traces.list.response.200.result.outputTokens`; number, required, nullable) — Output tokens reported by chat spans in the authorized Trace window; null when none report output usage. Informational, not billing data.
    - minimum: `0`
  - `providers` (`agents.traces.list.response.200.result.providers`; array of string, required) — Sorted distinct GenAI providers from chat spans in the authorized Trace window.
  - `rootSpanName` (`agents.traces.list.response.200.result.rootSpanName`; string, required) — Name of the first Agent span in the Trace.
  - `rootTransactionName` (`agents.traces.list.response.200.result.rootTransactionName`; string, required) — Transaction name of the first Agent span in the Trace.
  - `services` (`agents.traces.list.response.200.result.services`; array of string, required) — Worker services with Agent activity in the Trace.
  - `spans` (`agents.traces.list.response.200.result.spans`; number, required) — Agent spans in the Trace.
  - `toolCallCount` (`agents.traces.list.response.200.result.toolCallCount`; integer, required) — Recorded execute_tool spans in the authorized Trace window, including tool approvals. An MCP request made by a tool is part of that tool's call, and is not counted.
    - minimum: `0`
  - `toolErrorCount` (`agents.traces.list.response.200.result.toolErrorCount`; integer, required) — Tool calls counted in toolCallCount with a nonempty error or ERROR status.
    - minimum: `0`
  - `totalTokens` (`agents.traces.list.response.200.result.totalTokens`; number, required, nullable) — Input plus output tokens; null if either direction is unreported. Does not add cache or reasoning breakdowns.
    - minimum: `0`
  - `traceDurationMs` (`agents.traces.list.response.200.result.traceDurationMs`; number, required) — Duration of the Trace's Agent activity, in milliseconds.
  - `traceEndMs` (`agents.traces.list.response.200.result.traceEndMs`; number, required) — End of the Trace's Agent activity, as Unix epoch milliseconds.
  - `traceId` (`agents.traces.list.response.200.result.traceId`; string, required) — Unique identifier for the distributed trace.
  - `traceStartMs` (`agents.traces.list.response.200.result.traceStartMs`; number, required) — Start of the Trace's Agent activity, as Unix epoch milliseconds.
  - `agents` (`agents.traces.list.response.200.result.agents`; array of string, required) — Sorted distinct gen_ai.agent.name values of authorized Agent invocations in the Trace within the effective window. Includes every Agent in the Trace, not only those matching the agent filter.
  - `conversationIds` (`agents.traces.list.response.200.result.conversationIds`; array of string, required) — Sorted distinct gen_ai.conversation.id values of authorized Agent invocations in the Trace within the effective window. Empty when none are recorded.
  - `lastActivityMs` (`agents.traces.list.response.200.result.lastActivityMs`; integer, required) — Latest start of an authorized Agent invocation in the Trace within the effective window, as Unix epoch milliseconds. The Trace list is ordered by this value, newest first.
    - minimum: `0`
  - `cachedInputTokens` (`agents.traces.list.response.200.result.cachedInputTokens`; number, optional, nullable) — Input tokens read from the provider's prompt cache, reported by chat spans in the authorized Trace window. Already included in inputTokens. A call's count is ignored when it exceeds that call's input tokens or the call reports none; null when no call has a usable count. Informational, not billing data.
    - minimum: `0`
  - `errors` (`agents.traces.list.response.200.result.errors`; array of string, optional) — Distinct error messages from the Trace's Agent spans. Errors from MCP requests made by a tool are left out. If one makes the tool fail, the tool's own span has the error.
- `result_info` (`agents.traces.list.response.200.result_info`; object, required)
  - `count` (`agents.traces.list.response.200.result_info.count`; integer, required) — Items returned on this page. Not a total: a page can be short or empty while more results remain.
    - minimum: `0`
  - `cursors` (`agents.traces.list.response.200.result_info.cursors`; object, required)
    - `after` (`agents.traces.list.response.200.result_info.cursors.after`; string, required, nullable) — Opaque cursor for the next page. Only null means there are no more results; earlier pages can be short or empty.
  - `from` (`agents.traces.list.response.200.result_info.from`; integer, required) — Effective start of the time window, after defaults and retention clamping.
    - minimum: `0`
  - `per_page` (`agents.traces.list.response.200.result_info.per_page`; integer, required) — Maximum items requested for this page.
    - minimum: `1`
  - `to` (`agents.traces.list.response.200.result_info.to`; integer, required) — Effective end of the time window.
    - minimum: `0`
- `success` (`agents.traces.list.response.200.success`; boolean, required)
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

- `errors` (`agents.traces.list.response.400.errors`; array of object, required)
  - `message` (`agents.traces.list.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`agents.traces.list.response.400.errors.detail`; string, optional)
- `messages` (`agents.traces.list.response.400.messages`; array of object, required)
  - `message` (`agents.traces.list.response.400.messages.message`; string, required)
- `success` (`agents.traces.list.response.400.success`; boolean, required)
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

- `errors` (`agents.traces.list.response.401.errors`; array of object, required)
  - `message` (`agents.traces.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`agents.traces.list.response.401.errors.detail`; string, optional)
- `messages` (`agents.traces.list.response.401.messages`; array of object, required)
  - `message` (`agents.traces.list.response.401.messages.message`; string, required)
- `success` (`agents.traces.list.response.401.success`; boolean, required)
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

- `errors` (`agents.traces.list.response.403.errors`; array of object, required)
  - `message` (`agents.traces.list.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`agents.traces.list.response.403.errors.detail`; string, optional)
- `messages` (`agents.traces.list.response.403.messages`; array of object, required)
  - `message` (`agents.traces.list.response.403.messages.message`; string, required)
- `success` (`agents.traces.list.response.403.success`; boolean, required)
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

- `errors` (`agents.traces.list.response.404.errors`; array of object, required)
  - `message` (`agents.traces.list.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`agents.traces.list.response.404.errors.detail`; string, optional)
- `messages` (`agents.traces.list.response.404.messages`; array of object, required)
  - `message` (`agents.traces.list.response.404.messages.message`; string, required)
- `success` (`agents.traces.list.response.404.success`; boolean, required)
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

- `errors` (`agents.traces.list.response.429.errors`; array of object, required)
  - `message` (`agents.traces.list.response.429.errors.message`; string, required)
    - one of `"Too many requests"`
  - `detail` (`agents.traces.list.response.429.errors.detail`; string, optional)
- `messages` (`agents.traces.list.response.429.messages`; array of object, required)
  - `message` (`agents.traces.list.response.429.messages.message`; string, required)
- `success` (`agents.traces.list.response.429.success`; boolean, required)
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

- `errors` (`agents.traces.list.response.500.errors`; array of object, required)
  - `message` (`agents.traces.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`agents.traces.list.response.500.errors.detail`; string, optional)
- `messages` (`agents.traces.list.response.500.messages`; array of object, required)
  - `message` (`agents.traces.list.response.500.messages.message`; string, required)
- `success` (`agents.traces.list.response.500.success`; boolean, required)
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

- `errors` (`agents.traces.list.response.504.errors`; array of object, required)
  - `message` (`agents.traces.list.response.504.errors.message`; string, required)
    - one of `"Gateway timeout"`
  - `detail` (`agents.traces.list.response.504.errors.detail`; string, optional)
- `messages` (`agents.traces.list.response.504.messages`; array of object, required)
  - `message` (`agents.traces.list.response.504.messages.message`; string, required)
- `success` (`agents.traces.list.response.504.success`; boolean, required)
  - one of `false`


Source: https://developers.cloudflare.com/api/observability/agents/traces/methods/list/index.md
