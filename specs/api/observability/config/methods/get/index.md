---
title: "Get observability config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get observability config

Path: API Reference › Observability › Config

`GET /accounts/{account_id}/observability/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/config`

Get every dataset's observability config.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`observability.config.get.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf o11y config get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/config \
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
                null
              ],
              "tags": {}
            },
            "send_to": [
              {}
            ]
          }
        ],
        "send_to": [
          {
            "type": "cloudflare"
          }
        ]
      }
    ]
  },
  "success": true
}
```

- `errors` (`observability.config.get.response.200.errors`; array of object, required)
  - `message` (`observability.config.get.response.200.errors.message`; string, required)
- `messages` (`observability.config.get.response.200.messages`; array of object, required)
  - `message` (`observability.config.get.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`observability.config.get.response.200.result`; object, required)
  - `datasets` (`observability.config.get.response.200.result.datasets`; array of object, required) — Every configured dataset. Datasets left out are off.
    - `dataset` (`observability.config.get.response.200.result.datasets.dataset`; string, required) — The dataset name, as listed by the datasets endpoint.
      - maxLength: `64` · minLength: `1`
    - `enabled` (`observability.config.get.response.200.result.datasets.enabled`; boolean, required) — Whether the data is collected. Turning it off keeps `send_to` for when it's turned back on.
    - `send_to` (`observability.config.get.response.200.result.datasets.send_to`; array\<one of\>, required) — Where the data goes: Cloudflare, your destinations, or both. Needs at least one place while the data is collected.
      - one of the following:
        - `object`
          - `type` (`observability.config.get.response.200.result.datasets.send_to.1.type`; string, required) — Send the data to Cloudflare.
            - one of `"cloudflare"`
        - `object`
          - `name` (`observability.config.get.response.200.result.datasets.send_to.2.name`; string, required) — The destination's slug. It must use the dataset's destination dataset.
            - maxLength: `256` · minLength: `1`
          - `type` (`observability.config.get.response.200.result.datasets.send_to.2.type`; string, required) — Send a copy to a destination.
            - one of `"destination"`
    - `config` (`observability.config.get.response.200.result.datasets.config`; object, optional) — Dataset-specific config. Each field says which datasets accept it, and the datasets endpoint lists the defaults.
      - `invocation_logs` (`observability.config.get.response.200.result.datasets.config.invocation_logs`; boolean, optional) — workers-logs: whether each invocation gets a log with its request and response details.
      - `redact_query_string` (`observability.config.get.response.200.result.datasets.config.redact_query_string`; boolean, optional) — workers-logs, workers-traces: whether URL query strings are removed before they're stored.
    - `head_sampling_rate` (`observability.config.get.response.200.result.datasets.head_sampling_rate`; number, optional) — Ratio of events kept, from 0 to 1. Defaults to 1.
      - maximum: `1` · minimum: `0`
    - `overrides` (`observability.config.get.response.200.result.datasets.overrides`; array of object, optional) — Settings for matching resources. Fields set here replace the dataset's values, except config, which is merged key by key; the rest are inherited.
      - `match` (`observability.config.get.response.200.result.datasets.overrides.match`; object, required) — Which resources the override applies to. Set exactly one of `resources` or `tags`. An override listing the resource wins, then the first tag override in list order that matches. A dataset can have at most 50 overrides. Producers don't apply tag overrides yet.
        - `resources` (`observability.config.get.response.200.result.datasets.overrides.match.resources`; array of string, optional) — Resources the settings apply to, by name. A dataset's overrides can list at most 50 resources in total.
          - maxLength: `256` · minLength: `1`
        - `tags` (`observability.config.get.response.200.result.datasets.overrides.match.tags`; map of string, optional) — Resource tags the resource must all have, with the same value, such as {"env": "staging"}. 1 to 10 tags. Only for datasets the datasets endpoint lists with `tags`.
      - `config` (`observability.config.get.response.200.result.datasets.overrides.config`; object, optional) — Dataset-specific config. Each field says which datasets accept it, and the datasets endpoint lists the defaults.
        - `invocation_logs` (`observability.config.get.response.200.result.datasets.overrides.config.invocation_logs`; boolean, optional) — workers-logs: whether each invocation gets a log with its request and response details.
        - `redact_query_string` (`observability.config.get.response.200.result.datasets.overrides.config.redact_query_string`; boolean, optional) — workers-logs, workers-traces: whether URL query strings are removed before they're stored.
      - `enabled` (`observability.config.get.response.200.result.datasets.overrides.enabled`; boolean, optional) — Whether these resources' data is collected, instead of the dataset's setting.
      - `head_sampling_rate` (`observability.config.get.response.200.result.datasets.overrides.head_sampling_rate`; number, optional) — Ratio of these resources' events kept, from 0 to 1, instead of the dataset's rate.
        - maximum: `1` · minimum: `0`
      - `send_to` (`observability.config.get.response.200.result.datasets.overrides.send_to`; array\<one of\>, optional) — Where these resources' data goes instead of the dataset's list.
        - one of the following:
          - `object`
            - `type` (`observability.config.get.response.200.result.datasets.overrides.send_to.1.type`; string, required) — Send the data to Cloudflare.
              - one of `"cloudflare"`
          - `object`
            - `name` (`observability.config.get.response.200.result.datasets.overrides.send_to.2.name`; string, required) — The destination's slug. It must use the dataset's destination dataset.
              - maxLength: `256` · minLength: `1`
            - `type` (`observability.config.get.response.200.result.datasets.overrides.send_to.2.type`; string, required) — Send a copy to a destination.
              - one of `"destination"`
- `success` (`observability.config.get.response.200.success`; boolean, required)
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

- `errors` (`observability.config.get.response.401.errors`; array of object, required)
  - `message` (`observability.config.get.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`observability.config.get.response.401.errors.detail`; string, optional)
- `messages` (`observability.config.get.response.401.messages`; array of object, required)
  - `message` (`observability.config.get.response.401.messages.message`; string, required)
- `success` (`observability.config.get.response.401.success`; boolean, required)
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

- `errors` (`observability.config.get.response.403.errors`; array of object, required)
  - `message` (`observability.config.get.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`observability.config.get.response.403.errors.detail`; string, optional)
- `messages` (`observability.config.get.response.403.messages`; array of object, required)
  - `message` (`observability.config.get.response.403.messages.message`; string, required)
- `success` (`observability.config.get.response.403.success`; boolean, required)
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

- `errors` (`observability.config.get.response.500.errors`; array of object, required)
  - `message` (`observability.config.get.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`observability.config.get.response.500.errors.detail`; string, optional)
- `messages` (`observability.config.get.response.500.messages`; array of object, required)
  - `message` (`observability.config.get.response.500.messages.message`; string, required)
- `success` (`observability.config.get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/config/methods/get/index.md
