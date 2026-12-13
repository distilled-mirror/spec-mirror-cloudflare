---
title: "List pay-per-crawl crawlers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List pay-per-crawl crawlers

Path: API Reference › Pay Per Crawl › Crawlers

`GET /accounts/{account_id}/pay-per-crawl/crawlers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-crawl/crawlers`

Lists the crawlers known to pay-per-crawl.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.listCrawlers.path.account_id`; string, required) — account id

## Code samples

### cf CLI

```cf
cf pay-per-crawl crawlers list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-crawl/crawlers \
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
    "crawlers": [
      {
        "bot_management": true,
        "category": "string",
        "category_id": 0,
        "heuristic_id": 0,
        "info_url": "http://example.com",
        "managed": true,
        "name": "string",
        "onboarded": true,
        "operator": "string",
        "slug": "string",
        "testing_id": "string",
        "user_agent": "string",
        "verified_id": 0,
        "visible": true,
        "wba_id": "string"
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

- `errors` (`pay-per-crawl.listCrawlers.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listCrawlers.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listCrawlers.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.listCrawlers.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.listCrawlers.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.listCrawlers.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.listCrawlers.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.listCrawlers.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.listCrawlers.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.listCrawlers.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.listCrawlers.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.listCrawlers.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listCrawlers.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.listCrawlers.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.listCrawlers.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.listCrawlers.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.listCrawlers.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.listCrawlers.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.listCrawlers.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.listCrawlers.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.listCrawlers.response.200.result`; object, optional)
  - `crawlers` (`pay-per-crawl.listCrawlers.response.200.result.crawlers`; array of object, optional)
    - `bot_management` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.bot_management`; boolean, optional)
    - `category` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.category`; string, optional)
    - `category_id` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.category_id`; integer, optional)
    - `heuristic_id` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.heuristic_id`; integer, optional, nullable)
      - format: `int64`
    - `info_url` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.info_url`; string, optional, nullable)
      - format: `uri`
    - `managed` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.managed`; boolean, optional)
    - `name` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.name`; string, optional)
    - `onboarded` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.onboarded`; boolean, optional)
    - `operator` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.operator`; string, optional)
    - `slug` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.slug`; string, optional)
    - `testing_id` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.testing_id`; string, optional, nullable)
    - `user_agent` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.user_agent`; string, optional, nullable)
    - `verified_id` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.verified_id`; integer, optional, nullable)
      - format: `int64`
    - `visible` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.visible`; boolean, optional)
    - `wba_id` (`pay-per-crawl.listCrawlers.response.200.result.crawlers.wba_id`; string, optional, nullable)
- `result_info` (`pay-per-crawl.listCrawlers.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.listCrawlers.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.listCrawlers.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.listCrawlers.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.listCrawlers.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.listCrawlers.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.listCrawlers.response.200.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.listCrawlers.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listCrawlers.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listCrawlers.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.listCrawlers.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.listCrawlers.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.listCrawlers.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.listCrawlers.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.listCrawlers.response.400.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-crawl/crawlers/methods/list/index.md
