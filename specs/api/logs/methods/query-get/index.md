---
title: "Run a log query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run a log query

> **Deprecated.**

Path: API Reference › Logs

`GET /{account_or_zone}/{account_or_zone_id}/logs/explorer/query/sql`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logs/explorer/query/sql`

Run a SQL query against account or zone-level datasets. The SQL query is passed as the `query` query parameter. Because the query appears in the URL, it is subject to gateway and proxy URL-length limits and may be recorded in access logs. This endpoint is deprecated in favour of the POST variant which sends the query in the request body.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`accounts-logs-explorer-query-get.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`accounts-logs-explorer-query-get.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[a-f0-9]{32}$`

## Query parameters

- `query` (`accounts-logs-explorer-query-get.query.query`; string, required) — SQL query to execute.
  - maxLength: `4096`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logs/explorer/query/sql \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "query=$QUERY"
```

## Responses

### 200

Query results.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": [
    {}
  ],
  "result_info": {
    "dataset": "string"
  },
  "success": true
}
```

- `errors` (`accounts-logs-explorer-query-get.response.200.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-get.response.200.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-get.response.200.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-get.response.200.messages`; array of string, required)
- `result_info` (`accounts-logs-explorer-query-get.response.200.result_info`; object, required) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-get.response.200.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).
- `success` (`accounts-logs-explorer-query-get.response.200.success`; boolean, required)
- `result` (`accounts-logs-explorer-query-get.response.200.result`; array of object, optional, nullable)

### 400

Invalid request or unsupported query.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-get.response.400.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-get.response.400.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-get.response.400.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-get.response.400.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-get.response.400.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-get.response.400.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-get.response.400.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-get.response.400.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).

### 403

Missing permission to access the requested resource.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-get.response.403.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-get.response.403.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-get.response.403.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-get.response.403.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-get.response.403.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-get.response.403.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-get.response.403.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-get.response.403.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).

### 404

Requested resource not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-get.response.404.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-get.response.404.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-get.response.404.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-get.response.404.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-get.response.404.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-get.response.404.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-get.response.404.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-get.response.404.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).

### 422

The query needs more memory than a single query is allowed. Narrow the time range or simplify the aggregation.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-get.response.422.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-get.response.422.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-get.response.422.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-get.response.422.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-get.response.422.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-get.response.422.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-get.response.422.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-get.response.422.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).

### 507

Query exceeded internal memory or resource limits.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-get.response.507.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-get.response.507.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-get.response.507.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-get.response.507.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-get.response.507.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-get.response.507.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-get.response.507.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-get.response.507.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).


Source: https://docs.cf-api-docs.workers.dev/api/logs/methods/query-get/index.md
