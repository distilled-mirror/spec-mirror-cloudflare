---
title: "List namespaces"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List namespaces

Path: API Reference › Agent Memory

`GET /accounts/{account_id}/agent-memory/namespaces`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces`

Lists all namespaces for the given account. Results are paginated.

Accepted token permissions (at least one required): `Agent Memory Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-namespace-list.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`

## Query parameters

- `per_page` (`agent-memory-namespace-list.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · example: `20`
- `order` (`agent-memory-namespace-list.query.order`; string, optional) — Field to order the results by.
  - one of `"id"`, `"name"` · example: `"id"`
- `direction` (`agent-memory-namespace-list.query.direction`; string, optional) — Direction to sort the results in.
  - one of `"asc"`, `"desc"` · example: `"asc"`
- `cursor` (`agent-memory-namespace-list.query.cursor`; string, optional) — Pagination cursor returned by a previous list response.

## Code samples

### cf CLI

```cf
cf agent-memory list-namespaces
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

A List of namespaces.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "created_at": "2025-09-21T14:30:00.000Z",
      "id": "01JSGCEXAMP1E0000000000000",
      "name": "support-agent",
      "updated_at": "2025-09-21T14:30:00.000Z"
    }
  ],
  "result_info": {
    "count": 1,
    "cursor": "01JSGCEXAMP1E0000000000000",
    "per_page": 20
  },
  "success": true
}
```

- `errors` (`agent-memory-namespace-list.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-namespace-list.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-list.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-list.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-list.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-namespace-list.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-namespace-list.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-namespace-list.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-list.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-list.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-list.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-namespace-list.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-namespace-list.response.200.result`; array of object, required)
  - `created_at` (`agent-memory-namespace-list.response.200.result.created_at`; string, required) — Time the namespace was created.
    - format: `date-time` · example: `"2025-09-21T14:30:00.000Z"`
  - `id` (`agent-memory-namespace-list.response.200.result.id`; string, required) — Unique identifier of the namespace.
    - example: `"01JSGCEXAMP1E0000000000000"`
  - `name` (`agent-memory-namespace-list.response.200.result.name`; string, required) — Namespace name.
    - example: `"support-agent"`
  - `updated_at` (`agent-memory-namespace-list.response.200.result.updated_at`; string, required) — Time the namespace was last updated.
    - format: `date-time` · example: `"2025-09-21T14:30:00.000Z"`
- `success` (`agent-memory-namespace-list.response.200.success`; boolean, required) — Always true for a successful response.
  - one of `true`
- `result_info` (`agent-memory-namespace-list.response.200.result_info`; object, optional)
  - `count` (`agent-memory-namespace-list.response.200.result_info.count`; integer, optional) — Number of results returned in this page.
    - example: `1`
  - `cursor` (`agent-memory-namespace-list.response.200.result_info.cursor`; string, optional) — Opaque cursor for the next page; omitted on the last page.
    - example: `"01JSGCEXAMP1E0000000000000"`
  - `per_page` (`agent-memory-namespace-list.response.200.result_info.per_page`; integer, optional) — Page size used for this query.
    - example: `20`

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

- `errors` (`agent-memory-namespace-list.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-namespace-list.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-list.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-list.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-list.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-namespace-list.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-namespace-list.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-namespace-list.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-namespace-list.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-namespace-list.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-namespace-list.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-namespace-list.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-namespace-list.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-namespace-list.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/list-namespaces/index.md
