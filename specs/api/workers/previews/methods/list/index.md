---
title: "List Previews"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Previews

Path: API Reference › Workers › Previews

`GET /accounts/{account_id}/workers/workers/{worker_id}/previews`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}/previews`

List all Previews for a Worker.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers.previews.list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`workers.previews.list.path.worker_id`; string, required) — Identifier for the Worker, which can be ID or name.

## Query parameters

- `page` (`workers.previews.list.query.page`; integer, optional) — Current page.
  - minimum: `1` · default: `1`
- `per_page` (`workers.previews.list.query.per_page`; integer, optional) — Items per-page.
  - maximum: `100` · minimum: `1` · default: `10`
- `order_by` (`workers.previews.list.query.order_by`; string, optional) — Property to sort results by.
  - one of `"deployed_on"`, `"updated_on"`, `"created_on"`, `"slug"`, `"name"` · default: `"deployed_on"`
- `order` (`workers.previews.list.query.order`; string, optional) — Sort direction.
  - one of `"asc"`, `"desc"` · default: `"desc"`
- `slug` (`workers.previews.list.query.slug`; string, optional) — Partial-match filter on preview slug.
- `name` (`workers.previews.list.query.name`; string, optional) — Partial-match filter on preview name.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID/previews \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Previews success.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "created_on": "2019-08-24T14:15:22Z",
      "deployed_on": "2019-08-24T14:15:22Z",
      "id": "63bafce9179948688866bb22268eb1c6",
      "logpush": false,
      "name": "feature/my-branch",
      "observability": {
        "enabled": false,
        "head_sampling_rate": 1,
        "issues": {
          "enabled": false
        },
        "logs": {
          "destinations": [],
          "enabled": false,
          "head_sampling_rate": 1,
          "invocation_logs": true,
          "persist": true
        },
        "redact_query_string": false,
        "traces": {
          "destinations": [],
          "enabled": false,
          "head_sampling_rate": 1,
          "persist": true
        }
      },
      "slug": "feature-my-branch",
      "tags": [
        "my-team",
        "my-preview"
      ],
      "tail_consumers": [],
      "updated_on": "2019-08-24T14:15:22Z",
      "urls": [
        "https://feature-my-branch-my-worker.workers.dev"
      ]
    }
  ]
}
```

- `errors` (`workers.previews.list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers.previews.list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.previews.list.response.200.errors.message`; string, required)
  - `documentation_url` (`workers.previews.list.response.200.errors.documentation_url`; string, optional)
  - `source` (`workers.previews.list.response.200.errors.source`; object, optional)
    - `pointer` (`workers.previews.list.response.200.errors.source.pointer`; string, optional)
- `messages` (`workers.previews.list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers.previews.list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.previews.list.response.200.messages.message`; string, required)
  - `documentation_url` (`workers.previews.list.response.200.messages.documentation_url`; string, optional)
  - `source` (`workers.previews.list.response.200.messages.source`; object, optional)
    - `pointer` (`workers.previews.list.response.200.messages.source.pointer`; string, optional)
- `success` (`workers.previews.list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers.previews.list.response.200.result`; array of object, required)
  - `created_on` (`workers.previews.list.response.200.result.created_on`; string, required) — When the Preview was created.
    - format: `date-time`
  - `id` (`workers.previews.list.response.200.result.id`; string, required) — Immutable ID of the Preview.
    - pattern: `^[0-9a-f]{32}$` · example: `"63bafce9179948688866bb22268eb1c6"`
  - `logpush` (`workers.previews.list.response.200.result.logpush`; boolean, required) — Whether logpush is enabled for the Preview.
    - default: `false`
  - `name` (`workers.previews.list.response.200.result.name`; string, required) — Human-readable name of the Preview.
    - maxLength: `256` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9\-_/.+=]*[a-zA-Z0-9])?$` · example: `"feature/my-branch"`
  - `observability` (`workers.previews.list.response.200.result.observability`; object, required) — Observability settings for the Preview.
    - `enabled` (`workers.previews.list.response.200.result.observability.enabled`; boolean, optional) — Whether observability is enabled for the Preview.
      - default: `false`
    - `head_sampling_rate` (`workers.previews.list.response.200.result.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `issues` (`workers.previews.list.response.200.result.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Preview.
      - `enabled` (`workers.previews.list.response.200.result.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Preview.
        - default: `false`
    - `logs` (`workers.previews.list.response.200.result.observability.logs`; object, optional) — Log settings for the Preview.
      - `destinations` (`workers.previews.list.response.200.result.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - default: `[]`
      - `enabled` (`workers.previews.list.response.200.result.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Preview.
        - default: `false`
      - `head_sampling_rate` (`workers.previews.list.response.200.result.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `invocation_logs` (`workers.previews.list.response.200.result.observability.logs.invocation_logs`; boolean, optional) — Whether invocation logs are enabled for the Preview.
        - default: `true`
      - `persist` (`workers.previews.list.response.200.result.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Preview.
        - default: `true`
    - `redact_query_string` (`workers.previews.list.response.200.result.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false`
    - `traces` (`workers.previews.list.response.200.result.observability.traces`; object, optional) — Trace settings for the Preview.
      - `destinations` (`workers.previews.list.response.200.result.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - default: `[]`
      - `enabled` (`workers.previews.list.response.200.result.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Preview.
        - default: `false`
      - `head_sampling_rate` (`workers.previews.list.response.200.result.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `persist` (`workers.previews.list.response.200.result.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Preview.
        - default: `true`
  - `slug` (`workers.previews.list.response.200.result.slug`; string, required) — Immutable URL-safe identifier for the Preview.
    - example: `"feature-my-branch"`
  - `tags` (`workers.previews.list.response.200.result.tags`; array of string, required) — Tags associated with the Preview.
    - maxLength: `1024` · pattern: `^[^,&]*$` · default: `[]` · example: `["my-team","my-preview"]`
  - `tail_consumers` (`workers.previews.list.response.200.result.tail_consumers`; array of object, required) — Other Workers that should consume logs from the Preview.
    - default: `[]`
    - `name` (`workers.previews.list.response.200.result.tail_consumers.name`; string, required) — Name of the consumer Worker.
      - example: `"my-tail-consumer"`
  - `updated_on` (`workers.previews.list.response.200.result.updated_on`; string, required) — When the Preview was most recently updated.
    - format: `date-time`
  - `urls` (`workers.previews.list.response.200.result.urls`; array of string, required) — Routable URLs for the Preview.
  - `deployed_on` (`workers.previews.list.response.200.result.deployed_on`; string, optional, nullable) — When the Preview's most recent deployment was created. `null` if the Preview has never been deployed.
    - format: `date-time`
- `result_info` (`workers.previews.list.response.200.result_info`; object, optional)
  - `count` (`workers.previews.list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`workers.previews.list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`workers.previews.list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`workers.previews.list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`workers.previews.list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

List Previews failure.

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

- `errors` (`workers.previews.list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers.previews.list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers.previews.list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`workers.previews.list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/previews/methods/list/index.md
