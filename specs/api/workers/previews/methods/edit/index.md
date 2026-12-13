---
title: "Edit Preview"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit Preview

Path: API Reference › Workers › Previews

`PATCH /accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}`

Perform a partial update on a Preview, where omitted properties are left unchanged.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Individual Workers Editor`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers.previews.edit.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`workers.previews.edit.path.worker_id`; string, required) — Identifier for the Worker, which can be ID or name.
- `preview_id` (`workers.previews.edit.path.preview_id`; string, required) — Identifier for the Preview, which can be ID, slug, or URL-encoded name.

## Request body (application/json)

_Required._

Preview partial update parameters.

- `logpush` (`workers.previews.edit.logpush`; boolean, required) — Whether logpush is enabled for the Preview.
  - default: `false`
- `name` (`workers.previews.edit.name`; string, required) — Human-readable name of the Preview.
  - maxLength: `256` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9\-_/.+=]*[a-zA-Z0-9])?$` · example: `"feature/my-branch"`
- `observability` (`workers.previews.edit.observability`; object, required) — Observability settings for the Preview.
  - `enabled` (`workers.previews.edit.observability.enabled`; boolean, optional) — Whether observability is enabled for the Preview.
    - default: `false`
  - `head_sampling_rate` (`workers.previews.edit.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
    - default: `1` · example: `1`
  - `issues` (`workers.previews.edit.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Preview.
    - `enabled` (`workers.previews.edit.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Preview.
      - default: `false`
  - `logs` (`workers.previews.edit.observability.logs`; object, optional) — Log settings for the Preview.
    - `destinations` (`workers.previews.edit.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
      - default: `[]`
    - `enabled` (`workers.previews.edit.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Preview.
      - default: `false`
    - `head_sampling_rate` (`workers.previews.edit.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `invocation_logs` (`workers.previews.edit.observability.logs.invocation_logs`; boolean, optional) — Whether invocation logs are enabled for the Preview.
      - default: `true`
    - `persist` (`workers.previews.edit.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Preview.
      - default: `true`
  - `redact_query_string` (`workers.previews.edit.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
    - default: `false`
  - `traces` (`workers.previews.edit.observability.traces`; object, optional) — Trace settings for the Preview.
    - `destinations` (`workers.previews.edit.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
      - default: `[]`
    - `enabled` (`workers.previews.edit.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Preview.
      - default: `false`
    - `head_sampling_rate` (`workers.previews.edit.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `persist` (`workers.previews.edit.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Preview.
      - default: `true`
- `tags` (`workers.previews.edit.tags`; array of string, required) — Tags associated with the Preview.
  - maxLength: `1024` · pattern: `^[^,&]*$` · default: `[]` · example: `["my-team","my-preview"]`
- `tail_consumers` (`workers.previews.edit.tail_consumers`; array of object, required) — Other Workers that should consume logs from the Preview.
  - default: `[]`
  - `name` (`workers.previews.edit.tail_consumers.name`; string, required) — Name of the consumer Worker.
    - example: `"my-tail-consumer"`

## Example request

```json
{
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
  "tags": [
    "my-team",
    "my-preview"
  ],
  "tail_consumers": []
}
```

## Request body (application/merge-patch+json)

- `logpush` (`workers.previews.edit.application-merge-patch-json.logpush`; boolean, required) — Whether logpush is enabled for the Preview.
  - default: `false`
- `name` (`workers.previews.edit.application-merge-patch-json.name`; string, required) — Human-readable name of the Preview.
  - maxLength: `256` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9\-_/.+=]*[a-zA-Z0-9])?$` · example: `"feature/my-branch"`
- `observability` (`workers.previews.edit.application-merge-patch-json.observability`; object, required) — Observability settings for the Preview.
  - `enabled` (`workers.previews.edit.application-merge-patch-json.observability.enabled`; boolean, optional) — Whether observability is enabled for the Preview.
    - default: `false`
  - `head_sampling_rate` (`workers.previews.edit.application-merge-patch-json.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
    - default: `1` · example: `1`
  - `issues` (`workers.previews.edit.application-merge-patch-json.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Preview.
    - `enabled` (`workers.previews.edit.application-merge-patch-json.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Preview.
      - default: `false`
  - `logs` (`workers.previews.edit.application-merge-patch-json.observability.logs`; object, optional) — Log settings for the Preview.
    - `destinations` (`workers.previews.edit.application-merge-patch-json.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
      - default: `[]`
    - `enabled` (`workers.previews.edit.application-merge-patch-json.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Preview.
      - default: `false`
    - `head_sampling_rate` (`workers.previews.edit.application-merge-patch-json.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `invocation_logs` (`workers.previews.edit.application-merge-patch-json.observability.logs.invocation_logs`; boolean, optional) — Whether invocation logs are enabled for the Preview.
      - default: `true`
    - `persist` (`workers.previews.edit.application-merge-patch-json.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Preview.
      - default: `true`
  - `redact_query_string` (`workers.previews.edit.application-merge-patch-json.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
    - default: `false`
  - `traces` (`workers.previews.edit.application-merge-patch-json.observability.traces`; object, optional) — Trace settings for the Preview.
    - `destinations` (`workers.previews.edit.application-merge-patch-json.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
      - default: `[]`
    - `enabled` (`workers.previews.edit.application-merge-patch-json.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Preview.
      - default: `false`
    - `head_sampling_rate` (`workers.previews.edit.application-merge-patch-json.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `persist` (`workers.previews.edit.application-merge-patch-json.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Preview.
      - default: `true`
- `tags` (`workers.previews.edit.application-merge-patch-json.tags`; array of string, required) — Tags associated with the Preview.
  - maxLength: `1024` · pattern: `^[^,&]*$` · default: `[]` · example: `["my-team","my-preview"]`
- `tail_consumers` (`workers.previews.edit.application-merge-patch-json.tail_consumers`; array of object, required) — Other Workers that should consume logs from the Preview.
  - default: `[]`
  - `name` (`workers.previews.edit.application-merge-patch-json.tail_consumers.name`; string, required) — Name of the consumer Worker.
    - example: `"my-tail-consumer"`

### Example

```json
{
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
  "tags": [
    "my-team",
    "my-preview"
  ],
  "tail_consumers": []
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID/previews/$PREVIEW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"created_on":"<created_on>","id":"63bafce9179948688866bb22268eb1c6","logpush":false,"name":"feature/my-branch","observability":{},"slug":"feature-my-branch","tags":["my-team","my-preview"],"tail_consumers":[{"name":"my-tail-consumer"}],"updated_on":"<updated_on>","urls":["https://feature-my-branch-my-worker.workers.dev"]}'
```

## Responses

### 200

Edit Preview success.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`workers.previews.edit.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers.previews.edit.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.previews.edit.response.200.errors.message`; string, required)
  - `documentation_url` (`workers.previews.edit.response.200.errors.documentation_url`; string, optional)
  - `source` (`workers.previews.edit.response.200.errors.source`; object, optional)
    - `pointer` (`workers.previews.edit.response.200.errors.source.pointer`; string, optional)
- `messages` (`workers.previews.edit.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers.previews.edit.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.previews.edit.response.200.messages.message`; string, required)
  - `documentation_url` (`workers.previews.edit.response.200.messages.documentation_url`; string, optional)
  - `source` (`workers.previews.edit.response.200.messages.source`; object, optional)
    - `pointer` (`workers.previews.edit.response.200.messages.source.pointer`; string, optional)
- `success` (`workers.previews.edit.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers.previews.edit.response.200.result`; object, required)
  - `created_on` (`workers.previews.edit.response.200.result.created_on`; string, required) — When the Preview was created.
    - format: `date-time`
  - `id` (`workers.previews.edit.response.200.result.id`; string, required) — Immutable ID of the Preview.
    - pattern: `^[0-9a-f]{32}$` · example: `"63bafce9179948688866bb22268eb1c6"`
  - `logpush` (`workers.previews.edit.response.200.result.logpush`; boolean, required) — Whether logpush is enabled for the Preview.
    - default: `false`
  - `name` (`workers.previews.edit.response.200.result.name`; string, required) — Human-readable name of the Preview.
    - maxLength: `256` · pattern: `^[a-zA-Z0-9]([a-zA-Z0-9\-_/.+=]*[a-zA-Z0-9])?$` · example: `"feature/my-branch"`
  - `observability` (`workers.previews.edit.response.200.result.observability`; object, required) — Observability settings for the Preview.
    - `enabled` (`workers.previews.edit.response.200.result.observability.enabled`; boolean, optional) — Whether observability is enabled for the Preview.
      - default: `false`
    - `head_sampling_rate` (`workers.previews.edit.response.200.result.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `issues` (`workers.previews.edit.response.200.result.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Preview.
      - `enabled` (`workers.previews.edit.response.200.result.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Preview.
        - default: `false`
    - `logs` (`workers.previews.edit.response.200.result.observability.logs`; object, optional) — Log settings for the Preview.
      - `destinations` (`workers.previews.edit.response.200.result.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - default: `[]`
      - `enabled` (`workers.previews.edit.response.200.result.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Preview.
        - default: `false`
      - `head_sampling_rate` (`workers.previews.edit.response.200.result.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `invocation_logs` (`workers.previews.edit.response.200.result.observability.logs.invocation_logs`; boolean, optional) — Whether invocation logs are enabled for the Preview.
        - default: `true`
      - `persist` (`workers.previews.edit.response.200.result.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Preview.
        - default: `true`
    - `redact_query_string` (`workers.previews.edit.response.200.result.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false`
    - `traces` (`workers.previews.edit.response.200.result.observability.traces`; object, optional) — Trace settings for the Preview.
      - `destinations` (`workers.previews.edit.response.200.result.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - default: `[]`
      - `enabled` (`workers.previews.edit.response.200.result.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Preview.
        - default: `false`
      - `head_sampling_rate` (`workers.previews.edit.response.200.result.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `persist` (`workers.previews.edit.response.200.result.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Preview.
        - default: `true`
  - `slug` (`workers.previews.edit.response.200.result.slug`; string, required) — Immutable URL-safe identifier for the Preview.
    - example: `"feature-my-branch"`
  - `tags` (`workers.previews.edit.response.200.result.tags`; array of string, required) — Tags associated with the Preview.
    - maxLength: `1024` · pattern: `^[^,&]*$` · default: `[]` · example: `["my-team","my-preview"]`
  - `tail_consumers` (`workers.previews.edit.response.200.result.tail_consumers`; array of object, required) — Other Workers that should consume logs from the Preview.
    - default: `[]`
    - `name` (`workers.previews.edit.response.200.result.tail_consumers.name`; string, required) — Name of the consumer Worker.
      - example: `"my-tail-consumer"`
  - `updated_on` (`workers.previews.edit.response.200.result.updated_on`; string, required) — When the Preview was most recently updated.
    - format: `date-time`
  - `urls` (`workers.previews.edit.response.200.result.urls`; array of string, required) — Routable URLs for the Preview.
  - `deployed_on` (`workers.previews.edit.response.200.result.deployed_on`; string, optional, nullable) — When the Preview's most recent deployment was created. `null` if the Preview has never been deployed.
    - format: `date-time`

### 4XX

Edit Preview failure.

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

- `errors` (`workers.previews.edit.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers.previews.edit.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers.previews.edit.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`workers.previews.edit.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/previews/methods/edit/index.md
