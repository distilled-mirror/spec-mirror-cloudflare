---
title: "Get a namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a namespace

Path: API Reference › Agent Memory

`GET /accounts/{account_id}/agent-memory/namespaces/{namespace_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces/{namespace_name}`

Gets a namespace by name.

Accepted token permissions (at least one required): `Agent Memory Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-namespace-get.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`
- `namespace_name` (`agent-memory-namespace-get.path.namespace_name`; string, required) — Namespace name.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"support-agent"`

## Code samples

### cf CLI

```cf
cf agent-memory get-namespace <namespace-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces/$NAMESPACE_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The requested namespace.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "created_at": "2025-09-21T14:30:00.000Z",
    "id": "01JSGCEXAMP1E0000000000000",
    "name": "support-agent",
    "updated_at": "2025-09-21T14:30:00.000Z"
  },
  "success": true
}
```

- `errors` (`agent-memory-namespace-get.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-namespace-get.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-get.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-get.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-get.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-namespace-get.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-namespace-get.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-namespace-get.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-get.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-get.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-get.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-namespace-get.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-namespace-get.response.200.result`; object, required)
  - `created_at` (`agent-memory-namespace-get.response.200.result.created_at`; string, required) — Time the namespace was created.
    - format: `date-time` · example: `"2025-09-21T14:30:00.000Z"`
  - `id` (`agent-memory-namespace-get.response.200.result.id`; string, required) — Unique identifier of the namespace.
    - example: `"01JSGCEXAMP1E0000000000000"`
  - `name` (`agent-memory-namespace-get.response.200.result.name`; string, required) — Namespace name.
    - example: `"support-agent"`
  - `updated_at` (`agent-memory-namespace-get.response.200.result.updated_at`; string, required) — Time the namespace was last updated.
    - format: `date-time` · example: `"2025-09-21T14:30:00.000Z"`
- `success` (`agent-memory-namespace-get.response.200.success`; boolean, required) — Always true for a successful response.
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

- `errors` (`agent-memory-namespace-get.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-namespace-get.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-get.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-get.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-get.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-namespace-get.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-namespace-get.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-namespace-get.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-get.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-get.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-get.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-namespace-get.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-namespace-get.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-namespace-get.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/get-namespace/index.md
