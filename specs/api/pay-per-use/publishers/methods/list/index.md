---
title: "List the pay-per-use publisher catalog"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List the pay-per-use publisher catalog

Path: API Reference › Pay Per Use › Publishers

`GET /accounts/{account_id}/pay-per-use/publishers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/publishers`

Returns every pay-per-use publisher a buyer can propose a deal to, with the description, covered domains, suggested prices and labels the publisher shows every buyer. Suggested prices are guidance only and do not constrain deal prices. Items are ordered with ranked publishers first, then unranked publishers alphabetically by publisher_name, ignoring case and accents, then by publisher_id; a publisher renamed or re-ranked while you paginate can be skipped or listed twice. The requesting account must have the pay-per-use operator entitlement.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.listPPUPublisherCatalog.path.account_id`; string, required) — account id

## Query parameters

- `cursor` (`pay-per-crawl.listPPUPublisherCatalog.query.cursor`; string, optional) — Opaque, account-bound cursor returned by the previous page. Cursors expire after one hour; restart pagination without a cursor after receiving a 400 response for an expired cursor.
- `per_page` (`pay-per-crawl.listPPUPublisherCatalog.query.per_page`; integer, optional) — Maximum number of publishers to return
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf pay-per-use publishers list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/publishers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Publisher catalog returned successfully

#### Example

```json
{
  "result": {
    "cursor": "string",
    "publishers": [
      {
        "description": "string",
        "domains": [
          "string"
        ],
        "labels": [
          "string"
        ],
        "publisher_id": "string",
        "publisher_name": "string",
        "suggested_prices": [
          {
            "content_type": "string",
            "description": "string",
            "price_usd_microcents": 100000,
            "unit": "string"
          }
        ]
      }
    ]
  },
  "success": true
}
```

- `result` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result`; object, required)
  - `cursor` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.cursor`; string, required, nullable) — Cursor of the next page, or null on the last page.
  - `publishers` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers`; array of object, required) — One page of publishers, ranked publishers first, then unranked publishers by publisher_name and publisher_id.
    - `description` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.description`; string, required, nullable) — The publisher's plain-text description of itself, at most 500 words. Null when it has none.
      - maxLength: `5000`
    - `domains` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.domains`; array of string, required) — The domains the publisher covers, sorted. Informational; they do not restrict usage.
    - `labels` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.labels`; array of string, required) — Labels Cloudflare classifies the publisher with, such as its category (category.news), sorted.
      - maxLength: `64` · pattern: `^[a-z][a-z0-9_.-]{0,63}$`
    - `publisher_id` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.publisher_id`; string, required) — Stable pay-per-use publisher identifier, which deals and usage reports name.
      - pattern: `^[0-9a-f]{32}$`
    - `publisher_name` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.publisher_name`; string, required) — The publisher's display name.
    - `suggested_prices` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.suggested_prices`; array of object, required) — The publisher's ordered, non-binding suggested prices.
      - `content_type` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.suggested_prices.content_type`; string, required) — Lowercase content-type label slug or publisher-defined content type.
        - maxLength: `64` · minLength: `1`
      - `price_usd_microcents` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.suggested_prices.price_usd_microcents`; integer, required) — Suggested USD price for one unit. 1 USD = 100,000,000 microcents.
        - format: `int64` · maximum: `999999900000` · minimum: `100000`
      - `unit` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.suggested_prices.unit`; string, required) — Lowercase pricing-unit label slug or publisher-defined unit.
        - maxLength: `64` · minLength: `1`
      - `description` (`pay-per-crawl.listPPUPublisherCatalog.response.200.result.publishers.suggested_prices.description`; string, optional) — Optional explanation of publisher-defined dimensions.
        - maxLength: `255` · minLength: `1`
- `success` (`pay-per-crawl.listPPUPublisherCatalog.response.200.success`; boolean, required) — Whether the request succeeded.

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

- `errors` (`pay-per-crawl.listPPUPublisherCatalog.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUPublisherCatalog.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUPublisherCatalog.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.listPPUPublisherCatalog.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.listPPUPublisherCatalog.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.listPPUPublisherCatalog.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.listPPUPublisherCatalog.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.listPPUPublisherCatalog.response.400.success`; boolean, optional)

### 401

Invalid or insufficiently scoped API token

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

- `errors` (`pay-per-crawl.listPPUPublisherCatalog.response.401.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUPublisherCatalog.response.401.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUPublisherCatalog.response.401.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.listPPUPublisherCatalog.response.401.errors.error`; string, optional)
  - `source` (`pay-per-crawl.listPPUPublisherCatalog.response.401.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.listPPUPublisherCatalog.response.401.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.listPPUPublisherCatalog.response.401.result`; object, optional, nullable)
- `success` (`pay-per-crawl.listPPUPublisherCatalog.response.401.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.listPPUPublisherCatalog.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUPublisherCatalog.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUPublisherCatalog.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.listPPUPublisherCatalog.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.listPPUPublisherCatalog.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.listPPUPublisherCatalog.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.listPPUPublisherCatalog.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.listPPUPublisherCatalog.response.403.success`; boolean, optional)

### 500

Publisher catalog could not be retrieved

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

- `errors` (`pay-per-crawl.listPPUPublisherCatalog.response.500.errors`; array of object, optional)
  - `code` (`pay-per-crawl.listPPUPublisherCatalog.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.listPPUPublisherCatalog.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.listPPUPublisherCatalog.response.500.errors.error`; string, optional)
  - `source` (`pay-per-crawl.listPPUPublisherCatalog.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.listPPUPublisherCatalog.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.listPPUPublisherCatalog.response.500.result`; object, optional, nullable)
- `success` (`pay-per-crawl.listPPUPublisherCatalog.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/publishers/methods/list/index.md
