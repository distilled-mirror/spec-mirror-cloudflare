---
title: "List D1 Databases by Usage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List D1 Databases by Usage

Path: API Reference › D1 › Insights

`GET /accounts/{account_id}/d1/insights/databases`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/insights/databases`

List the databases in your account with the highest usage in a time window, sorted by `order_by`
from highest to lowest.

Totals are computed from the same data as D1 billing and the GraphQL Analytics API. They include
every batch in the window: queries, imports and exports, successful and failed. Totals from other
insights endpoints that read per-statement data can be lower than these numbers.

Deleted databases are included if they had usage in the window. Databases with no usage in the
window are not included.

Usage is available a few minutes after a batch completes.

For more complex filtering, or other metrics, groupings or time windows, run your own SQL on the
`events.d1Queries` dataset with `cf sql query`. For examples, see https://developers.cloudflare.com/d1/observability/find-expensive-queries/

Accepted token permissions (at least one required): `D1 Metadata Read`, `AI Search Index Engine`, `D1 Read`, `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-list-insights-databases.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `order_by` (`d1-list-insights-databases.query.order_by`; string, optional) — The usage metric to sort by, from highest to lowest.
  - one of `"rows_read"`, `"rows_written"`, `"queries"` · default: `"rows_read"`
- `database_name` (`d1-list-insights-databases.query.database_name`; string, optional) — Only count usage from databases whose name contains this value, case-insensitive. Usage recorded before 2026-10-30 has no database name and is not matched.
  - maxLength: `255`
- `exact` (`d1-list-insights-databases.query.exact`; boolean, optional) — If true, `database_name` must match the full database name, case-sensitive.
  - default: `false`
- `since` (`d1-list-insights-databases.query.since`; string, optional) — Start of the window (inclusive), in RFC 3339 format. Defaults to 24 hours before `until`. Must be before `until`, and at most 90 days ago. The window from `since` to `until` must be at most 31 days.
  - format: `date-time` · example: `"2026-10-01T00:00:00Z"`
- `until` (`d1-list-insights-databases.query.until`; string, optional) — End of the window (exclusive), in RFC 3339 format. Defaults to the current time.
  - format: `date-time` · example: `"2026-10-02T00:00:00Z"`
- `limit` (`d1-list-insights-databases.query.limit`; integer, optional) — Maximum number of databases to return. Results are not paginated, so only the top `limit` databases are returned.
  - maximum: `1000` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf d1 insights databases
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/insights/databases \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List D1 databases by usage response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "database_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "database_name": "my-database",
      "queries": 3000,
      "rows_read": 1500000,
      "rows_written": 20000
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

- `errors` (`d1-list-insights-databases.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-list-insights-databases.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-list-insights-databases.response.200.errors.message`; string, required)
- `messages` (`d1-list-insights-databases.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-list-insights-databases.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-list-insights-databases.response.200.messages.message`; string, required)
- `success` (`d1-list-insights-databases.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-list-insights-databases.response.200.result`; array of object, required)
  - `database_id` (`d1-list-insights-databases.response.200.result.database_id`; string, optional) — D1 database identifier (UUID).
    - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
  - `database_name` (`d1-list-insights-databases.response.200.result.database_name`; string, optional, nullable) — The database name recorded with its usage in the window. Null when no usage in the window recorded a name, for example usage before 2026-10-30.
    - example: `"my-database"`
  - `queries` (`d1-list-insights-databases.response.200.result.queries`; integer, optional) — Number of queries (read and write) in the window.
    - example: `3000`
  - `rows_read` (`d1-list-insights-databases.response.200.result.rows_read`; integer, optional) — Number of rows read in the window.
    - example: `1500000`
  - `rows_written` (`d1-list-insights-databases.response.200.result.rows_written`; integer, optional) — Number of rows written in the window.
    - example: `20000`
- `result_info` (`d1-list-insights-databases.response.200.result_info`; object, optional)
  - `count` (`d1-list-insights-databases.response.200.result_info.count`; integer, optional) — Number of databases in `result`.
    - example: `1`
  - `order_by` (`d1-list-insights-databases.response.200.result_info.order_by`; string, optional) — The usage metric the results are sorted by.
    - one of `"rows_read"`, `"rows_written"`, `"queries"`
  - `query_window` (`d1-list-insights-databases.response.200.result_info.query_window`; object, optional) — The resolved window, in UTC. `from` is inclusive, `to` is exclusive.
    - `from` (`d1-list-insights-databases.response.200.result_info.query_window.from`; string, optional)
      - format: `date-time` · example: `"2026-10-01T00:00:00.000Z"`
    - `to` (`d1-list-insights-databases.response.200.result_info.query_window.to`; string, optional)
      - format: `date-time` · example: `"2026-10-02T00:00:00.000Z"`

### 4XX

List D1 databases by usage response failure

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

- `errors` (`d1-list-insights-databases.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-list-insights-databases.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-list-insights-databases.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-list-insights-databases.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/insights/methods/databases/index.md
