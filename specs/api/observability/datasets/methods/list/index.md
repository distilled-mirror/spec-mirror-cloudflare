---
title: "List configurable datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List configurable datasets

Path: API Reference › Observability › Datasets

`GET /accounts/{account_id}/observability/datasets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/datasets`

List the datasets an account can configure, with each dataset's config defaults.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`observability.datasets.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf o11y datasets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/datasets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "Successful request"
    }
  ],
  "result": {
    "datasets": [
      {
        "config_defaults": {
          "invocation_logs": true,
          "redact_query_string": true
        },
        "description": "string",
        "destination_dataset": "opentelemetry-logs",
        "name": "string",
        "tags": {
          "resource_type": "r2_bucket"
        }
      }
    ]
  },
  "success": true
}
```

- `errors` (`observability.datasets.list.response.200.errors`; array of object, required)
  - `message` (`observability.datasets.list.response.200.errors.message`; string, required)
- `messages` (`observability.datasets.list.response.200.messages`; array of object, required)
  - `message` (`observability.datasets.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`observability.datasets.list.response.200.result`; object, required)
  - `datasets` (`observability.datasets.list.response.200.result.datasets`; array of object, required) — Every dataset the account can configure.
    - `config_defaults` (`observability.datasets.list.response.200.result.datasets.config_defaults`; object, required) — Config producers use when nothing is set.
      - `invocation_logs` (`observability.datasets.list.response.200.result.datasets.config_defaults.invocation_logs`; boolean, optional) — workers-logs: whether each invocation gets a log with its request and response details.
      - `redact_query_string` (`observability.datasets.list.response.200.result.datasets.config_defaults.redact_query_string`; boolean, optional) — workers-logs, workers-traces: whether URL query strings are removed before they're stored.
    - `description` (`observability.datasets.list.response.200.result.datasets.description`; string, required) — What data the dataset holds.
    - `destination_dataset` (`observability.datasets.list.response.200.result.datasets.destination_dataset`; string, required, nullable) — Destinations must use this dataset to receive a copy. Null means the dataset can't be exported.
      - one of `"opentelemetry-logs"`, `"opentelemetry-traces"`, `null`
    - `name` (`observability.datasets.list.response.200.result.datasets.name`; string, required) — The dataset name to use in config routes.
    - `tags` (`observability.datasets.list.response.200.result.datasets.tags`; object, optional) — Set when overrides can match the dataset's resources by their tags.
      - `resource_type` (`observability.datasets.list.response.200.result.datasets.tags.resource_type`; string, required) — The Resource Tagging resource type the dataset's resources are tagged as.
        - one of `"r2_bucket"`
- `success` (`observability.datasets.list.response.200.success`; boolean, required)
  - one of `true`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Unauthorized"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`observability.datasets.list.response.401.errors`; array of object, required)
  - `message` (`observability.datasets.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`observability.datasets.list.response.401.errors.detail`; string, optional)
- `messages` (`observability.datasets.list.response.401.messages`; array of object, required)
  - `message` (`observability.datasets.list.response.401.messages.message`; string, required)
- `success` (`observability.datasets.list.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Forbidden"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`observability.datasets.list.response.403.errors`; array of object, required)
  - `message` (`observability.datasets.list.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`observability.datasets.list.response.403.errors.detail`; string, optional)
- `messages` (`observability.datasets.list.response.403.messages`; array of object, required)
  - `message` (`observability.datasets.list.response.403.messages.message`; string, required)
- `success` (`observability.datasets.list.response.403.success`; boolean, required)
  - one of `false`

### 500

Internal error

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Internal error"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`observability.datasets.list.response.500.errors`; array of object, required)
  - `message` (`observability.datasets.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`observability.datasets.list.response.500.errors.detail`; string, optional)
- `messages` (`observability.datasets.list.response.500.messages`; array of object, required)
  - `message` (`observability.datasets.list.response.500.messages.message`; string, required)
- `success` (`observability.datasets.list.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/datasets/methods/list/index.md
