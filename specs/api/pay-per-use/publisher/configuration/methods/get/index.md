---
title: "Get pay-per-use publisher configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get pay-per-use publisher configuration

Path: API Reference › Pay Per Use › Publisher › Configuration

`GET /accounts/{account_id}/pay-per-use/publisher/configuration`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/publisher/configuration`

Returns the publisher's own configuration, including its stable publisher ID, the one deals and usage reports name, plus its display name and enabled state. The account needs the pay-per-use publisher entitlement.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.getPPUPublisherConfiguration.path.account_id`; string, required) — account id

## Code samples

### cf CLI

```cf
cf pay-per-use publisher configuration get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/publisher/configuration \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Publisher configuration returned successfully

#### Example

```json
{
  "result": {
    "display_name": "string",
    "enabled": true,
    "id": "string"
  },
  "success": true
}
```

- `result` (`pay-per-crawl.getPPUPublisherConfiguration.response.200.result`; object, required) — The publisher's own configuration.
  - `display_name` (`pay-per-crawl.getPPUPublisherConfiguration.response.200.result.display_name`; string, required) — The publisher's display name.
  - `enabled` (`pay-per-crawl.getPPUPublisherConfiguration.response.200.result.enabled`; boolean, required) — Whether Pay Per Use is enabled for the publisher.
  - `id` (`pay-per-crawl.getPPUPublisherConfiguration.response.200.result.id`; string, required) — Stable pay-per-use publisher identifier, which deals and usage reports name.
    - pattern: `^[0-9a-f]{32}$`
- `success` (`pay-per-crawl.getPPUPublisherConfiguration.response.200.success`; boolean, required) — Whether the request succeeded. Always true for this response.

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

- `errors` (`pay-per-crawl.getPPUPublisherConfiguration.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherConfiguration.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherConfiguration.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherConfiguration.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherConfiguration.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherConfiguration.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherConfiguration.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherConfiguration.response.403.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUPublisherConfiguration.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherConfiguration.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherConfiguration.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherConfiguration.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherConfiguration.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherConfiguration.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherConfiguration.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherConfiguration.response.404.success`; boolean, optional)

### 500

Publisher configuration could not be retrieved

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

- `errors` (`pay-per-crawl.getPPUPublisherConfiguration.response.500.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherConfiguration.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherConfiguration.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherConfiguration.response.500.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherConfiguration.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherConfiguration.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherConfiguration.response.500.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherConfiguration.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/publisher/configuration/methods/get/index.md
