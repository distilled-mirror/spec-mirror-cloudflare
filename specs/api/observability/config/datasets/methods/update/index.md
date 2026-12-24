---
title: "Replace dataset observability config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace dataset observability config

Path: API Reference › Observability › Config › Datasets

`PUT /accounts/{account_id}/observability/config/datasets/{dataset}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/config/datasets/{dataset}`

Create or replace one dataset's observability config.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`observability.config.datasets.update.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dataset` (`observability.config.datasets.update.path.dataset`; string, required) — The dataset name, as listed by the datasets endpoint.
  - maxLength: `64` · minLength: `1`

## Request body

_Required._

- `enabled` (`observability.config.datasets.update.enabled`; boolean, required) — Whether the data is collected. Turning it off keeps `send_to` for when it's turned back on.
- `send_to` (`observability.config.datasets.update.send_to`; array\<one of\>, required) — Where the data goes: Cloudflare, your destinations, or both. Needs at least one place while the data is collected.
  - one of the following:
    - `object`
      - `type` (`observability.config.datasets.update.send_to.1.type`; string, required) — Send the data to Cloudflare.
        - one of `"cloudflare"`
    - `object`
      - `name` (`observability.config.datasets.update.send_to.2.name`; string, required) — The destination's slug. It must use the dataset's destination dataset.
        - maxLength: `256` · minLength: `1`
      - `type` (`observability.config.datasets.update.send_to.2.type`; string, required) — Send a copy to a destination.
        - one of `"destination"`
- `config` (`observability.config.datasets.update.config`; object, optional) — Dataset-specific config. Each field says which datasets accept it, and the datasets endpoint lists the defaults.
  - `invocation_logs` (`observability.config.datasets.update.config.invocation_logs`; boolean, optional) — workers-logs: whether each invocation gets a log with its request and response details.
  - `redact_query_string` (`observability.config.datasets.update.config.redact_query_string`; boolean, optional) — workers-logs, workers-traces: whether URL query strings are removed before they're stored.
- `head_sampling_rate` (`observability.config.datasets.update.head_sampling_rate`; number, optional) — Ratio of events kept, from 0 to 1. Defaults to 1.
  - maximum: `1` · minimum: `0`
- `overrides` (`observability.config.datasets.update.overrides`; array of object, optional) — Settings for matching resources. Fields set here replace the dataset's values, except config, which is merged key by key; the rest are inherited.
  - `match` (`observability.config.datasets.update.overrides.match`; object, required) — Which resources the override applies to. Set exactly one of `resources` or `tags`. An override listing the resource wins, then the first tag override in list order that matches. A dataset can have at most 50 overrides. Producers don't apply tag overrides yet.
    - `resources` (`observability.config.datasets.update.overrides.match.resources`; array of string, optional) — Resources the settings apply to, by name. A dataset's overrides can list at most 50 resources in total.
      - maxLength: `256` · minLength: `1`
    - `tags` (`observability.config.datasets.update.overrides.match.tags`; map of string, optional) — Resource tags the resource must all have, with the same value, such as {"env": "staging"}. 1 to 10 tags. Only for datasets the datasets endpoint lists with `tags`.
  - `config` (`observability.config.datasets.update.overrides.config`; object, optional) — Dataset-specific config. Each field says which datasets accept it, and the datasets endpoint lists the defaults.
    - `invocation_logs` (`observability.config.datasets.update.overrides.config.invocation_logs`; boolean, optional) — workers-logs: whether each invocation gets a log with its request and response details.
    - `redact_query_string` (`observability.config.datasets.update.overrides.config.redact_query_string`; boolean, optional) — workers-logs, workers-traces: whether URL query strings are removed before they're stored.
  - `enabled` (`observability.config.datasets.update.overrides.enabled`; boolean, optional) — Whether these resources' data is collected, instead of the dataset's setting.
  - `head_sampling_rate` (`observability.config.datasets.update.overrides.head_sampling_rate`; number, optional) — Ratio of these resources' events kept, from 0 to 1, instead of the dataset's rate.
    - maximum: `1` · minimum: `0`
  - `send_to` (`observability.config.datasets.update.overrides.send_to`; array\<one of\>, optional) — Where these resources' data goes instead of the dataset's list.
    - one of the following:
      - `object`
        - `type` (`observability.config.datasets.update.overrides.send_to.1.type`; string, required) — Send the data to Cloudflare.
          - one of `"cloudflare"`
      - `object`
        - `name` (`observability.config.datasets.update.overrides.send_to.2.name`; string, required) — The destination's slug. It must use the dataset's destination dataset.
          - maxLength: `256` · minLength: `1`
        - `type` (`observability.config.datasets.update.overrides.send_to.2.type`; string, required) — Send a copy to a destination.
          - one of `"destination"`

