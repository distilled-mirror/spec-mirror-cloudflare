---
title: "Query analytics datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query analytics datasets

Path: API Reference › Analytics › SQL › Accounts

`POST /accounts/{account_id}/analytics/sql`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/analytics/sql`

Executes a SQL query scoped to the account in the path. The account is taken from the URL path, so no account scope is needed in the SQL or JSON body. During the migration period, an explicitly supplied account scope is deprecated and must match the path account. Any requested zones must belong to that account. Query parameters, time ranges, output formats, authorization, and responses follow the legacy query endpoint.

Accepted token permissions (at least one required): `Account Analytics Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`sql-api-query-post-account-scoped.path.account_id`; string, required) — 32-character hexadecimal account identifier (account tag).
  - pattern: `^[a-f0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`

## Request body (application/json)

_Required._

- `query` (`sql-api-query-post-account-scoped.query`; string, required) — SQL query to execute. A trailing FORMAT selects JSON, JSONEachRow, TabSeparated, or TSV output on any dataset.
- `params` (`sql-api-query-post-account-scoped.params`; one of, optional) — Positional array values for `$1`, `$2`, and similar placeholders, or named object values for placeholders such as `$status`.
  - one of the following:
    - `array<one of>`
      - one of the following:
        - `string`
        - `number`
        - `boolean`
    - `object`
