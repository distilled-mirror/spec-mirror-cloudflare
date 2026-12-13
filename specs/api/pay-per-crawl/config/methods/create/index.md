---
title: "Creates pay-per-crawl config for a zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Creates pay-per-crawl config for a zone

Path: API Reference › Pay Per Crawl › Config

`POST /zones/{zone_id}/pay-per-crawl/configuration`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/pay-per-crawl/configuration`

Creates the pay-per-crawl config for a zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`pay-per-crawl.createConfig.path.zone_id`; string, required) — zone id

## Request body

_Required._

Data for fully replacing a pay-per-crawl zone configuration

- `bot_overrides` (`pay-per-crawl.createConfig.bot_overrides`; map of pay-per-crawl\_BotAccessMode, required)
- `enabled` (`pay-per-crawl.createConfig.enabled`; boolean, required)
- `price_usd_microcents` (`pay-per-crawl.createConfig.price_usd_microcents`; integer, required) — Price in microcents 1 USD = 100,000,000 microcents. Must be 0 or a multiple of 100,000 $0.001. Range: $0.001–$9,999.999.
  - maximum: `999999900000` · minimum: `0`

## Example request

```json
{
  "bot_overrides": {
    "property1": "charge",
    "property2": "charge"
  },
  "enabled": true,
  "price_usd_microcents": 999999900000
}
```

## Code samples

### cf CLI

```cf
cf pay-per-crawl config create \
    --bot-overrides <bot-overrides> \
    --enabled \
    --price-usd-microcents <price-usd-microcents>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/pay-per-crawl/configuration \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bot_overrides":{},"enabled":true,"price_usd_microcents":0}'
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
    "bot_overrides": {
      "property1": "charge",
      "property2": "charge"
    },
    "enabled": true,
    "price_usd_microcents": 999999900000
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

- `errors` (`pay-per-crawl.createConfig.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.createConfig.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.createConfig.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.createConfig.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.createConfig.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.createConfig.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.createConfig.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.createConfig.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.createConfig.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.createConfig.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.createConfig.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.createConfig.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.createConfig.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.createConfig.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.createConfig.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.createConfig.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.createConfig.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.createConfig.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.createConfig.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.createConfig.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.createConfig.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.createConfig.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.createConfig.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.createConfig.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.createConfig.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.createConfig.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.createConfig.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.createConfig.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.createConfig.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.createConfig.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.createConfig.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.createConfig.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.createConfig.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.createConfig.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.createConfig.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.createConfig.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.createConfig.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.createConfig.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.createConfig.response.200.result`; object, optional)
  - `bot_overrides` (`pay-per-crawl.createConfig.response.200.result.bot_overrides`; map of pay-per-crawl\_BotAccessMode, optional)
  - `enabled` (`pay-per-crawl.createConfig.response.200.result.enabled`; boolean, optional)
  - `price_usd_microcents` (`pay-per-crawl.createConfig.response.200.result.price_usd_microcents`; integer, optional) — Price in microcents 1 USD = 100,000,000 microcents. Must be 0 or a multiple of 100,000 $0.001. Range: $0.001–$9,999.999.
    - maximum: `999999900000` · minimum: `0`
- `result_info` (`pay-per-crawl.createConfig.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.createConfig.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.createConfig.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.createConfig.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.createConfig.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.createConfig.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.createConfig.response.200.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.createConfig.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.createConfig.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.createConfig.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.createConfig.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.createConfig.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.createConfig.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.createConfig.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.createConfig.response.400.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-crawl/config/methods/create/index.md
