---
title: "Execute an Analytics Engine SQL query via request body"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Execute an Analytics Engine SQL query via request body

Path: API Reference › Analytics Engine › SQL

`POST /accounts/{account_id}/analytics_engine/sql`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/analytics_engine/sql`

Executes a SQL query against Workers Analytics Engine data. Pass the SQL query in the request body as plain text. The response uses newline-delimited JSON (NDJSON) by default, or a single JSON object when the query includes a FORMAT JSON clause. Prefer this method for longer queries that may exceed URL length limits.

Accepted token permissions (at least one required): `Account Analytics Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`analytics-engine-sql-query-post.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body (text/plain)

_Required._

Type: `string`

## Example requests

### Aggregation with time filter

```text
SELECT blob1, sum(double1) as total
FROM my_dataset
WHERE timestamp > NOW() - INTERVAL '7' DAY
GROUP BY blob1
ORDER BY total DESC
LIMIT 100

```

### Query with JSON output format

```text
SELECT blob1, count() FROM my_dataset GROUP BY blob1 FORMAT JSON
```

### Simple count query

```text
SELECT count() FROM my_dataset
```

## Code samples

### cf CLI

```cf
cf analytics-engine sql query
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/analytics_engine/sql \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: text/plain' \
    --data-raw 'SELECT blob1, sum(double1) as total
FROM my_dataset
WHERE timestamp > NOW() - INTERVAL '"'"'7'"'"' DAY
GROUP BY blob1
ORDER BY total DESC
LIMIT 100
'
```

## Responses

### 200

Query executed successfully. Results are returned as newline-delimited JSON (NDJSON) by default. Each line is a JSON object representing one row of results. If the FORMAT JSON clause is used in the query, the response is a single JSON object with data, meta, and rows fields.

Headers:

- `X-Query-Id` (`analytics-engine-sql-query-post.response.200.header.X-Query-Id`; string, optional) — Unique identifier for this query execution.
  - example: `"01HXYZ1234ABCDEF5678"`

#### Body (application/json)

- `data` (`analytics-engine-sql-query-post.response.200.data`; array of object, required) — Array of result rows. Each row is an object with keys corresponding to the selected columns.
- `meta` (`analytics-engine-sql-query-post.response.200.meta`; array of object, required) — Column metadata describing the name and type of each column in the result set.
  - `name` (`analytics-engine-sql-query-post.response.200.meta.name`; string, required) — Column name.
  - `type` (`analytics-engine-sql-query-post.response.200.meta.type`; string, required) — Column data type.
- `rows` (`analytics-engine-sql-query-post.response.200.rows`; integer, required) — Total number of rows in the result set.

##### Example

```json
{
  "data": [
    {
      "blob1": "US",
      "count()": 1523
    },
    {
      "blob1": "DE",
      "count()": 847
    }
  ],
  "meta": [
    {
      "name": "blob1",
      "type": "String"
    },
    {
      "name": "count()",
      "type": "UInt64"
    }
  ],
  "rows": 2
}
```

#### Body (application/x-ndjson)

Type: `string`

##### Example

```json
"{\"blob1\":\"US\",\"count()\":1523}\n{\"blob1\":\"DE\",\"count()\":847}\n{\"blob1\":\"GB\",\"count()\":612}\n"
```

### 400

Bad request. The query parameter or request body is missing or malformed.

#### Example

```text
Content type error
```

#### Body (text/plain)

Type: `string`

### 403

Forbidden. Authentication failed, the account does not have access to Analytics Engine, or the provided token does not have the required permissions. This service returns 403 for all authentication and authorization failures (missing token, invalid token, audience mismatch, account mismatch, or insufficient entitlements).

#### Example

```text
Authorization error
```

#### Body (text/plain)

Type: `string`

### 422

Unprocessable Entity. The SQL query failed validation. Common causes include syntax errors, references to unknown columns, unsupported SQL features (JOINs, non-SELECT statements), type mismatches in expressions, and GROUP BY violations.

#### Example

```text
Input was invalid: syntax error at position 15
```

#### Body (text/plain)

Type: `string`

### 429

Too Many Requests. The account has exceeded the concurrent query limit, the global query pool is full, or a resource limit was hit (query too slow, too much memory, result too large).

#### Example

```text
Resource limit: Your query requires too much memory. Try simplifying the query or narrowing the time range.
```

#### Body (text/plain)

Type: `string`

### 500

Internal Server Error. An unexpected error occurred during query execution. This may indicate a transient backend issue. Retrying the request after a brief delay is recommended.

#### Example

```text
Sorry, we were unable to evaluate your query. Please try again later.
```

#### Body (text/plain)

Type: `string`

### 503

Service Unavailable. The query queue wait timeout expired before a processing slot became available. This occurs under heavy load when per-account or global concurrency limits are saturated. Retry the request after a brief delay.

#### Example

```text
Query timed out waiting in queue. The system is under heavy load. Please try again later.
```

#### Body (text/plain)

Type: `string`

### 504

Gateway Timeout. The query exceeded the 60-second execution timeout. Simplify the query, narrow the time range, or add more restrictive filters to reduce execution time.

#### Example

```text
Gateway Timeout
```

#### Body (text/plain)

Type: `string`


Source: https://docs.cf-api-docs.workers.dev/api/analytics-engine/sql/methods/query/index.md
