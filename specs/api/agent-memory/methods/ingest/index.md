---
title: "Ingest messages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Ingest messages

Path: API Reference › Agent Memory

`POST /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/ingest`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/ingest`

Processes a conversation and extracts structured memories from it. Agent Memory identifies facts, events, instructions, and tasks automatically.

Accepted token permissions (at least one required): `Agent Memory Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-ingest.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`
- `namespace_name` (`agent-memory-ingest.path.namespace_name`; string, required) — Namespace name.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"support-agent"`
- `profile_name` (`agent-memory-ingest.path.profile_name`; string, required) — Profile name.
  - maxLength: `100` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"my-profile"`

## Request body

_Required._

- `messages` (`agent-memory-ingest.messages`; array of object, required) — Conversation messages to extract memories from.
  - `content` (`agent-memory-ingest.messages.content`; string, required) — Text content of the message.
    - minLength: `1` · example: `"I really prefer dark mode in the dashboard."`
  - `role` (`agent-memory-ingest.messages.role`; string, required) — Author role of the message.
    - one of `"system"`, `"user"`, `"assistant"` · example: `"user"`
  - `timestamp` (`agent-memory-ingest.messages.timestamp`; string, optional) — Message timestamp.
    - example: `"2025-09-21T14:30:00Z"`
- `sessionId` (`agent-memory-ingest.sessionId`; string, optional, nullable) — Session identifier.
  - example: `"chat-session-42"`

## Example request

```json
{
  "messages": [
    {
      "content": "I really prefer dark mode in the dashboard.",
      "role": "user",
      "timestamp": "2025-09-21T14:30:00Z"
    }
  ],
  "sessionId": "chat-session-42"
}
```

## Code samples

### cf CLI

```cf
cf agent-memory ingest <profile-name> \
    --namespace-name <namespace-name> \
    --messages <messages>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces/$NAMESPACE_NAME/profiles/$PROFILE_NAME/ingest \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"messages":[{"content":"I really prefer dark mode in the dashboard.","role":"user"}]}'
```

## Responses

### 200

Conversation ingested.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`agent-memory-ingest.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-ingest.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-ingest.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-ingest.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-ingest.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-ingest.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-ingest.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-ingest.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-ingest.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-ingest.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-ingest.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-ingest.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-ingest.response.200.result`; object, required, nullable)
- `success` (`agent-memory-ingest.response.200.success`; boolean, required) — Always true for a successful response.
  - one of `true`

### 4XX

Error response.

#### Example

```json
{
  "errors": [
    {
      "code": 1003,
      "message": "namespace not found"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`agent-memory-ingest.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-ingest.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-ingest.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-ingest.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-ingest.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-ingest.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-ingest.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-ingest.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-ingest.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-ingest.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-ingest.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-ingest.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-ingest.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-ingest.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/ingest/index.md
