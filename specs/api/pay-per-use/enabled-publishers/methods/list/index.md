---
title: "List enabled Pay Per Use publishers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List enabled Pay Per Use publishers

Path: API Reference › Pay Per Use › Enabled Publishers

`GET /accounts/{account_id}/pay-per-use/enabled-publishers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/enabled-publishers`

Returns the publishers the requesting Pay Per Use operator has an accepted deal with, one item per publisher with the domains it covers. Licensing is per publisher, and the domains are informational and do not restrict usage. Each item shows one accepted deal and its accepted price agreements; report usage with the item's publisher_id and, as agreement_id, the id of the price agreement the use is charged against, within the window its effective_at and expires_at report. An active deal takes precedence over an expired one. License expiration is the earlier non-null boundary from the deal and the publisher lifecycle. A future expiration remains active and is exposed to the operator. After expiration, the license remains listed as expired for one calendar month before it is omitted. Zone agreements are listed by the enabled domains endpoint instead. Items are ordered alphabetically by publisher_name, ignoring case and accents, then by publisher_id; a publisher renamed while you paginate can be skipped or listed twice. The requesting account must be an active Pay Per Use operator.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-use.listEnabledPublishers.path.account_id`; string, required) — Account identifier for the participant

## Query parameters

- `cursor` (`pay-per-use.listEnabledPublishers.query.cursor`; string, optional) — Opaque, account-bound cursor returned by the previous page. Cursors expire after one hour; restart pagination without a cursor after receiving a 400 response for an expired cursor.
- `per_page` (`pay-per-use.listEnabledPublishers.query.per_page`; integer, optional) — Maximum number of publishers to return
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf pay-per-use enabled-publishers list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/enabled-publishers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Enabled publishers returned successfully

#### Example

```json
{
  "result": {
    "cursor": "string",
    "publishers": [
      {
        "deal_id": "string",
        "domains": [
          "string"
        ],
        "license_expires_at": "2019-08-24T14:15:22Z",
        "license_status": "active",
        "prices": [
          {
            "agreement_id": "string",
            "effective_at": "2019-08-24T14:15:22Z",
            "expires_at": "2019-08-24T14:15:22Z",
            "labels": [
              "string"
            ],
            "price_usd_microcents": 100000,
            "status": "proposed"
          }
        ],
        "publisher_id": "string",
        "publisher_name": "string"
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

- `result` (`pay-per-use.listEnabledPublishers.response.200.result`; object, required)
  - `cursor` (`pay-per-use.listEnabledPublishers.response.200.result.cursor`; string, required, nullable) — Opaque, account-bound cursor for the next page. It expires after one hour and is null on the final page.
  - `publishers` (`pay-per-use.listEnabledPublishers.response.200.result.publishers`; array of object, required)
    - `deal_id` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.deal_id`; string, required) — Identifier of the selected accepted deal.
      - pattern: `^[0-9a-f]{32}$`
    - `domains` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.domains`; array of string, required) — Domains the publisher covers, sorted. Empty when the publisher covers no domains.
    - `license_expires_at` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.license_expires_at`; string, required, nullable) — Earlier non-null exclusive expiration from the accepted deal and the publisher lifecycle, or null when neither expires
      - format: `date-time`
    - `license_status` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.license_status`; string, required) — Whether the selected accepted deal is currently active or retained after expiration
      - one of `"active"`, `"expired"`
    - `prices` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.prices`; array of object, required) — The deal's accepted price agreements, in the order they were proposed, each with the window usage is charged against it in. A price agreement that is not accepted yet is not listed.
      - `agreement_id` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.prices.agreement_id`; string, required) — Stable identifier of the price agreement, which usage reports name.
        - pattern: `^[0-9a-f]{32}$`
      - `effective_at` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.prices.effective_at`; string, required, nullable) — Start of the window usage is charged against the price agreement in, the later of the day it and its deal took effect, at the start of a UTC day. Null while it charges nothing, such as before it and its deal are both accepted or while the publisher cannot be paid.
        - format: `date-time`
      - `expires_at` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.prices.expires_at`; string, required, nullable) — Exclusive end of that window, at the start of a UTC day, the earliest of the price agreement's own expiry, its deal's and the end of a disabled publisher's grace period. It is set when the price agreement or its deal is cancelled, and usage is charged until then. Null when the window has no end or the price agreement charges nothing.
        - format: `date-time`
      - `labels` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.prices.labels`; array of string, required) — Labels that say what the price agreement prices, such as its content type and its unit, in the order they were proposed. Empty when only a unit the buyer suggested says it, which the deal shows.
        - maxLength: `64` · pattern: `^[a-z][a-z0-9_.-]{0,63}$`
      - `price_usd_microcents` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.prices.price_usd_microcents`; integer, required, nullable) — Price of one unit in USD microcents. A usage report line is charged it for each unit it reports. Null while the price agreement is not accepted and has no price yet.
        - format: `int64` · maximum: `999999900000` · minimum: `100000`
      - `status` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.prices.status`; string, required) — A price agreement is proposed, accepted or rejected on its own. Usage is charged against it only while it and its deal are both accepted.
        - one of `"proposed"`, `"accepted"`, `"rejected"`
    - `publisher_id` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.publisher_id`; string, required) — Identifier of the publisher whose accepted deal this is. Report usage for this publisher with this publisher_id.
      - pattern: `^[0-9a-f]{32}$`
    - `publisher_name` (`pay-per-use.listEnabledPublishers.response.200.result.publishers.publisher_name`; string, required) — Display name of the publisher.
- `success` (`pay-per-use.listEnabledPublishers.response.200.success`; boolean, required)
- `result_info` (`pay-per-use.listEnabledPublishers.response.200.result_info`; object, optional)
  - `count` (`pay-per-use.listEnabledPublishers.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-use.listEnabledPublishers.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-use.listEnabledPublishers.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-use.listEnabledPublishers.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-use.listEnabledPublishers.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.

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