- `scope` (`sql-api-query-post-account-scoped.scope`; analytics-sql\_SqlQueryScope, optional) — Account or zone scope applied to the query. Include exactly one scope tag. Do not include account or zone tenancy predicates in the SQL query when this field is present.
  - one of the following:
    - `analytics-sql_SqlQueryAccountScope`
      - `accountTag` (`analytics-sql_SqlQueryAccountScope.accountTag`; string, required, deprecated) — Deprecated. Use the account-scoped SQL endpoint, which takes the account from the URL path, and omit this field. During the migration period it remains accepted and must be a 32-character lowercase hex string; on an account-scoped request it must match the path account.
        - pattern: `^[0-9a-f]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
    - `analytics-sql_SqlQueryZoneScope`
      - `zoneTag` (`analytics-sql_SqlQueryZoneScope.zoneTag`; string, required) — Zone tag used to authorize and scope the query. Must be a 32-character lowercase hex string.
        - pattern: `^[0-9a-f]{32}$` · example: `"023e105f2fd349899d7634a245f8ca0f"`
- `time_range` (`sql-api-query-post-account-scoped.time_range`; object, optional) — Time bounds applied to the dataset's timestamp column. Do not include timestamp predicates in the SQL query when this field is present.
  - `start` (`sql-api-query-post-account-scoped.time_range.start`; string, required) — Inclusive lower bound for the dataset's timestamp column.
    - example: `"2026-01-01T00:00:00Z"`
  - `end` (`sql-api-query-post-account-scoped.time_range.end`; string, optional) — Inclusive upper bound for the dataset's timestamp column.
    - example: `"2026-01-02T00:00:00Z"`

## Example request

```json
{
  "params": {
    "status": 404
  },
  "query": "SELECT edgeResponseStatus FROM events.httpRequests WHERE edgeResponseStatus = $status LIMIT 10",
  "scope": {
    "accountTag": "0123456789abcdef0123456789abcdef"
  },
  "time_range": {
    "end": "2026-01-02T00:00:00Z",
    "start": "2026-01-01T00:00:00Z"
  }
}
```

## Request body (text/plain)

Type: `string`

### Example

```text
SELECT edgeResponseStatus FROM events.httpRequests WHERE datetime > '2026-01-01' LIMIT 10
```

## Code samples

### cf CLI

```cf
cf sql query <query>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/analytics/sql \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"params":{"status":404},"query":"SELECT edgeResponseStatus FROM events.httpRequests WHERE edgeResponseStatus = $status LIMIT 10","scope":{"accountTag":"0123456789abcdef0123456789abcdef"},"time_range":{"end":"2026-01-02T00:00:00Z","start":"2026-01-01T00:00:00Z"}}'
```

## Responses

### 200

Query executed successfully. Columns that the query reaches only through `*` exclude any that the caller is not permitted to read. ClickHouse's default JSON envelope has data, rows, and statistics; explicit FORMAT JSON additionally has typed metadata and rows_before_limit_at_least. Log Explorer's default and FORMAT JSON responses use its existing {data, rows} envelope, without unavailable metadata, pre-limit counts, or statistics. FORMAT JSONEachRow returns newline-delimited JSON objects. FORMAT TabSeparated and TSV return escaped tab-separated rows without a header; Log Explorer serializes nested JSON values as compact JSON text in one field.

#### Body (application/json)

One of the following:

- `analytics-sql_SqlQueryResponse`
  - `data` (`analytics-sql_SqlQueryResponse.data`; array of object, required) — Query result rows keyed by the selected column names.
  - `rows` (`analytics-sql_SqlQueryResponse.rows`; integer, required) — Number of rows in `data`.
    - format: `int64` · minimum: `0`
  - `statistics` (`analytics-sql_SqlQueryResponse.statistics`; object, required) — Execution statistics. All counters are zero for queries authorized through Worker script grants.
    - `abr_multiplier` (`analytics-sql_SqlQueryResponse.statistics.abr_multiplier`; number, required) — Sampling interval of the ABR tier that answered the query on the ClickHouse backend — the thinning factor of the ladder table that was queried, not the effective ratio of original rows represented by the returned rows (compute that with `COUNT(*) / SUM(1/sampleInterval)`; see the SQL reference). `1` means full resolution — an unsampled dataset, a full-resolution tier, a cached response, or no tier reported. Weighted aggregates such as `COUNT(*)` are already resolution-stable and must not be divided by this value. Log Explorer responses have no `statistics` envelope.
      - format: `double` · minimum: `1`
    - `bytes_read` (`analytics-sql_SqlQueryResponse.statistics.bytes_read`; integer, required) — Number of source bytes read while executing the query.
      - format: `int64` · minimum: `0`
    - `elapsed_ms` (`analytics-sql_SqlQueryResponse.statistics.elapsed_ms`; integer, required) — Backend execution time in milliseconds.
      - format: `int64` · minimum: `0`
    - `rows_read` (`analytics-sql_SqlQueryResponse.statistics.rows_read`; integer, required) — Number of source rows read while executing the query.
      - format: `int64` · minimum: `0`
- `analytics-sql_ClickHouseJsonQueryResponse`
  - `data` (`analytics-sql_ClickHouseJsonQueryResponse.data`; array of object, required)
  - `meta` (`analytics-sql_ClickHouseJsonQueryResponse.meta`; array of object, required)
    - `name` (`analytics-sql_ClickHouseJsonQueryResponse.meta.name`; string, required)
    - `type` (`analytics-sql_ClickHouseJsonQueryResponse.meta.type`; string, required)
  - `rows` (`analytics-sql_ClickHouseJsonQueryResponse.rows`; integer, required)
    - format: `int64` · minimum: `0`
  - `rows_before_limit_at_least` (`analytics-sql_ClickHouseJsonQueryResponse.rows_before_limit_at_least`; integer, required) — ClickHouse pre-limit count, or rows when unavailable.
    - format: `int64` · minimum: `0`
  - `statistics` (`analytics-sql_ClickHouseJsonQueryResponse.statistics`; object, required) — Execution statistics. All counters are zero for queries authorized through Worker script grants.
    - `abr_multiplier` (`analytics-sql_ClickHouseJsonQueryResponse.statistics.abr_multiplier`; number, required) — Sampling interval of the ABR tier that answered the query on the ClickHouse backend — the thinning factor of the ladder table that was queried, not the effective ratio of original rows represented by the returned rows (compute that with `COUNT(*) / SUM(1/sampleInterval)`; see the SQL reference). `1` means full resolution — an unsampled dataset, a full-resolution tier, a cached response, or no tier reported. Weighted aggregates such as `COUNT(*)` are already resolution-stable and must not be divided by this value. Log Explorer responses have no `statistics` envelope.
      - format: `double` · minimum: `1`
    - `bytes_read` (`analytics-sql_ClickHouseJsonQueryResponse.statistics.bytes_read`; integer, required) — Number of source bytes read while executing the query.
      - format: `int64` · minimum: `0`
    - `elapsed_ms` (`analytics-sql_ClickHouseJsonQueryResponse.statistics.elapsed_ms`; integer, required) — Backend execution time in milliseconds.
      - format: `int64` · minimum: `0`
    - `rows_read` (`analytics-sql_ClickHouseJsonQueryResponse.statistics.rows_read`; integer, required) — Number of source rows read while executing the query.
      - format: `int64` · minimum: `0`
- `analytics-sql_LogExplorerQueryResponse`
  - `data` (`analytics-sql_LogExplorerQueryResponse.data`; array of object, required) — Log Explorer query rows keyed by selected column names.
  - `rows` (`analytics-sql_LogExplorerQueryResponse.rows`; integer, required) — Number of rows in data.
    - format: `int64` · minimum: `0`

##### Example

```json
{
  "data": [
    {}
  ],
  "rows": 0,
  "statistics": {
    "abr_multiplier": 1,
    "bytes_read": 0,
    "elapsed_ms": 0,
    "rows_read": 0
  }
}
```

#### Body (text/tab-separated-values)

Type: `string`

##### Example

```text
string
```

#### Body (application/x-ndjson)

Type: `string`

##### Example

```json
"string"
```

### 400

The request is malformed, or authentication was rejected by the API gateway before the request reached the SQL service.

#### Example

```json
{
  "code": 0,
  "error_chain": [
    {
      "code": 0,
      "error_chain": [],
      "message": "string"
    }
  ],
  "message": "string"
}
```

One of the following:

- `analytics-sql_ApiErrorResponse`
  - `code` (`analytics-sql_ApiErrorResponse.code`; integer, required) — Machine-readable error code.
    - format: `int64` · minimum: `0`
  - `message` (`analytics-sql_ApiErrorResponse.message`; string, required) — Human-readable error message.
  - `error_chain` (`analytics-sql_ApiErrorResponse.error_chain`; array of object, optional) — Additional errors that caused this error.
    - `code` (`analytics-sql_ApiErrorResponse.error_chain.code`; integer, required) — Machine-readable error code.
      - format: `int64` · minimum: `0`
    - `message` (`analytics-sql_ApiErrorResponse.error_chain.message`; string, required) — Human-readable error message.
    - `error_chain` (`analytics-sql_ApiErrorResponse.error_chain.error_chain`; array of analytics-sql\_ApiErrorResponse, optional) — Additional errors that caused this error.
- `analytics-sql_GatewayApiErrorResponse`
  - `errors` (`analytics-sql_GatewayApiErrorResponse.errors`; array of object, required)
    - `code` (`analytics-sql_GatewayApiErrorResponse.errors.code`; integer, required) — Machine-readable error code.
      - format: `int64` · minimum: `0`
    - `message` (`analytics-sql_GatewayApiErrorResponse.errors.message`; string, required) — Human-readable error message.
    - `error_chain` (`analytics-sql_GatewayApiErrorResponse.errors.error_chain`; array of object, optional) — Additional errors that caused this error.
      - `code` (`analytics-sql_GatewayApiErrorResponse.errors.error_chain.code`; integer, required) — Machine-readable error code.
        - format: `int64` · minimum: `0`
      - `message` (`analytics-sql_GatewayApiErrorResponse.errors.error_chain.message`; string, required) — Human-readable error message.
      - `error_chain` (`analytics-sql_GatewayApiErrorResponse.errors.error_chain.error_chain`; array of analytics-sql\_ApiErrorResponse, optional) — Additional errors that caused this error.
  - `messages` (`analytics-sql_GatewayApiErrorResponse.messages`; array of object, required)
    - `code` (`analytics-sql_GatewayApiErrorResponse.messages.code`; integer, required) — Machine-readable error code.
      - format: `int64` · minimum: `0`
    - `message` (`analytics-sql_GatewayApiErrorResponse.messages.message`; string, required) — Human-readable error message.
    - `error_chain` (`analytics-sql_GatewayApiErrorResponse.messages.error_chain`; array of object, optional) — Additional errors that caused this error.
      - `code` (`analytics-sql_GatewayApiErrorResponse.messages.error_chain.code`; integer, required) — Machine-readable error code.
        - format: `int64` · minimum: `0`
      - `message` (`analytics-sql_GatewayApiErrorResponse.messages.error_chain.message`; string, required) — Human-readable error message.
      - `error_chain` (`analytics-sql_GatewayApiErrorResponse.messages.error_chain.error_chain`; array of analytics-sql\_ApiErrorResponse, optional) — Additional errors that caused this error.
  - `result` (`analytics-sql_GatewayApiErrorResponse.result`; object, required, nullable)
  - `success` (`analytics-sql_GatewayApiErrorResponse.success`; boolean, required)
    - one of `false`

### 403

Authentication failed, the caller is not authorized, or the query references a column the caller is not permitted to read.

#### Example

```text
Authorization error
```

#### Body (text/plain)

Type: `string`

### 422

The SQL query or its parameters are invalid, including invalid function arguments, or the queried dataset is not available in the region serving this account.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`

### 429

The query exceeded a resource or request-rate limit.

#### Example

```text
string
```

Headers:

- `Retry-After` (`sql-api-query-post-account-scoped.response.429.header.Retry-After`; integer, optional) — Seconds to wait before retrying. Present when the account request rate limit is exceeded; omitted for query resource limits.
  - format: `int64` · minimum: `0`

#### Body (text/plain)

Type: `string`

### 500

An internal error occurred.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`

### 501

The query uses a SQL feature that is not implemented.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`

### 503

A required service is temporarily unavailable.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`

### 507

The query exhausted available resources.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`


Source: https://docs.cf-api-docs.workers.dev/api/analytics/sql/accounts/methods/post/index.md
