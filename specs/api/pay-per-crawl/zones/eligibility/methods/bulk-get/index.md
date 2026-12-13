---
title: "Gets the can_be_enabled zone setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Gets the can_be_enabled zone setting

Path: API Reference › Pay Per Crawl › Zones › Eligibility

`POST /accounts/{account_id}/pay-per-crawl/zones_can_be_enabled/query`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-crawl/zones_can_be_enabled/query`

Provided a list of pay-per-crawl configured zones this method will return whether they can enable PPC or not.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.queryZonesCanBeEnabled.path.account_id`; string, required) — account id

## Request body

_Required._

Zone IDs to check for pay-per-crawl eligibility

- `zones` (`pay-per-crawl.queryZonesCanBeEnabled.zones`; array of string, optional)

## Example request

```json
{
  "zones": [
    "string"
  ]
}
```

## Code samples

### cf CLI

```cf
cf pay-per-crawl zones eligibility bulk-get
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-crawl/zones_can_be_enabled/query \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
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
    "zones": [
      {
        "can_be_enabled": true,
        "enabled": true,
        "id": "string"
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

- `errors` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result`; object, optional)
  - `zones` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result.zones`; array of object, optional)
    - `can_be_enabled` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result.zones.can_be_enabled`; boolean, optional)
    - `enabled` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result.zones.enabled`; boolean, optional)
    - `id` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result.zones.id`; string, optional)
- `result_info` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.queryZonesCanBeEnabled.response.200.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.queryZonesCanBeEnabled.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.queryZonesCanBeEnabled.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.queryZonesCanBeEnabled.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.queryZonesCanBeEnabled.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.queryZonesCanBeEnabled.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.queryZonesCanBeEnabled.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.queryZonesCanBeEnabled.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.queryZonesCanBeEnabled.response.400.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-crawl/zones/eligibility/methods/bulk-get/index.md
