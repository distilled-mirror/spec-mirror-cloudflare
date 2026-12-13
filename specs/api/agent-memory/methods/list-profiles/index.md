---
title: "List profiles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List profiles

Path: API Reference › Agent Memory

`GET /accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/agent-memory/namespaces/{namespace_name}/profiles`

Lists the profiles of a namespace, ordered by name. A profile appears once it has been used.

Accepted token permissions (at least one required): `Agent Memory Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`agent-memory-profile-list.path.account_id`; string, required) — Cloudflare Account ID.
  - minLength: `1` · pattern: `^\d+$`
- `namespace_name` (`agent-memory-profile-list.path.namespace_name`; string, required) — Namespace name.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]([a-z0-9-]*[a-z0-9])?$` · example: `"support-agent"`

## Query parameters

- `per_page` (`agent-memory-profile-list.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `500` · minimum: `1` · example: `20`
- `cursor` (`agent-memory-profile-list.query.cursor`; string, optional) — Opaque continuation cursor returned by a previous list response.
  - maxLength: `256` · minLength: `1` · pattern: `^[A-Za-z0-9_-]+$` · example: `"eyJ2IjoxLCJuIjoibXktcHJvZmlsZSJ9"`

## Code samples

### cf CLI

```cf
cf agent-memory list-profiles <namespace-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/agent-memory/namespaces/$NAMESPACE_NAME/profiles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

A page of profiles.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "createdAt": "2025-09-21T14:30:00Z",
      "name": "my-profile"
    }
  ],
  "result_info": {
    "count": 1,
    "cursor": "eyJ2IjoxLCJuIjoibXktcHJvZmlsZSJ9",
    "per_page": 20
  },
  "success": true
}
```

- `errors` (`agent-memory-profile-list.response.200.errors`; array of object, required) — Always empty for a successful response.
  - example: `[]`
  - `code` (`agent-memory-profile-list.response.200.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-profile-list.response.200.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-profile-list.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-profile-list.response.200.errors.source`; object, optional)
    - `pointer` (`agent-memory-profile-list.response.200.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-profile-list.response.200.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-profile-list.response.200.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-profile-list.response.200.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-profile-list.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-profile-list.response.200.messages.source`; object, optional)
    - `pointer` (`agent-memory-profile-list.response.200.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-profile-list.response.200.result`; array of object, required)
  - `createdAt` (`agent-memory-profile-list.response.200.result.createdAt`; string, required) — Time the profile was first recorded in the namespace index.
    - format: `date-time` · example: `"2025-09-21T14:30:00Z"`
  - `name` (`agent-memory-profile-list.response.200.result.name`; string, required) — Profile name.
    - example: `"my-profile"`
- `success` (`agent-memory-profile-list.response.200.success`; boolean, required) — Always true for a successful response.
  - one of `true`
- `result_info` (`agent-memory-profile-list.response.200.result_info`; object, optional)
  - `count` (`agent-memory-profile-list.response.200.result_info.count`; integer, optional) — Number of results returned in this page.
    - example: `1`
  - `cursor` (`agent-memory-profile-list.response.200.result_info.cursor`; string, optional) — Opaque cursor for the next page; omitted on the last page.
    - example: `"eyJ2IjoxLCJuIjoibXktcHJvZmlsZSJ9"`
  - `per_page` (`agent-memory-profile-list.response.200.result_info.per_page`; integer, optional) — Page size used for this query.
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

- `errors` (`agent-memory-profile-list.response.4XX.errors`; array of object, required) — One or more errors describing what went wrong.
  - example: `[{"code":1003,"message":"namespace not found"}]`
  - `code` (`agent-memory-profile-list.response.4XX.errors.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-profile-list.response.4XX.errors.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-profile-list.response.4XX.errors.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-profile-list.response.4XX.errors.source`; object, optional)
    - `pointer` (`agent-memory-profile-list.response.4XX.errors.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `messages` (`agent-memory-profile-list.response.4XX.messages`; array of object, required) — Informational, non-error messages, if any.
  - example: `[]`
  - `code` (`agent-memory-profile-list.response.4XX.messages.code`; number, required) — Machine-readable status code.
    - example: `1003`
  - `message` (`agent-memory-profile-list.response.4XX.messages.message`; string, required) — Human-readable message describing the error or status.
    - example: `"namespace not found"`
  - `documentation_url` (`agent-memory-profile-list.response.4XX.messages.documentation_url`; string, optional) — Link to relevant documentation, when available.
  - `source` (`agent-memory-profile-list.response.4XX.messages.source`; object, optional)
    - `pointer` (`agent-memory-profile-list.response.4XX.messages.source.pointer`; string, optional) — JSON pointer to the request field that caused the error.
      - example: `"/name"`
- `result` (`agent-memory-profile-list.response.4XX.result`; object, required, nullable) — Always null for an error response.
- `success` (`agent-memory-profile-list.response.4XX.success`; boolean, required) — Always false for an error response.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/agent-memory/methods/list-profiles/index.md
