---
title: "Delete a namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a namespace

Path: API Reference › Agent Memory

`DELETE /accounts/{account_id}/agent-memory/namespaces/{namespace_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces/{namespace_name}`

Deletes a namespace.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-namespace-delete.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`
- `namespace_name` (`agent-memory-namespace-delete.path.namespace_name`; string, required) — Namespace name.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"support-agent"`

## Code samples

### cf CLI

```cf
cf agent-memory delete-namespace <namespace-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces/$NAMESPACE_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Namespace deleted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`agent-memory-namespace-delete.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-namespace-delete.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-delete.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-delete.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-delete.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-namespace-delete.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-namespace-delete.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-namespace-delete.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-delete.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-delete.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-delete.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-namespace-delete.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-namespace-delete.response.200.result`; object, required, nullable)
- `success` (`agent-memory-namespace-delete.response.200.success`; boolean, required) — Always true for a successful response.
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

- `errors` (`agent-memory-namespace-delete.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-namespace-delete.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-delete.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-delete.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-delete.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-namespace-delete.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-namespace-delete.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-namespace-delete.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-delete.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-delete.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-delete.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-namespace-delete.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-namespace-delete.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-namespace-delete.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/delete-namespace/index.md
