---
title: "Update pay-per-use operator configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update pay-per-use operator configuration

Path: API Reference › Pay Per Use › Buyer › Configuration

`PATCH /accounts/{account_id}/pay-per-use/buyer/configuration`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/buyer/configuration`

Updates the display name of an existing pay-per-use buyer configuration while Cloudflare has not verified it. Only Cloudflare enables or verifies a buyer.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.patchPPUBuyerConfiguration.path.account_id`; string, required) — account id

## Request body

_Required._

Pay-per-use operator configuration update

- `name` (`pay-per-crawl.patchPPUBuyerConfiguration.name`; string, required)

## Example request

```json
{
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf pay-per-use buyer configuration edit \
    --name <name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/buyer/configuration \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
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
    "cf_verified": true,
    "enabled": true,
    "name": "string"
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

- `errors` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result`; object, optional) — The operator configuration as write responses return it. Only Cloudflare sets enabled and cf_verified.
  - `cf_verified` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result.cf_verified`; boolean, required) — Whether Cloudflare has verified the operator. Set by Cloudflare only.
  - `enabled` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result.enabled`; boolean, required) — Whether Cloudflare has enabled the operator. Set by Cloudflare only.
  - `name` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result.name`; string, required)
- `result_info` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.patchPPUBuyerConfiguration.response.200.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.patchPPUBuyerConfiguration.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUBuyerConfiguration.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUBuyerConfiguration.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.patchPPUBuyerConfiguration.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.patchPPUBuyerConfiguration.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.patchPPUBuyerConfiguration.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.patchPPUBuyerConfiguration.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.patchPPUBuyerConfiguration.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.patchPPUBuyerConfiguration.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUBuyerConfiguration.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUBuyerConfiguration.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.patchPPUBuyerConfiguration.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.patchPPUBuyerConfiguration.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.patchPPUBuyerConfiguration.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.patchPPUBuyerConfiguration.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.patchPPUBuyerConfiguration.response.403.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.patchPPUBuyerConfiguration.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUBuyerConfiguration.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUBuyerConfiguration.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.patchPPUBuyerConfiguration.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.patchPPUBuyerConfiguration.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.patchPPUBuyerConfiguration.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.patchPPUBuyerConfiguration.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.patchPPUBuyerConfiguration.response.404.success`; boolean, optional)

### 409

Conflict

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

- `errors` (`pay-per-crawl.patchPPUBuyerConfiguration.response.409.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUBuyerConfiguration.response.409.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUBuyerConfiguration.response.409.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.patchPPUBuyerConfiguration.response.409.errors.error`; string, optional)
  - `source` (`pay-per-crawl.patchPPUBuyerConfiguration.response.409.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.patchPPUBuyerConfiguration.response.409.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.patchPPUBuyerConfiguration.response.409.result`; object, optional, nullable)
- `success` (`pay-per-crawl.patchPPUBuyerConfiguration.response.409.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/buyer/configuration/methods/edit/index.md
