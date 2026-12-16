---
title: "List D1 Index Recommendations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List D1 Index Recommendations

Path: API Reference › D1 › Insights

`GET /accounts/{account_id}/d1/insights/recommendations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/insights/recommendations`

List index recommendations for the databases in your account, or for the databases in
`database_id`, from highest to lowest estimated impact.

D1 generates recommendations in the background from recent query usage. Each run replaces
the recommendations of the databases it analyzed. Recommendations that are not refreshed
expire after 7 days. Not every database has recommendations.

Recommendations are only generated and returned while `ai_enabled` is true in the account's
D1 Insights settings. When it is false, the response is an empty list. To check or change the
setting, use `GET` or `PUT /accounts/{account_id}/d1/insights/settings`.

Accepted token permissions (at least one required): `D1 Metadata Read`, `AI Search Index Engine`, `D1 Read`, `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-list-insights-recommendations.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `database_id` (`d1-list-insights-recommendations.query.database_id`; array of string, optional) — Only return recommendations for these databases, at most 50. Pass a comma-separated list or repeat the parameter. Defaults to all databases in the account. A database that is not in the account returns no recommendations.
- `limit` (`d1-list-insights-recommendations.query.limit`; integer, optional) — Maximum number of recommendations to return in a page.
  - maximum: `100` · minimum: `1` · default: `20`
- `cursor` (`d1-list-insights-recommendations.query.cursor`; string, optional) — `result_info.next_cursor` from the previous page. Pass the same `database_id` values as that request, or the request will fail.
  - maxLength: `512`

## Code samples

### cf CLI

```cf
cf d1 insights recommendations
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/insights/recommendations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List D1 index recommendations response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "recommendations": {
      "items": [
        {
          "database_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
          "database_name": "orders-prod",
          "generated_at": "2026-11-20T10:32:00.000Z",
          "id": "9f8a7b6c-5d4e-4a21-9234-6f7890abcdef",
          "impacted_queries": [
            {
              "metrics": {},
              "query": "SELECT * FROM OrderDetail WHERE OrderId = ?"
            }
          ],
          "priority": "high",
          "query_window": {
            "from": "2026-11-19T10:00:00.000Z",
            "to": "2026-11-20T10:00:00.000Z"
          },
          "reasoning": "Two query patterns filter OrderDetail by OrderId and scan the whole table.",
          "suggestions": [
            {
              "kind": "index_creation",
              "sql": "CREATE INDEX idx_OrderDetail_OrderId ON OrderDetail(OrderId);"
            }
          ],
          "summary": "Create an index on OrderDetail.OrderId",
          "type": "index_suggestion"
        }
      ]
    }
  },
  "result_info": {
    "next_cursor": "string"
  }
}
```

- `errors` (`d1-list-insights-recommendations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-list-insights-recommendations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-list-insights-recommendations.response.200.errors.message`; string, required)
- `messages` (`d1-list-insights-recommendations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-list-insights-recommendations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-list-insights-recommendations.response.200.messages.message`; string, required)
- `success` (`d1-list-insights-recommendations.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-list-insights-recommendations.response.200.result`; object, required) — The page of recommendations.
  - `recommendations` (`d1-list-insights-recommendations.response.200.result.recommendations`; object, optional) — The recommendations in this page.
    - `items` (`d1-list-insights-recommendations.response.200.result.recommendations.items`; array of object, optional) — Recommendations, from highest to lowest estimated impact. Empty when there are none or `ai_enabled` is false.
      - `database_id` (`d1-list-insights-recommendations.response.200.result.recommendations.items.database_id`; string, required) — D1 database identifier (UUID).
        - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
      - `database_name` (`d1-list-insights-recommendations.response.200.result.recommendations.items.database_name`; string, required) — The current name of the database.
        - example: `"orders-prod"`
      - `generated_at` (`d1-list-insights-recommendations.response.200.result.recommendations.items.generated_at`; string, required) — When D1 generated the recommendation.
        - format: `date-time` · example: `"2026-11-20T10:32:00.000Z"`
      - `id` (`d1-list-insights-recommendations.response.200.result.recommendations.items.id`; string, required) — Recommendation identifier.
        - format: `uuid` · example: `"9f8a7b6c-5d4e-4a21-9234-6f7890abcdef"`
      - `impacted_queries` (`d1-list-insights-recommendations.response.200.result.recommendations.items.impacted_queries`; array of object, required) — The queries the change is expected to speed up, with their usage in `query_window`.
        - `metrics` (`d1-list-insights-recommendations.response.200.result.recommendations.items.impacted_queries.metrics`; object, required)
          - `execution_count` (`d1-list-insights-recommendations.response.200.result.recommendations.items.impacted_queries.metrics.execution_count`; number, required) — Estimated number of times the query ran in `query_window`.
            - example: `320`
          - `p95_query_duration_ms` (`d1-list-insights-recommendations.response.200.result.recommendations.items.impacted_queries.metrics.p95_query_duration_ms`; number, required) — 95th percentile execution time in `query_window`, in milliseconds.
            - example: `42.8`
          - `total_rows_read` (`d1-list-insights-recommendations.response.200.result.recommendations.items.impacted_queries.metrics.total_rows_read`; number, required) — Estimated number of rows the query read in `query_window`.
            - example: `1250000`
          - `total_rows_written` (`d1-list-insights-recommendations.response.200.result.recommendations.items.impacted_queries.metrics.total_rows_written`; number, required) — Estimated number of rows the query wrote in `query_window`.
            - example: `0`
        - `query` (`d1-list-insights-recommendations.response.200.result.recommendations.items.impacted_queries.query`; string, required) — The SQL statement text, as sent to the database.
          - example: `"SELECT * FROM OrderDetail WHERE OrderId = ?"`
      - `priority` (`d1-list-insights-recommendations.response.200.result.recommendations.items.priority`; string, required) — `high` when the impacted queries spend a large amount of time scanning rows they do not return.
        - one of `"high"`, `"low"`
      - `query_window` (`d1-list-insights-recommendations.response.200.result.recommendations.items.query_window`; object, required) — The window of query usage the recommendation is based on, in UTC. `from` is inclusive, `to` is exclusive.
        - `from` (`d1-list-insights-recommendations.response.200.result.recommendations.items.query_window.from`; string, required) — Start of the window (inclusive).
          - format: `date-time` · example: `"2026-11-19T10:00:00.000Z"`
        - `to` (`d1-list-insights-recommendations.response.200.result.recommendations.items.query_window.to`; string, required) — End of the window (exclusive).
          - format: `date-time` · example: `"2026-11-20T10:00:00.000Z"`
      - `reasoning` (`d1-list-insights-recommendations.response.200.result.recommendations.items.reasoning`; string, required) — Why the change is recommended.
        - example: `"Two query patterns filter OrderDetail by OrderId and scan the whole table."`
      - `suggestions` (`d1-list-insights-recommendations.response.200.result.recommendations.items.suggestions`; array of object, required) — The changes to make.
        - `kind` (`d1-list-insights-recommendations.response.200.result.recommendations.items.suggestions.kind`; string, required) — The kind of change. Always `index_creation`.
          - one of `"index_creation"`
        - `sql` (`d1-list-insights-recommendations.response.200.result.recommendations.items.suggestions.sql`; string, required) — The statement to run, for example in a migration. D1 checks that it parses as one `CREATE INDEX` statement. It does not check it against the database schema or run it.
          - example: `"CREATE INDEX idx_OrderDetail_OrderId ON OrderDetail(OrderId);"`
      - `summary` (`d1-list-insights-recommendations.response.200.result.recommendations.items.summary`; string, required) — A short description of the recommended change.
        - example: `"Create an index on OrderDetail.OrderId"`
      - `type` (`d1-list-insights-recommendations.response.200.result.recommendations.items.type`; string, required) — The kind of recommendation.
        - one of `"index_suggestion"`
- `result_info` (`d1-list-insights-recommendations.response.200.result_info`; object, optional) — Pagination information.
  - `next_cursor` (`d1-list-insights-recommendations.response.200.result_info.next_cursor`; string, optional, nullable) — Pass as `cursor` to get the next page. Null on the last page.

### 4XX

List D1 index recommendations response failure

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

- `errors` (`d1-list-insights-recommendations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-list-insights-recommendations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-list-insights-recommendations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-list-insights-recommendations.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/insights/methods/recommendations/index.md
