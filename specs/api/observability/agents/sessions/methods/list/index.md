---
title: "List Agent sessions (beta)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Agent sessions (beta)

Path: API Reference › Observability › Agents › Sessions

`GET /accounts/{account_id}/observability/agents/sessions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/agents/sessions`

Lists Conversations (gen_ai.conversation.id) with named Agent invocations in the window, newest activity first. Read from the invocation lookup only: no status, model or token usage.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`agents.sessions.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `service` (`agents.sessions.list.query.service`; string, optional) — Only include work in which an Agent of this Worker service took part.
  - maxLength: `512` · minLength: `1`
- `agent` (`agents.sessions.list.query.agent`; string, optional) — Only include work in which an Agent with this gen_ai.agent.name took part. With service, both must match the same Agent.
  - maxLength: `512` · minLength: `1`
- `from` (`agents.sessions.list.query.from`; integer, optional) — Start of the search window, as Unix epoch milliseconds. Defaults to 24 hours before to. Clamped to the 7-day retention boundary; the effective value is in result_info.from.
  - minimum: `0`
- `to` (`agents.sessions.list.query.to`; integer, optional) — End of the search window, as Unix epoch milliseconds. Defaults to now.
  - minimum: `0`
- `per_page` (`agents.sessions.list.query.per_page`; integer, optional) — Maximum items to return per page. Defaults to 20.
  - maximum: `100` · minimum: `1`
- `cursor` (`agents.sessions.list.query.cursor`; string, optional) — Opaque cursor from result_info.cursors.after in the previous response. Send it with the same filters; its window replaces from and to.
  - maxLength: `4096` · minLength: `1`

## Code samples

### cf CLI

```cf
cf o11y agents sessions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/agents/sessions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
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
      "conversationId": "string",
      "lastActiveMs": 0,
      "sessionDurationMs": 0,
      "sessionStartMs": 0,
      "traceCount": 0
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

- `errors` (`agents.sessions.list.response.200.errors`; array of object, required)
  - `message` (`agents.sessions.list.response.200.errors.message`; string, required)
- `messages` (`agents.sessions.list.response.200.messages`; array of object, required)
  - `message` (`agents.sessions.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`agents.sessions.list.response.200.result`; array of object, required)
  - `conversationId` (`agents.sessions.list.response.200.result.conversationId`; string, required) — OpenTelemetry gen_ai.conversation.id value that identifies the session within the account.
  - `lastActiveMs` (`agents.sessions.list.response.200.result.lastActiveMs`; integer, required) — End of the latest observed agent invocation in the session, as Unix epoch milliseconds. Sessions are ordered by this value.
    - minimum: `0`
  - `sessionDurationMs` (`agents.sessions.list.response.200.result.sessionDurationMs`; integer, required) — Elapsed time from sessionStartMs to lastActiveMs, in milliseconds.
    - minimum: `0`
  - `sessionStartMs` (`agents.sessions.list.response.200.result.sessionStartMs`; integer, required) — Start of the earliest observed agent invocation in the session, as Unix epoch milliseconds.
    - minimum: `0`
  - `traceCount` (`agents.sessions.list.response.200.result.traceCount`; integer, required) — Distinct traces with an agent invocation in the session during the requested window.
    - minimum: `0`
- `result_info` (`agents.sessions.list.response.200.result_info`; object, required)
  - `count` (`agents.sessions.list.response.200.result_info.count`; integer, required) — Items returned on this page. Not a total: a page can be short or empty while more results remain.
    - minimum: `0`
  - `cursors` (`agents.sessions.list.response.200.result_info.cursors`; object, required)
    - `after` (`agents.sessions.list.response.200.result_info.cursors.after`; string, required, nullable) — Opaque cursor for the next page. Only null means there are no more results; earlier pages can be short or empty.
  - `from` (`agents.sessions.list.response.200.result_info.from`; integer, required) — Effective start of the time window, after defaults and retention clamping.
    - minimum: `0`
  - `per_page` (`agents.sessions.list.response.200.result_info.per_page`; integer, required) — Maximum items requested for this page.
    - minimum: `1`
  - `to` (`agents.sessions.list.response.200.result_info.to`; integer, required) — Effective end of the time window.
    - minimum: `0`
- `success` (`agents.sessions.list.response.200.success`; boolean, required)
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

- `errors` (`agents.sessions.list.response.400.errors`; array of object, required)
  - `message` (`agents.sessions.list.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`agents.sessions.list.response.400.errors.detail`; string, optional)
- `messages` (`agents.sessions.list.response.400.messages`; array of object, required)
  - `message` (`agents.sessions.list.response.400.messages.message`; string, required)
- `success` (`agents.sessions.list.response.400.success`; boolean, required)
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

- `errors` (`agents.sessions.list.response.401.errors`; array of object, required)
  - `message` (`agents.sessions.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`agents.sessions.list.response.401.errors.detail`; string, optional)
- `messages` (`agents.sessions.list.response.401.messages`; array of object, required)
  - `message` (`agents.sessions.list.response.401.messages.message`; string, required)
- `success` (`agents.sessions.list.response.401.success`; boolean, required)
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

- `errors` (`agents.sessions.list.response.403.errors`; array of object, required)
  - `message` (`agents.sessions.list.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`agents.sessions.list.response.403.errors.detail`; string, optional)
- `messages` (`agents.sessions.list.response.403.messages`; array of object, required)
  - `message` (`agents.sessions.list.response.403.messages.message`; string, required)
- `success` (`agents.sessions.list.response.403.success`; boolean, required)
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

- `errors` (`agents.sessions.list.response.429.errors`; array of object, required)
  - `message` (`agents.sessions.list.response.429.errors.message`; string, required)
    - one of `"Too many requests"`
  - `detail` (`agents.sessions.list.response.429.errors.detail`; string, optional)
- `messages` (`agents.sessions.list.response.429.messages`; array of object, required)
  - `message` (`agents.sessions.list.response.429.messages.message`; string, required)
- `success` (`agents.sessions.list.response.429.success`; boolean, required)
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

- `errors` (`agents.sessions.list.response.500.errors`; array of object, required)
  - `message` (`agents.sessions.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`agents.sessions.list.response.500.errors.detail`; string, optional)
- `messages` (`agents.sessions.list.response.500.messages`; array of object, required)
  - `message` (`agents.sessions.list.response.500.messages.message`; string, required)
- `success` (`agents.sessions.list.response.500.success`; boolean, required)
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

- `errors` (`agents.sessions.list.response.504.errors`; array of object, required)
  - `message` (`agents.sessions.list.response.504.errors.message`; string, required)
    - one of `"Gateway timeout"`
  - `detail` (`agents.sessions.list.response.504.errors.detail`; string, optional)
- `messages` (`agents.sessions.list.response.504.messages`; array of object, required)
  - `message` (`agents.sessions.list.response.504.messages.message`; string, required)
- `success` (`agents.sessions.list.response.504.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/agents/sessions/methods/list/index.md
