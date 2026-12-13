---
title: "Get pay-per-use publisher suggested pricing"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get pay-per-use publisher suggested pricing

Path: API Reference › Pay Per Use › Publisher › Suggested Pricing

`GET /accounts/{account_id}/pay-per-use/publisher/suggested-pricing`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/publisher/suggested-pricing`

Returns ordered non-binding prices keyed by content type and unit. Each dimension may be a known label slug or free text.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.getPPUPublisherSuggestedPricing.path.account_id`; string, required) — account id

## Code samples

### cf CLI

```cf
cf pay-per-use publisher suggested-pricing get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/publisher/suggested-pricing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Suggested pricing returned successfully

#### Example

```json
{
  "result": {
    "prices": [
      {
        "content_type": "string",
        "description": "string",
        "price_usd_microcents": 100000,
        "unit": "string"
      }
    ]
  },
  "success": true
}
```

- `result` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.200.result`; object, required)
  - `prices` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.200.result.prices`; array of object, required) — Complete ordered suggested-price list. An empty list clears all suggestions. Content type and unit pairs must be unique.
    - `content_type` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.200.result.prices.content_type`; string, required) — Lowercase content-type label slug or publisher-defined content type.
      - maxLength: `64` · minLength: `1`
    - `price_usd_microcents` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.200.result.prices.price_usd_microcents`; integer, required) — Suggested USD price for one unit. 1 USD = 100,000,000 microcents.
      - format: `int64` · maximum: `999999900000` · minimum: `100000`
    - `unit` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.200.result.prices.unit`; string, required) — Lowercase pricing-unit label slug or publisher-defined unit.
      - maxLength: `64` · minLength: `1`
    - `description` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.200.result.prices.description`; string, optional) — Optional explanation of publisher-defined dimensions.
      - maxLength: `255` · minLength: `1`
- `success` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.200.success`; boolean, required) — Whether the request succeeded. Always true for this response.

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

- `errors` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.403.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.404.success`; boolean, optional)

### 500

Suggested pricing could not be retrieved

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

- `errors` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.500.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.500.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.500.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherSuggestedPricing.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/publisher/suggested-pricing/methods/get/index.md
