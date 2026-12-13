---
title: "Recall memories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Recall memories

Path: API Reference › Agent Memory

`POST /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/recall`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/recall`

Retrieves memories relevant to the query and returns a synthesized answer.

Accepted token permissions (at least one required): `Agent Memory Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-recall.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`
- `namespace_name` (`agent-memory-recall.path.namespace_name`; string, required) — Namespace name.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"support-agent"`
- `profile_name` (`agent-memory-recall.path.profile_name`; string, required) — Profile name.
  - maxLength: `100` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"my-profile"`

## Request body

_Required._

- `query` (`agent-memory-recall.query`; string, required) — Natural-language query to match against stored memories.
  - minLength: `1` · example: `"What are my UI preferences?"`
- `referenceDate` (`agent-memory-recall.referenceDate`; string, optional) — Temporal anchor for relative date references in the query.
  - example: `"2025-09-21T00:00:00Z"`
- `responseLength` (`agent-memory-recall.responseLength`; string, optional) — Verbosity of the synthesized answer. Defaults to 'medium'.
  - one of `"short"`, `"medium"`, `"long"` · example: `"short"`
- `thinkingLevel` (`agent-memory-recall.thinkingLevel`; string, optional) — Recall intensity / search depth. Defaults to 'low'.
  - one of `"low"`, `"medium"`, `"high"` · example: `"medium"`

## Example request

```json
{
  "query": "What are my UI preferences?",
  "referenceDate": "2025-09-21T00:00:00Z",
  "responseLength": "short",
  "thinkingLevel": "medium"
}
```

## Code samples

### cf CLI

```cf
cf agent-memory recall <profile-name> \
    --namespace-name <namespace-name> \
    --query <query>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces/$NAMESPACE_NAME/profiles/$PROFILE_NAME/recall \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"query":"What are my UI preferences?"}'
```

## Responses

### 200

Recall result.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "answer": "You prefer dark mode in the dashboard.",
    "candidates": [
      {
        "id": "01JSGCEXAMP1E0000000000000",
        "score": 0.87,
        "sessionId": "chat-session-42",
        "summary": "User prefers dark mode in the dashboard."
      }
    ],
    "count": 1
  },
  "success": true
}
```

- `errors` (`agent-memory-recall.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-recall.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-recall.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-recall.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-recall.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-recall.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-recall.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-recall.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-recall.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-recall.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-recall.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-recall.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-recall.response.200.result`; object, required)
  - `candidates` (`agent-memory-recall.response.200.result.candidates`; array of object, required) — Matching memories ranked by relevance (most relevant first).
    - `id` (`agent-memory-recall.response.200.result.candidates.id`; string, required) — Unique identifier of the memory.
      - example: `"01JSGCEXAMP1E0000000000000"`
    - `score` (`agent-memory-recall.response.200.result.candidates.score`; number, required) — Relevance score for the query; higher is more relevant.
      - example: `0.87`
    - `sessionId` (`agent-memory-recall.response.200.result.candidates.sessionId`; string, required, nullable) — Session the candidate memory is associated with, or null if not session-scoped.
      - example: `"chat-session-42"`
    - `summary` (`agent-memory-recall.response.200.result.candidates.summary`; string, required) — Short summary of the candidate memory.
      - example: `"User prefers dark mode in the dashboard."`
  - `count` (`agent-memory-recall.response.200.result.count`; number, required) — Number of matching memories returned in `candidates`.
    - example: `1`
  - `answer` (`agent-memory-recall.response.200.result.answer`; string, optional) — LLM-synthesized answer to the query. Omitted when synthesis is skipped.
    - example: `"You prefer dark mode in the dashboard."`
- `success` (`agent-memory-recall.response.200.success`; boolean, required) — Always true for a successful response.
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

- `errors` (`agent-memory-recall.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-recall.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-recall.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-recall.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-recall.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-recall.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-recall.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-recall.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-recall.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-recall.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-recall.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-recall.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-recall.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-recall.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/recall/index.md
