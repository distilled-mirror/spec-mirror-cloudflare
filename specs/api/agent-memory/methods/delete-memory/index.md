---
title: "Delete a memory"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a memory

Path: API Reference › Agent Memory

`DELETE /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/memories/{memory_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/memories/{memory_id}`

Deletes a memory by ID. Removes the memory and any source messages linked to it. Returns the deleted memory.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-memory-delete.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`
- `namespace_name` (`agent-memory-memory-delete.path.namespace_name`; string, required) — Namespace name.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"support-agent"`
- `profile_name` (`agent-memory-memory-delete.path.profile_name`; string, required) — Profile name.
  - maxLength: `100` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"my-profile"`
- `memory_id` (`agent-memory-memory-delete.path.memory_id`; string, required) — Memory Identifier.
  - maxLength: `26` · minLength: `26` · pattern: `^[0-9A-HJKMNP-TV-Z]{26}$` · example: `"01JSGCEXAMP1E0000000000000"`

## Code samples

### cf CLI

```cf
cf agent-memory delete-memory <memory-id> \
    --namespace-name <namespace-name> \
    --profile-name <profile-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces/$NAMESPACE_NAME/profiles/$PROFILE_NAME/memories/$MEMORY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The deleted memory.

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

- `errors` (`agent-memory-memory-delete.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-memory-delete.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-memory-delete.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-memory-delete.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-memory-delete.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-memory-delete.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-memory-delete.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-memory-delete.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-memory-delete.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-memory-delete.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-memory-delete.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-memory-delete.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-memory-delete.response.200.result`; object, required)
  - `content` (`agent-memory-memory-delete.response.200.result.content`; string, required) — Full memory content extracted from the conversation.
    - example: `"The user said they prefer dark mode and find the light theme too bright."`
  - `createdAt` (`agent-memory-memory-delete.response.200.result.createdAt`; string, required) — Time the memory was created.
    - format: `date-time` · example: `"2025-09-21T14:30:00Z"`
  - `id` (`agent-memory-memory-delete.response.200.result.id`; string, required) — Unique identifier of the memory.
    - example: `"01JSGCEXAMP1E0000000000000"`
  - `sessionId` (`agent-memory-memory-delete.response.200.result.sessionId`; string, required, nullable) — Identifier of the session this memory is associated with.
    - example: `"chat-session-42"`
  - `summary` (`agent-memory-memory-delete.response.200.result.summary`; string, required) — Short, human-readable summary of the memory.
    - example: `"User prefers dark mode in the dashboard."`
  - `type` (`agent-memory-memory-delete.response.200.result.type`; string, required) — Classification of a memory: 'fact', 'event', 'instruction', or 'task'.
    - one of `"fact"`, `"event"`, `"instruction"`, `"task"` · example: `"fact"`
  - `updatedAt` (`agent-memory-memory-delete.response.200.result.updatedAt`; string, required) — Time the memory was last updated.
    - format: `date-time` · example: `"2025-09-21T14:30:00Z"`
- `success` (`agent-memory-memory-delete.response.200.success`; boolean, required) — Always true for a successful response.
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

- `errors` (`agent-memory-memory-delete.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-memory-delete.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-memory-delete.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-memory-delete.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-memory-delete.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-memory-delete.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-memory-delete.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-memory-delete.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-memory-delete.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-memory-delete.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-memory-delete.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-memory-delete.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-memory-delete.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-memory-delete.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/delete-memory/index.md