## Example request

```json
{
  "config": {
    "invocation_logs": true,
    "redact_query_string": true
  },
  "enabled": true,
  "head_sampling_rate": 1,
  "overrides": [
    {
      "config": {
        "invocation_logs": true,
        "redact_query_string": true
      },
      "enabled": true,
      "head_sampling_rate": 1,
      "match": {
        "resources": [
          "string"
        ],
        "tags": {
          "property1": "string",
          "property2": "string"
        }
      },
      "send_to": [
        {
          "type": "cloudflare"
        }
      ]
    }
  ],
  "send_to": [
    {
      "type": "cloudflare"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf o11y config datasets update <dataset> \
    --enabled \
    --send-to <send-to>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/config/datasets/$DATASET \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"send_to":[{"type":"cloudflare"}]}'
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
    "config": {
      "invocation_logs": true,
      "redact_query_string": true
    },
    "dataset": "string",
    "enabled": true,
    "head_sampling_rate": 1,
    "overrides": [
      {
        "config": {
          "invocation_logs": true,
          "redact_query_string": true
        },
        "enabled": true,
        "head_sampling_rate": 1,
        "match": {
          "resources": [
            "string"
          ],
          "tags": {
            "property1": "string",
            "property2": "string"
          }
        },
        "send_to": [
          {
            "type": "cloudflare"
          }
        ]
      }
    ],
    "send_to": [
      {
        "type": "cloudflare"
      }
    ]
  },
  "success": true
}
```

- `errors` (`observability.config.datasets.update.response.200.errors`; array of object, required)
  - `message` (`observability.config.datasets.update.response.200.errors.message`; string, required)
