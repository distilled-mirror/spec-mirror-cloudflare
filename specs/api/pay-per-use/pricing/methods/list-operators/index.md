---
title: "List pay-per-use operators"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List pay-per-use operators

Path: API Reference › Pay Per Use › Pricing

`GET /zones/{zone_id}/pay-per-use/operators`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/pay-per-use/operators`

Lists a paginated set of enabled pay-per-use operators with verified names and their prices for a zone.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`pay-per-crawl.listPPUOperators.path.zone_id`; string, required) — zone id

## Query parameters

- `page` (`pay-per-crawl.listPPUOperators.query.page`; integer, optional) — Page number.
  - minimum: `1` · default: `1`
- `per_page` (`pay-per-crawl.listPPUOperators.query.per_page`; integer, optional) — Results per page.
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf pay-per-use pricing list-operators
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/pay-per-use/operators \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error_chain": [
        {
          "code": 0,
          "documentation_url": "string",
          "error_chain": [],
          "message": "string",
          "meta": {},
          "source": {
            "parameter": "string",
            "parameter_value_index": 0,
            "pointer": [
              "string"
            ]
          }
        }
      ],
      "message": "string",
      "meta": {},
      "source": {
        "parameter": "string",
        "parameter_value_index": 0,
        "pointer": [
          "string"
        ]
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "documentation_url": "string",
      "error_chain": [
        {
          "code": 0,
          "documentation_url": "string",
          "error_chain": [],
          "message": "string",
          "meta": {},
          "source": {
            "parameter": "string",
            "parameter_value_index": 0,
            "pointer": [
              "string"
            ]
          }
        }
      ],
      "message": "string",
      "meta": {},
      "source": {
        "parameter": "string",
        "parameter_value_index": 0,
        "pointer": [
          "string"
        ]
      }
    }
  ],
  "result": {
    "operators": [
      {
        "current_price": {
          "created_at": "2019-08-24T14:15:22Z",
          "effective_at": "2019-08-24T14:15:22Z",
          "expires_at": "2019-08-24T14:15:22Z",
          "price_usd_microcents": 0,
          "status": "proposed"
        },
        "default_price_usd_microcents": 0,
        "name": "string",
        "operator_id": "stringstringstringstringstringst",
        "proposed_price": {
          "created_at": "2019-08-24T14:15:22Z",
          "effective_at": "2019-08-24T14:15:22Z",
          "expires_at": "2019-08-24T14:15:22Z",
          "price_usd_microcents": 0,
          "status": "proposed"
        },
        "scheduled_price": {
          "created_at": "2019-08-24T14:15:22Z",
          "effective_at": "2019-08-24T14:15:22Z",
          "expires_at": "2019-08-24T14:15:22Z",
          "price_usd_microcents": 0,
          "status": "proposed"
        }
      }
    ]
  },
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `errors` (`pay-per-crawl.listPPUOperators.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUOperators.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUOperators.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.listPPUOperators.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.listPPUOperators.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.listPPUOperators.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.listPPUOperators.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.listPPUOperators.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.listPPUOperators.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.listPPUOperators.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.listPPUOperators.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUOperators.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUOperators.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.listPPUOperators.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.listPPUOperators.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.listPPUOperators.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.listPPUOperators.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.listPPUOperators.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.listPPUOperators.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.listPPUOperators.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.listPPUOperators.response.200.result`; object, optional)
  - `operators` (`pay-per-crawl.listPPUOperators.response.200.result.operators`; array of object, required)
    - `default_price_usd_microcents` (`pay-per-crawl.listPPUOperators.response.200.result.operators.default_price_usd_microcents`; integer, required) — The operator's default price of one use in microcents.
    - `name` (`pay-per-crawl.listPPUOperators.response.200.result.operators.name`; string, required)
    - `operator_id` (`pay-per-crawl.listPPUOperators.response.200.result.operators.operator_id`; string, required) — Stable pay-per-use operator identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
    - `current_price` (`pay-per-crawl.listPPUOperators.response.200.result.operators.current_price`; object, optional) — Accepted price active at the current time.
      - `created_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.current_price.created_at`; string, required)
        - format: `date-time`
      - `price_usd_microcents` (`pay-per-crawl.listPPUOperators.response.200.result.operators.current_price.price_usd_microcents`; integer, required) — Price of one use in microcents. 1 USD = 100,000,000 microcents.
      - `status` (`pay-per-crawl.listPPUOperators.response.200.result.operators.current_price.status`; string, required)
        - one of `"proposed"`, `"accepted"`, `"rejected"`
      - `effective_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.current_price.effective_at`; string, optional, nullable) — The first accepted price is effective from the start of the current UTC day. A replacement becomes effective at the start of the next UTC day.
        - format: `date-time`
      - `expires_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.current_price.expires_at`; string, optional, nullable) — The exclusive per-agreement expiration timestamp. Publisher opt-out schedules it for the start of the next UTC month. When an active price is replaced, the previous price expires at the start of the next UTC day as the replacement becomes effective. Zone-wide grace is represented by the zone configuration expires_at instead.
        - format: `date-time`
    - `proposed_price` (`pay-per-crawl.listPPUOperators.response.200.result.operators.proposed_price`; object, optional) — Price proposal awaiting operator acceptance.
      - `created_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.proposed_price.created_at`; string, required)
        - format: `date-time`
      - `price_usd_microcents` (`pay-per-crawl.listPPUOperators.response.200.result.operators.proposed_price.price_usd_microcents`; integer, required) — Price of one use in microcents. 1 USD = 100,000,000 microcents.
      - `status` (`pay-per-crawl.listPPUOperators.response.200.result.operators.proposed_price.status`; string, required)
        - one of `"proposed"`, `"accepted"`, `"rejected"`
      - `effective_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.proposed_price.effective_at`; string, optional, nullable) — The first accepted price is effective from the start of the current UTC day. A replacement becomes effective at the start of the next UTC day.
        - format: `date-time`
      - `expires_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.proposed_price.expires_at`; string, optional, nullable) — The exclusive per-agreement expiration timestamp. Publisher opt-out schedules it for the start of the next UTC month. When an active price is replaced, the previous price expires at the start of the next UTC day as the replacement becomes effective. Zone-wide grace is represented by the zone configuration expires_at instead.
        - format: `date-time`
    - `scheduled_price` (`pay-per-crawl.listPPUOperators.response.200.result.operators.scheduled_price`; object, optional) — Accepted replacement with a future effective_at.
      - `created_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.scheduled_price.created_at`; string, required)
        - format: `date-time`
      - `price_usd_microcents` (`pay-per-crawl.listPPUOperators.response.200.result.operators.scheduled_price.price_usd_microcents`; integer, required) — Price of one use in microcents. 1 USD = 100,000,000 microcents.
      - `status` (`pay-per-crawl.listPPUOperators.response.200.result.operators.scheduled_price.status`; string, required)
        - one of `"proposed"`, `"accepted"`, `"rejected"`
      - `effective_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.scheduled_price.effective_at`; string, optional, nullable) — The first accepted price is effective from the start of the current UTC day. A replacement becomes effective at the start of the next UTC day.
        - format: `date-time`
      - `expires_at` (`pay-per-crawl.listPPUOperators.response.200.result.operators.scheduled_price.expires_at`; string, optional, nullable) — The exclusive per-agreement expiration timestamp. Publisher opt-out schedules it for the start of the next UTC month. When an active price is replaced, the previous price expires at the start of the next UTC day as the replacement becomes effective. Zone-wide grace is represented by the zone configuration expires_at instead.
        - format: `date-time`
- `result_info` (`pay-per-crawl.listPPUOperators.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.listPPUOperators.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.listPPUOperators.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.listPPUOperators.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.listPPUOperators.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.listPPUOperators.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.listPPUOperators.response.200.success`; boolean, optional)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.listPPUOperators.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUOperators.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUOperators.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.listPPUOperators.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.listPPUOperators.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.listPPUOperators.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.listPPUOperators.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.listPPUOperators.response.400.success`; boolean, optional)

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.listPPUOperators.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUOperators.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUOperators.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.listPPUOperators.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.listPPUOperators.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.listPPUOperators.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.listPPUOperators.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.listPPUOperators.response.403.success`; boolean, optional)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.listPPUOperators.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUOperators.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUOperators.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.listPPUOperators.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.listPPUOperators.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.listPPUOperators.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.listPPUOperators.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.listPPUOperators.response.404.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/pricing/methods/list-operators/index.md
