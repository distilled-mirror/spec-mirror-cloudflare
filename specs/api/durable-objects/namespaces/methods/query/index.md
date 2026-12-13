---
title: "Query a Durable Object"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query a Durable Object

Path: API Reference › Durable Objects › Namespaces

`POST /accounts/{account_id}/workers/durable_objects/namespaces/{id}/query/v2`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/durable_objects/namespaces/{id}/query/v2`

Executes one or more SQL queries against a Durable Object.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Workers Scripts Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`durable-objects-namespace-query.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`durable-objects-namespace-query.path.id`; string, required) — ID of the namespace.
  - example: `"5fd1cafff895419c8bcc647fc64ab8f0"`

## Request body

_Required._

Every option has:

- `queries` (`<option>.queries`; array of object, required)
  - `sql` (`<option>.queries.sql`; string, required)
    - minLength: `1`
  - `params` (`<option>.queries.params`; array of workers\_query-param, optional) — Values bound to the `?` placeholders in `sql`, in order.
    - any of the following: `string`, `number`

One of the following, each adding:

- `workers_query-by-id`
  - `durable_object_id` (`workers_query-by-id.durable_object_id`; string, required)
    - minLength: `1`
- `workers_query-by-name`
  - `durable_object_name` (`workers_query-by-name.durable_object_name`; string, required)
    - minLength: `1`
  - `jurisdiction` (`workers_query-by-name.jurisdiction`; string, required)
    - one of `"fedramp"`, `"eu"`, `"none"`

## Example request

```json
{
  "durable_object_id": "string",
  "queries": [
    {
      "params": [
        "string"
      ],
      "sql": "string"
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/durable_objects/namespaces/$ID/query/v2 \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"durable_object_id":"<durable_object_id>","queries":[{"sql":"<sql>"}]}'
```

## Responses

### 200

Query execution response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "error": "string",
    "results": [
      {
        "columns": [
          "string"
        ],
        "meta": {
          "rows_read": 0,
          "rows_written": 0
        },
        "rows": [
          [
            "string"
          ]
        ]
      }
    ]
  }
}
```

- `errors` (`durable-objects-namespace-query.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`durable-objects-namespace-query.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`durable-objects-namespace-query.response.200.errors.message`; string, required)
  - `documentation_url` (`durable-objects-namespace-query.response.200.errors.documentation_url`; string, optional)
  - `source` (`durable-objects-namespace-query.response.200.errors.source`; object, optional)
    - `pointer` (`durable-objects-namespace-query.response.200.errors.source.pointer`; string, optional)
- `messages` (`durable-objects-namespace-query.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`durable-objects-namespace-query.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`durable-objects-namespace-query.response.200.messages.message`; string, required)
  - `documentation_url` (`durable-objects-namespace-query.response.200.messages.documentation_url`; string, optional)
  - `source` (`durable-objects-namespace-query.response.200.messages.source`; object, optional)
    - `pointer` (`durable-objects-namespace-query.response.200.messages.source.pointer`; string, optional)
- `success` (`durable-objects-namespace-query.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`durable-objects-namespace-query.response.200.result`; object, optional)
  - `results` (`durable-objects-namespace-query.response.200.result.results`; array of object, required) — One entry per query, in request order.
    - `columns` (`durable-objects-namespace-query.response.200.result.results.columns`; array of string, required)
    - `meta` (`durable-objects-namespace-query.response.200.result.results.meta`; object, required)
      - `rows_read` (`durable-objects-namespace-query.response.200.result.results.meta.rows_read`; number, optional)
      - `rows_written` (`durable-objects-namespace-query.response.200.result.results.meta.rows_written`; number, optional)
    - `rows` (`durable-objects-namespace-query.response.200.result.results.rows`; array of array\<any of\>, required) — Each row lists its values in column order.
  - `error` (`durable-objects-namespace-query.response.200.result.error`; string, optional) — The error that stopped the queries. Omitted when every query succeeds.

### 4XX

Query execution failure.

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

- `errors` (`durable-objects-namespace-query.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`durable-objects-namespace-query.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`durable-objects-namespace-query.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`durable-objects-namespace-query.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/durable-objects/namespaces/methods/query/index.md
