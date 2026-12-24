---
title: "Get effective observability config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get effective observability config

Path: API Reference › Observability › Config › Effective

`GET /accounts/{account_id}/observability/config/effective`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/config/effective`

Resolve the config that applies to one resource, with where each value came from.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`observability.config.effective.get.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `dataset` (`observability.config.effective.get.query.dataset`; string, required) — The dataset name, as listed by the datasets endpoint.
  - maxLength: `64` · minLength: `1`
- `resource` (`observability.config.effective.get.query.resource`; string, required) — The resource name, such as a bucket, gateway or Worker name.
  - maxLength: `256` · minLength: `1`
- `tag` (`observability.config.effective.get.query.tag`; any of, optional) — The resource's tags as "key:value", repeated for each tag, up to 10. Without them, tag overrides don't match.
  - any of the following: `string`, `array<string>`

## Code samples

### cf CLI

```cf
cf o11y config effective get \
    --dataset <dataset> \
    --resource <resource>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/config/effective \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "dataset=$DATASET" \
    --url-query "resource=$RESOURCE"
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
      "source": "string",
      "value": {
        "invocation_logs": true,
        "redact_query_string": true
      }
    },
    "dataset": "string",
    "enabled": {
      "source": "string",
      "value": true
    },
    "head_sampling_rate": {
      "source": "string",
      "value": 0
    },
    "resource": "string",
    "send_to": {
      "source": "string",
      "value": [
        {
          "type": "cloudflare"
        }
      ]
    }
  },
  "success": true
}
```

- `errors` (`observability.config.effective.get.response.200.errors`; array of object, required)
  - `message` (`observability.config.effective.get.response.200.errors.message`; string, required)
- `messages` (`observability.config.effective.get.response.200.messages`; array of object, required)
  - `message` (`observability.config.effective.get.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`observability.config.effective.get.response.200.result`; object, required)
  - `config` (`observability.config.effective.get.response.200.result.config`; object, required) — Dataset-specific config that applies to this resource.
    - `source` (`observability.config.effective.get.response.200.result.config.source`; string, required) — "default", "dataset", "override:<resource>" naming the override resource that matched, or "tags:<key>=<value>,..." naming the tag override that matched.
    - `value` (`observability.config.effective.get.response.200.result.config.value`; object, required) — The value that applies to this resource.
      - `invocation_logs` (`observability.config.effective.get.response.200.result.config.value.invocation_logs`; boolean, optional) — workers-logs: whether each invocation gets a log with its request and response details.
      - `redact_query_string` (`observability.config.effective.get.response.200.result.config.value.redact_query_string`; boolean, optional) — workers-logs, workers-traces: whether URL query strings are removed before they're stored.
  - `dataset` (`observability.config.effective.get.response.200.result.dataset`; string, required) — The dataset this config is for.
  - `enabled` (`observability.config.effective.get.response.200.result.enabled`; object, required) — Whether this resource's data is collected.
    - `source` (`observability.config.effective.get.response.200.result.enabled.source`; string, required) — "default", "dataset", "override:<resource>" naming the override resource that matched, or "tags:<key>=<value>,..." naming the tag override that matched.
    - `value` (`observability.config.effective.get.response.200.result.enabled.value`; boolean, required) — The value that applies to this resource.
  - `head_sampling_rate` (`observability.config.effective.get.response.200.result.head_sampling_rate`; object, required) — Ratio of this resource's events kept, from 0 to 1.
    - `source` (`observability.config.effective.get.response.200.result.head_sampling_rate.source`; string, required) — "default", "dataset", "override:<resource>" naming the override resource that matched, or "tags:<key>=<value>,..." naming the tag override that matched.
    - `value` (`observability.config.effective.get.response.200.result.head_sampling_rate.value`; number, required) — The value that applies to this resource.
  - `resource` (`observability.config.effective.get.response.200.result.resource`; string, required) — The resource the config was resolved for.
  - `send_to` (`observability.config.effective.get.response.200.result.send_to`; object, required) — Where this resource's data goes while it's collected.
    - `source` (`observability.config.effective.get.response.200.result.send_to.source`; string, required) — "default", "dataset", "override:<resource>" naming the override resource that matched, or "tags:<key>=<value>,..." naming the tag override that matched.
    - `value` (`observability.config.effective.get.response.200.result.send_to.value`; array\<one of\>, required) — The value that applies to this resource.
      - one of the following:
        - `object`
          - `type` (`observability.config.effective.get.response.200.result.send_to.value.1.type`; string, required) — Send the data to Cloudflare.
            - one of `"cloudflare"`
        - `object`
          - `name` (`observability.config.effective.get.response.200.result.send_to.value.2.name`; string, required) — The destination's slug. It must use the dataset's destination dataset.
            - maxLength: `256` · minLength: `1`
          - `type` (`observability.config.effective.get.response.200.result.send_to.value.2.type`; string, required) — Send a copy to a destination.
            - one of `"destination"`
- `success` (`observability.config.effective.get.response.200.success`; boolean, required)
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

- `errors` (`observability.config.effective.get.response.400.errors`; array of object, required)
  - `message` (`observability.config.effective.get.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`observability.config.effective.get.response.400.errors.detail`; string, optional)
- `messages` (`observability.config.effective.get.response.400.messages`; array of object, required)
  - `message` (`observability.config.effective.get.response.400.messages.message`; string, required)
- `success` (`observability.config.effective.get.response.400.success`; boolean, required)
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

- `errors` (`observability.config.effective.get.response.401.errors`; array of object, required)
  - `message` (`observability.config.effective.get.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`observability.config.effective.get.response.401.errors.detail`; string, optional)
- `messages` (`observability.config.effective.get.response.401.messages`; array of object, required)
  - `message` (`observability.config.effective.get.response.401.messages.message`; string, required)
- `success` (`observability.config.effective.get.response.401.success`; boolean, required)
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

- `errors` (`observability.config.effective.get.response.403.errors`; array of object, required)
  - `message` (`observability.config.effective.get.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`observability.config.effective.get.response.403.errors.detail`; string, optional)
- `messages` (`observability.config.effective.get.response.403.messages`; array of object, required)
  - `message` (`observability.config.effective.get.response.403.messages.message`; string, required)
- `success` (`observability.config.effective.get.response.403.success`; boolean, required)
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

- `errors` (`observability.config.effective.get.response.404.errors`; array of object, required)
  - `message` (`observability.config.effective.get.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`observability.config.effective.get.response.404.errors.detail`; string, optional)
- `messages` (`observability.config.effective.get.response.404.messages`; array of object, required)
  - `message` (`observability.config.effective.get.response.404.messages.message`; string, required)
- `success` (`observability.config.effective.get.response.404.success`; boolean, required)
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

- `errors` (`observability.config.effective.get.response.500.errors`; array of object, required)
  - `message` (`observability.config.effective.get.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`observability.config.effective.get.response.500.errors.detail`; string, optional)
- `messages` (`observability.config.effective.get.response.500.messages`; array of object, required)
  - `message` (`observability.config.effective.get.response.500.messages.message`; string, required)
- `success` (`observability.config.effective.get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/config/effective/methods/get/index.md
