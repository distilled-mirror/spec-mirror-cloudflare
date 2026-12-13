---
title: "Replace pay-per-use publisher suggested pricing"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace pay-per-use publisher suggested pricing

Path: API Reference › Pay Per Use › Publisher › Suggested Pricing

`PUT /accounts/{account_id}/pay-per-use/publisher/suggested-pricing`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/publisher/suggested-pricing`

Replaces the publisher's complete ordered suggested-price list. Each row names a content type and unit, either of which may be a known label slug or free text, and may explain custom values with a description. An empty prices list clears all suggestions.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.putPPUPublisherSuggestedPricing.path.account_id`; string, required) — account id

## Request body

_Required._

- `prices` (`pay-per-crawl.putPPUPublisherSuggestedPricing.prices`; array of object, required) — Complete ordered suggested-price list. An empty list clears all suggestions. Content type and unit pairs must be unique.
  - `content_type` (`pay-per-crawl.putPPUPublisherSuggestedPricing.prices.content_type`; string, required) — Lowercase content-type label slug or publisher-defined content type.
    - maxLength: `64` · minLength: `1`
  - `price_usd_microcents` (`pay-per-crawl.putPPUPublisherSuggestedPricing.prices.price_usd_microcents`; integer, required) — Suggested USD price for one unit. 1 USD = 100,000,000 microcents.
    - format: `int64` · maximum: `999999900000` · minimum: `100000`
  - `unit` (`pay-per-crawl.putPPUPublisherSuggestedPricing.prices.unit`; string, required) — Lowercase pricing-unit label slug or publisher-defined unit.
    - maxLength: `64` · minLength: `1`
  - `description` (`pay-per-crawl.putPPUPublisherSuggestedPricing.prices.description`; string, optional) — Optional explanation of publisher-defined dimensions.
    - maxLength: `255` · minLength: `1`

## Example request

```json
{
  "prices": [
    {
      "content_type": "string",
      "description": "string",
      "price_usd_microcents": 100000,
      "unit": "string"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf pay-per-use publisher suggested-pricing replace \
    --prices <prices>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/publisher/suggested-pricing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"prices":[{"content_type":"<content_type>","price_usd_microcents":0,"unit":"<unit>"}]}'
```

## Responses

### 200

Suggested pricing replaced successfully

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

- `result` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.200.result`; object, required)
  - `prices` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.200.result.prices`; array of object, required) — Complete ordered suggested-price list. An empty list clears all suggestions. Content type and unit pairs must be unique.
    - `content_type` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.200.result.prices.content_type`; string, required) — Lowercase content-type label slug or publisher-defined content type.
      - maxLength: `64` · minLength: `1`
    - `price_usd_microcents` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.200.result.prices.price_usd_microcents`; integer, required) — Suggested USD price for one unit. 1 USD = 100,000,000 microcents.
      - format: `int64` · maximum: `999999900000` · minimum: `100000`
    - `unit` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.200.result.prices.unit`; string, required) — Lowercase pricing-unit label slug or publisher-defined unit.
      - maxLength: `64` · minLength: `1`
    - `description` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.200.result.prices.description`; string, optional) — Optional explanation of publisher-defined dimensions.
      - maxLength: `255` · minLength: `1`
- `success` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.200.success`; boolean, required) — Whether the request succeeded. Always true for this response.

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

- `errors` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.403.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.404.success`; boolean, optional)

### 500

Suggested pricing could not be replaced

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

- `errors` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.500.errors`; array of object, optional)
  - `code` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.500.errors.error`; string, optional)
  - `source` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.500.result`; object, optional, nullable)
- `success` (`pay-per-crawl.putPPUPublisherSuggestedPricing.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/publisher/suggested-pricing/methods/replace/index.md
