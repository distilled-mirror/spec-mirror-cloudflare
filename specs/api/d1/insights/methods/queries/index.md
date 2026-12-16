---
title: "List Top D1 Queries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Top D1 Queries

Path: API Reference › D1 › Insights

`GET /accounts/{account_id}/d1/insights/queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/insights/queries`

List the SQL statements with the highest usage in a time window, across all databases in your
account or for one database, sorted by `order_by` from highest to lowest.

Each item is one query text in one database. The same text run in two databases is two items.

Values are estimates computed from sampled per-statement data. They include statements that
failed with a SQL error, and deleted databases. They do not include imports and exports, so they
can be lower than the totals from `GET /accounts/{account_id}/d1/insights/databases`, billing, and
the GraphQL Analytics API.

Usage is available a few minutes after a query completes.

For more complex filtering, or other metrics, groupings or time windows, run your own SQL on the
`events.d1Queries` dataset with `cf sql query`. For examples, see https://developers.cloudflare.com/d1/observability/find-expensive-queries/

Accepted token permissions (at least one required): `D1 Metadata Read`, `AI Search Index Engine`, `D1 Read`, `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-list-insights-queries.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `order_by` (`d1-list-insights-queries.query.order_by`; string, optional) — The usage metric to sort by, from highest to lowest. `duration` sorts by `total_duration_ms`.
  - one of `"rows_read"`, `"duration"`, `"executions"` · default: `"rows_read"`
- `database_id` (`d1-list-insights-queries.query.database_id`; string, optional) — Only return queries for this database. Defaults to all databases in the account. A database with no usage in the window, or that is not in the account, returns an empty list.
  - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
- `since` (`d1-list-insights-queries.query.since`; string, optional) — Start of the window (inclusive), in RFC 3339 format. Defaults to 24 hours before `until`. Must be before `until`, and at most 90 days ago. The window from `since` to `until` must be at most 7 days.
  - format: `date-time` · example: `"2026-10-01T00:00:00Z"`
- `until` (`d1-list-insights-queries.query.until`; string, optional) — End of the window (exclusive), in RFC 3339 format. Defaults to the current time.
  - format: `date-time` · example: `"2026-10-02T00:00:00Z"`
- `limit` (`d1-list-insights-queries.query.limit`; integer, optional) — Maximum number of queries to return. Results are not paginated, so only the top `limit` queries are returned.
  - maximum: `1000` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf d1 insights queries
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/insights/queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List top D1 queries response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "avg_duration_ms": 1.5,
      "database_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "executions": 3000,
      "query": "SELECT * FROM users WHERE email = ?",
      "rows_read": 1500000,
      "rows_returned": 3000,
      "rows_written": 0,
      "total_duration_ms": 4500.5
    }
  ],
  "result_info": {
    "count": 1,
    "order_by": "rows_read",
    "query_window": {
      "from": "2026-10-01T00:00:00.000Z",
      "to": "2026-10-02T00:00:00.000Z"
    }
  }
}
```

- `errors` (`d1-list-insights-queries.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-list-insights-queries.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-list-insights-queries.response.200.errors.message`; string, required)
- `messages` (`d1-list-insights-queries.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-list-insights-queries.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-list-insights-queries.response.200.messages.message`; string, required)
- `success` (`d1-list-insights-queries.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-list-insights-queries.response.200.result`; array of object, required)
  - `avg_duration_ms` (`d1-list-insights-queries.response.200.result.avg_duration_ms`; number, optional) — Average execution time, in milliseconds: `total_duration_ms` / `executions`.
    - example: `1.5`
  - `database_id` (`d1-list-insights-queries.response.200.result.database_id`; string, optional) — D1 database identifier (UUID).
    - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
  - `executions` (`d1-list-insights-queries.response.200.result.executions`; integer, optional) — Estimated number of times the statement ran in the window.
    - example: `3000`
  - `query` (`d1-list-insights-queries.response.200.result.query`; string, optional) — The SQL statement text, as sent to the database (at most 4096 characters).
    - example: `"SELECT * FROM users WHERE email = ?"`
  - `rows_read` (`d1-list-insights-queries.response.200.result.rows_read`; integer, optional) — Estimated number of rows read in the window.
    - example: `1500000`
  - `rows_returned` (`d1-list-insights-queries.response.200.result.rows_returned`; integer, optional) — Estimated number of rows returned in the window.
    - example: `3000`
  - `rows_written` (`d1-list-insights-queries.response.200.result.rows_written`; integer, optional) — Estimated number of rows written in the window.
    - example: `0`
  - `total_duration_ms` (`d1-list-insights-queries.response.200.result.total_duration_ms`; number, optional) — Estimated total execution time in the window, in milliseconds.
    - example: `4500.5`
- `result_info` (`d1-list-insights-queries.response.200.result_info`; object, optional)
  - `count` (`d1-list-insights-queries.response.200.result_info.count`; integer, optional) — Number of queries in `result`.
    - example: `1`
  - `order_by` (`d1-list-insights-queries.response.200.result_info.order_by`; string, optional) — The usage metric the results are sorted by.
    - one of `"rows_read"`, `"duration"`, `"executions"`
  - `query_window` (`d1-list-insights-queries.response.200.result_info.query_window`; object, optional) — The resolved window, in UTC. `from` is inclusive, `to` is exclusive.
    - `from` (`d1-list-insights-queries.response.200.result_info.query_window.from`; string, optional)
      - format: `date-time` · example: `"2026-10-01T00:00:00.000Z"`
    - `to` (`d1-list-insights-queries.response.200.result_info.query_window.to`; string, optional)
      - format: `date-time` · example: `"2026-10-02T00:00:00.000Z"`

### 4XX

List top D1 queries response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`d1-list-insights-queries.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-list-insights-queries.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-list-insights-queries.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-list-insights-queries.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/insights/methods/queries/index.md
