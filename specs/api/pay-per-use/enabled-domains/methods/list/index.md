---
title: "List enabled Pay Per Use domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List enabled Pay Per Use domains

Path: API Reference › Pay Per Use › Enabled Domains

`GET /accounts/{account_id}/pay-per-use/enabled-domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/enabled-domains`

Returns publisher domains associated with the requesting Pay Per Use operator through an accepted price agreement. License expiration is the earlier non-null boundary from the price agreement and publisher zone lifecycles. A future expiration remains active and is exposed to the operator. After expiration, the license remains listed as expired for one calendar month before it is omitted; an active agreement for the same domain takes precedence. Report usage for these domains with uri. Publisher offers are listed by the enabled publishers endpoint instead. The requesting account must be an active Pay Per Use operator.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-use.listEnabledDomains.path.account_id`; string, required) — Account identifier for the participant

## Query parameters

- `cursor` (`pay-per-use.listEnabledDomains.query.cursor`; string, optional) — Opaque, account-bound cursor returned by the previous page. Cursors expire after one hour; restart pagination without a cursor after receiving a 400 response for an expired cursor.
- `per_page` (`pay-per-use.listEnabledDomains.query.per_page`; integer, optional) — Maximum number of domains to return
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf pay-per-use enabled-domains list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/enabled-domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Enabled domains returned successfully

#### Example

```json
{
  "result": {
    "cursor": "string",
    "domains": [
      {
        "domain": "string",
        "license_expires_at": "2019-08-24T14:15:22Z",
        "license_status": "active",
        "price_usd_microcents": 0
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

- `result` (`pay-per-use.listEnabledDomains.response.200.result`; object, required)
  - `cursor` (`pay-per-use.listEnabledDomains.response.200.result.cursor`; string, required, nullable) — Opaque, account-bound cursor for the next page. It expires after one hour and is null on the final page.
  - `domains` (`pay-per-use.listEnabledDomains.response.200.result.domains`; array of object, required)
    - `domain` (`pay-per-use.listEnabledDomains.response.200.result.domains.domain`; string, required)
      - minLength: `1`
    - `license_expires_at` (`pay-per-use.listEnabledDomains.response.200.result.domains.license_expires_at`; string, required, nullable) — Earlier non-null exclusive expiration from the accepted price agreement and publisher zone lifecycles, or null when neither expires
      - format: `date-time`
    - `license_status` (`pay-per-use.listEnabledDomains.response.200.result.domains.license_status`; string, required) — Whether the selected accepted price agreement is currently active or retained after expiration
      - one of `"active"`, `"expired"`
    - `price_usd_microcents` (`pay-per-use.listEnabledDomains.response.200.result.domains.price_usd_microcents`; integer, required) — Price of one use under the selected accepted agreement, in microcents. For an active license this is the price currently in effect; for an expired license it is the last accepted price.
      - format: `int64`
- `success` (`pay-per-use.listEnabledDomains.response.200.success`; boolean, required)
- `result_info` (`pay-per-use.listEnabledDomains.response.200.result_info`; object, optional)
  - `count` (`pay-per-use.listEnabledDomains.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-use.listEnabledDomains.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-use.listEnabledDomains.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-use.listEnabledDomains.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-use.listEnabledDomains.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.

### 400

Invalid cursor or page size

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

- `errors` (`pay-per-use.listEnabledDomains.response.400.errors`; array of object, optional)
  - `code` (`pay-per-use.listEnabledDomains.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.listEnabledDomains.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.listEnabledDomains.response.400.errors.error`; string, optional)
  - `source` (`pay-per-use.listEnabledDomains.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-use.listEnabledDomains.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.listEnabledDomains.response.400.result`; object, optional, nullable)
- `success` (`pay-per-use.listEnabledDomains.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-use.listEnabledDomains.response.401.errors`; array of object, optional)
  - `code` (`pay-per-use.listEnabledDomains.response.401.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.listEnabledDomains.response.401.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.listEnabledDomains.response.401.errors.error`; string, optional)
  - `source` (`pay-per-use.listEnabledDomains.response.401.errors.source`; object, optional)
    - `pointer` (`pay-per-use.listEnabledDomains.response.401.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.listEnabledDomains.response.401.result`; object, optional, nullable)
- `success` (`pay-per-use.listEnabledDomains.response.401.success`; boolean, optional)

### 403

Account is not an active Pay Per Use operator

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

- `errors` (`pay-per-use.listEnabledDomains.response.403.errors`; array of object, optional)
  - `code` (`pay-per-use.listEnabledDomains.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.listEnabledDomains.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.listEnabledDomains.response.403.errors.error`; string, optional)
  - `source` (`pay-per-use.listEnabledDomains.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-use.listEnabledDomains.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.listEnabledDomains.response.403.result`; object, optional, nullable)
- `success` (`pay-per-use.listEnabledDomains.response.403.success`; boolean, optional)

### 500

Enabled domains could not be retrieved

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

- `errors` (`pay-per-use.listEnabledDomains.response.500.errors`; array of object, optional)
  - `code` (`pay-per-use.listEnabledDomains.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.listEnabledDomains.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.listEnabledDomains.response.500.errors.error`; string, optional)
  - `source` (`pay-per-use.listEnabledDomains.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-use.listEnabledDomains.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.listEnabledDomains.response.500.result`; object, optional, nullable)
- `success` (`pay-per-use.listEnabledDomains.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/enabled-domains/methods/list/index.md