- `messages` (`observability.config.datasets.update.response.200.messages`; array of object, required)
  - `message` (`observability.config.datasets.update.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`observability.config.datasets.update.response.200.result`; object, required)
  - `dataset` (`observability.config.datasets.update.response.200.result.dataset`; string, required) — The dataset name, as listed by the datasets endpoint.
    - maxLength: `64` · minLength: `1`
  - `enabled` (`observability.config.datasets.update.response.200.result.enabled`; boolean, required) — Whether the data is collected. Turning it off keeps `send_to` for when it's turned back on.
  - `send_to` (`observability.config.datasets.update.response.200.result.send_to`; array\<one of\>, required) — Where the data goes: Cloudflare, your destinations, or both. Needs at least one place while the data is collected.
    - one of the following:
      - `object`
        - `type` (`observability.config.datasets.update.response.200.result.send_to.1.type`; string, required) — Send the data to Cloudflare.
          - one of `"cloudflare"`
      - `object`
        - `name` (`observability.config.datasets.update.response.200.result.send_to.2.name`; string, required) — The destination's slug. It must use the dataset's destination dataset.
          - maxLength: `256` · minLength: `1`
        - `type` (`observability.config.datasets.update.response.200.result.send_to.2.type`; string, required) — Send a copy to a destination.
          - one of `"destination"`
  - `config` (`observability.config.datasets.update.response.200.result.config`; object, optional) — Dataset-specific config. Each field says which datasets accept it, and the datasets endpoint lists the defaults.
    - `invocation_logs` (`observability.config.datasets.update.response.200.result.config.invocation_logs`; boolean, optional) — workers-logs: whether each invocation gets a log with its request and response details.
    - `redact_query_string` (`observability.config.datasets.update.response.200.result.config.redact_query_string`; boolean, optional) — workers-logs, workers-traces: whether URL query strings are removed before they're stored.
  - `head_sampling_rate` (`observability.config.datasets.update.response.200.result.head_sampling_rate`; number, optional) — Ratio of events kept, from 0 to 1. Defaults to 1.
    - maximum: `1` · minimum: `0`
  - `overrides` (`observability.config.datasets.update.response.200.result.overrides`; array of object, optional) — Settings for matching resources. Fields set here replace the dataset's values, except config, which is merged key by key; the rest are inherited.
    - `match` (`observability.config.datasets.update.response.200.result.overrides.match`; object, required) — Which resources the override applies to. Set exactly one of `resources` or `tags`. An override listing the resource wins, then the first tag override in list order that matches. A dataset can have at most 50 overrides. Producers don't apply tag overrides yet.
      - `resources` (`observability.config.datasets.update.response.200.result.overrides.match.resources`; array of string, optional) — Resources the settings apply to, by name. A dataset's overrides can list at most 50 resources in total.
        - maxLength: `256` · minLength: `1`
      - `tags` (`observability.config.datasets.update.response.200.result.overrides.match.tags`; map of string, optional) — Resource tags the resource must all have, with the same value, such as {"env": "staging"}. 1 to 10 tags. Only for datasets the datasets endpoint lists with `tags`.
    - `config` (`observability.config.datasets.update.response.200.result.overrides.config`; object, optional) — Dataset-specific config. Each field says which datasets accept it, and the datasets endpoint lists the defaults.
      - `invocation_logs` (`observability.config.datasets.update.response.200.result.overrides.config.invocation_logs`; boolean, optional) — workers-logs: whether each invocation gets a log with its request and response details.
      - `redact_query_string` (`observability.config.datasets.update.response.200.result.overrides.config.redact_query_string`; boolean, optional) — workers-logs, workers-traces: whether URL query strings are removed before they're stored.
    - `enabled` (`observability.config.datasets.update.response.200.result.overrides.enabled`; boolean, optional) — Whether these resources' data is collected, instead of the dataset's setting.
    - `head_sampling_rate` (`observability.config.datasets.update.response.200.result.overrides.head_sampling_rate`; number, optional) — Ratio of these resources' events kept, from 0 to 1, instead of the dataset's rate.
      - maximum: `1` · minimum: `0`
    - `send_to` (`observability.config.datasets.update.response.200.result.overrides.send_to`; array\<one of\>, optional) — Where these resources' data goes instead of the dataset's list.
      - one of the following:
        - `object`
          - `type` (`observability.config.datasets.update.response.200.result.overrides.send_to.1.type`; string, required) — Send the data to Cloudflare.
            - one of `"cloudflare"`
        - `object`
          - `name` (`observability.config.datasets.update.response.200.result.overrides.send_to.2.name`; string, required) — The destination's slug. It must use the dataset's destination dataset.
            - maxLength: `256` · minLength: `1`
          - `type` (`observability.config.datasets.update.response.200.result.overrides.send_to.2.type`; string, required) — Send a copy to a destination.
            - one of `"destination"`
- `success` (`observability.config.datasets.update.response.200.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Bad Request"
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

- `errors` (`observability.config.datasets.update.response.400.errors`; array of object, required)
  - `message` (`observability.config.datasets.update.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`observability.config.datasets.update.response.400.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.update.response.400.messages`; array of object, required)
  - `message` (`observability.config.datasets.update.response.400.messages.message`; string, required)
- `success` (`observability.config.datasets.update.response.400.success`; boolean, required)
  - one of `false`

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

- `errors` (`observability.config.datasets.update.response.401.errors`; array of object, required)
  - `message` (`observability.config.datasets.update.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`observability.config.datasets.update.response.401.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.update.response.401.messages`; array of object, required)
  - `message` (`observability.config.datasets.update.response.401.messages.message`; string, required)
- `success` (`observability.config.datasets.update.response.401.success`; boolean, required)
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

- `errors` (`observability.config.datasets.update.response.403.errors`; array of object, required)
  - `message` (`observability.config.datasets.update.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`observability.config.datasets.update.response.403.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.update.response.403.messages`; array of object, required)
  - `message` (`observability.config.datasets.update.response.403.messages.message`; string, required)
- `success` (`observability.config.datasets.update.response.403.success`; boolean, required)
  - one of `false`

### 404

Not found

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Not found"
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

- `errors` (`observability.config.datasets.update.response.404.errors`; array of object, required)
  - `message` (`observability.config.datasets.update.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`observability.config.datasets.update.response.404.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.update.response.404.messages`; array of object, required)
  - `message` (`observability.config.datasets.update.response.404.messages.message`; string, required)
- `success` (`observability.config.datasets.update.response.404.success`; boolean, required)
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

- `errors` (`observability.config.datasets.update.response.500.errors`; array of object, required)
  - `message` (`observability.config.datasets.update.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`observability.config.datasets.update.response.500.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.update.response.500.messages`; array of object, required)
  - `message` (`observability.config.datasets.update.response.500.messages.message`; string, required)
- `success` (`observability.config.datasets.update.response.500.success`; boolean, required)
  - one of `false`

### 503

Service unavailable

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Service unavailable"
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

- `errors` (`observability.config.datasets.update.response.503.errors`; array of object, required)
  - `message` (`observability.config.datasets.update.response.503.errors.message`; string, required)
    - one of `"Service unavailable"`
  - `detail` (`observability.config.datasets.update.response.503.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.update.response.503.messages`; array of object, required)
  - `message` (`observability.config.datasets.update.response.503.messages.message`; string, required)
- `success` (`observability.config.datasets.update.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/config/datasets/methods/update/index.md
