---
title: "Get pay-per-use operator configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get pay-per-use operator configuration

Path: API Reference › Pay Per Use › Buyer › Configuration

`GET /accounts/{account_id}/pay-per-use/buyer/configuration`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/buyer/configuration`

Gets the pay-per-use operator configuration for an account, including the buyer's stable ID, the one deals and the publisher's usage stats name, whether Cloudflare has verified it, and its read-only billing method: manual until the account's Stripe onboarding is OK, then stripe.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.getPPUBuyerConfiguration.path.account_id`; string, required) — account id

## Code samples

### cf CLI

```cf
cf pay-per-use buyer configuration get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/buyer/configuration \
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
    "billing_method": "manual",
    "cf_verified": true,
    "default_price_usd_microcents": 100000,
    "enabled": true,
    "id": "string",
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

- `errors` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result`; object, optional)
  - `billing_method` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result.billing_method`; string, required) — How the operator pays for billable usage. manual until the account's Stripe onboarding is OK, then stripe, which it stays. Derived by DARIC and read-only.
    - one of `"manual"`, `"stripe"`
  - `cf_verified` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result.cf_verified`; boolean, required) — Whether Cloudflare has verified the operator. Set by Cloudflare only.
  - `default_price_usd_microcents` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result.default_price_usd_microcents`; integer, required, nullable) — Default price of one use in microcents. 1 USD = 100,000,000 microcents. Null until the buyer sets one.
    - maximum: `999999900000` · minimum: `100000`
  - `enabled` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result.enabled`; boolean, required)
  - `id` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result.id`; string, required) — Stable pay-per-use buyer identifier, which deals and the publisher's usage stats name.
    - pattern: `^[0-9a-f]{32}$`
  - `name` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result.name`; string, required)
- `result_info` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.getPPUBuyerConfiguration.response.200.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUBuyerConfiguration.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUBuyerConfiguration.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUBuyerConfiguration.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUBuyerConfiguration.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUBuyerConfiguration.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUBuyerConfiguration.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUBuyerConfiguration.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUBuyerConfiguration.response.403.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUBuyerConfiguration.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUBuyerConfiguration.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUBuyerConfiguration.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUBuyerConfiguration.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUBuyerConfiguration.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUBuyerConfiguration.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUBuyerConfiguration.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUBuyerConfiguration.response.404.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/buyer/configuration/methods/get/index.md