- `errors` (`pay-per-use.listEnabledPublishers.response.400.errors`; array of object, optional)
  - `code` (`pay-per-use.listEnabledPublishers.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.listEnabledPublishers.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.listEnabledPublishers.response.400.errors.error`; string, optional)
  - `source` (`pay-per-use.listEnabledPublishers.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-use.listEnabledPublishers.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.listEnabledPublishers.response.400.result`; object, optional, nullable)
- `success` (`pay-per-use.listEnabledPublishers.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-use.listEnabledPublishers.response.401.errors`; array of object, optional)
  - `code` (`pay-per-use.listEnabledPublishers.response.401.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.listEnabledPublishers.response.401.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.listEnabledPublishers.response.401.errors.error`; string, optional)
  - `source` (`pay-per-use.listEnabledPublishers.response.401.errors.source`; object, optional)
    - `pointer` (`pay-per-use.listEnabledPublishers.response.401.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.listEnabledPublishers.response.401.result`; object, optional, nullable)
- `success` (`pay-per-use.listEnabledPublishers.response.401.success`; boolean, optional)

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

- `errors` (`pay-per-use.listEnabledPublishers.response.403.errors`; array of object, optional)
  - `code` (`pay-per-use.listEnabledPublishers.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.listEnabledPublishers.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.listEnabledPublishers.response.403.errors.error`; string, optional)
  - `source` (`pay-per-use.listEnabledPublishers.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-use.listEnabledPublishers.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.listEnabledPublishers.response.403.result`; object, optional, nullable)
- `success` (`pay-per-use.listEnabledPublishers.response.403.success`; boolean, optional)

### 500

Enabled publishers could not be retrieved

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

- `errors` (`pay-per-use.listEnabledPublishers.response.500.errors`; array of object, optional)
  - `code` (`pay-per-use.listEnabledPublishers.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.listEnabledPublishers.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.listEnabledPublishers.response.500.errors.error`; string, optional)
  - `source` (`pay-per-use.listEnabledPublishers.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-use.listEnabledPublishers.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.listEnabledPublishers.response.500.result`; object, optional, nullable)
- `success` (`pay-per-use.listEnabledPublishers.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/enabled-publishers/methods/list/index.md
