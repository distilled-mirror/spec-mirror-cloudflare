---
title: "Get a profile summary"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a profile summary

Path: API Reference › Agent Memory

`POST /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/summary`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles/{profile_name}/summary`

Generates a paste-ready prompt block summarizing everything stored in a memory profile.

Accepted token permissions (at least one required): `Agent Memory Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-summary.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`
- `namespace_name` (`agent-memory-summary.path.namespace_name`; string, required) — Namespace name.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"support-agent"`
- `profile_name` (`agent-memory-summary.path.profile_name`; string, required) — Profile name.
  - maxLength: `100` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"my-profile"`

## Request body

_Required._

- `sessionId` (`agent-memory-summary.sessionId`; string, optional, nullable) — Session identifier.
  - example: `"chat-session-42"`

## Example request

```json
{
  "sessionId": "chat-session-42"
}
```

## Code samples

### cf CLI

```cf
cf agent-memory summary <profile-name> \
    --namespace-name <namespace-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces/$NAMESPACE_NAME/profiles/$PROFILE_NAME/summary \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"sessionId":"chat-session-42"}'
```

## Responses

### 200

Profile summary.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "summary": "Profile context as of 2 January 2025.\n🔴 (fact) Prefers dark mode\n🟡 (task) Finish onboarding"
  },
  "success": true
}
```

- `errors` (`agent-memory-summary.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-summary.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-summary.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-summary.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-summary.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-summary.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-summary.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-summary.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-summary.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-summary.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-summary.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-summary.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-summary.response.200.result`; object, required)
  - `summary` (`agent-memory-summary.response.200.result.summary`; string, required) — Paste-ready prompt block summarizing everything stored in the profile.
    - example: `"Profile context as of 2 January 2025.\n🔴 (fact) Prefers dark mode\n🟡 (task) Finish onboarding"`
- `success` (`agent-memory-summary.response.200.success`; boolean, required) — Always true for a successful response.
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

- `errors` (`agent-memory-summary.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-summary.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-summary.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-summary.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-summary.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-summary.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-summary.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-summary.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-summary.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-summary.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-summary.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-summary.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-summary.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-summary.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/summary/index.md
