---
title: "Remember a memory"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remember a memory

Path: API Reference › Agent Memory

`POST /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/remember`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/remember`

Stores a single memory explicitly.

Accepted token permissions (at least one required): `Agent Memory Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-remember.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`
- `namespace_name` (`agent-memory-remember.path.namespace_name`; string, required) — Namespace name.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"support-agent"`
- `profile_name` (`agent-memory-remember.path.profile_name`; string, required) — Profile name.
  - maxLength: `100` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"my-profile"`

## Request body

_Required._

- `content` (`agent-memory-remember.content`; string, required) — Raw memory content to store.
  - minLength: `1` · example: `"I prefer dark mode in the dashboard."`
- `sessionId` (`agent-memory-remember.sessionId`; string, optional, nullable) — Session identifier.
  - example: `"chat-session-42"`

## Example request

```json
{
  "content": "I prefer dark mode in the dashboard.",
  "sessionId": "chat-session-42"
}
```

## Code samples

### cf CLI

```cf
cf agent-memory remember <profile-name> \
    --namespace-name <namespace-name> \
    --content <content>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces/$NAMESPACE_NAME/profiles/$PROFILE_NAME/remember \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"content":"I prefer dark mode in the dashboard."}'
```

## Responses

### 200

Memory stored.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "content": "The user said they prefer dark mode and find the light theme too bright.",
    "createdAt": "2025-09-21T14:30:00Z",
    "id": "01JSGCEXAMP1E0000000000000",
    "sessionId": "chat-session-42",
    "summary": "User prefers dark mode in the dashboard.",
    "type": "fact",
    "updatedAt": "2025-09-21T14:30:00Z"
  },
  "success": true
}
```

- `errors` (`agent-memory-remember.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-remember.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-remember.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-remember.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-remember.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-remember.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-remember.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-remember.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-remember.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-remember.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-remember.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-remember.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-remember.response.200.result`; object, required)
  - `content` (`agent-memory-remember.response.200.result.content`; string, required) — Full memory content extracted from the conversation.
    - example: `"The user said they prefer dark mode and find the light theme too bright."`
  - `createdAt` (`agent-memory-remember.response.200.result.createdAt`; string, required) — Time the memory was created.
    - format: `date-time` · example: `"2025-09-21T14:30:00Z"`
  - `id` (`agent-memory-remember.response.200.result.id`; string, required) — Unique identifier of the memory.
    - example: `"01JSGCEXAMP1E0000000000000"`
  - `sessionId` (`agent-memory-remember.response.200.result.sessionId`; string, required, nullable) — Identifier of the session this memory is associated with.
    - example: `"chat-session-42"`
  - `summary` (`agent-memory-remember.response.200.result.summary`; string, required) — Short, human-readable summary of the memory.
    - example: `"User prefers dark mode in the dashboard."`
  - `type` (`agent-memory-remember.response.200.result.type`; string, required) — Classification of a memory: 'fact', 'event', 'instruction', or 'task'.
    - one of `"fact"`, `"event"`, `"instruction"`, `"task"` · example: `"fact"`
  - `updatedAt` (`agent-memory-remember.response.200.result.updatedAt`; string, required) — Time the memory was last updated.
    - format: `date-time` · example: `"2025-09-21T14:30:00Z"`
- `success` (`agent-memory-remember.response.200.success`; boolean, required) — Always true for a successful response.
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

- `errors` (`agent-memory-remember.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-remember.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-remember.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-remember.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-remember.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-remember.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-remember.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-remember.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-remember.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-remember.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-remember.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-remember.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-remember.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-remember.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/remember/index.md
