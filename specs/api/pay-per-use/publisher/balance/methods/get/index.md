---
title: "Get a pay-per-use publisher balance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a pay-per-use publisher balance

Path: API Reference › Pay Per Use › Publisher › Balance

`GET /accounts/{account_id}/pay-per-use/publisher/balance`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/publisher/balance`

Returns accumulated earnings from closed UTC months, incoming earnings from the current month, newest-first complete UTC-month statements, and the payouts linked to the current statement page. billable defaults to true; false selects the non-billable test flow. Incoming earnings trail usage statistics because daily billing processes aggregates only after a 24-hour safety window. At the start of a month the previous month's earnings are already accumulated, including before the next payout run. Statements appear only after the billing checkpoint passes the end of their month.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.getPPUPublisherBalance.path.account_id`; string, required) — account id

## Query parameters

- `billable` (`pay-per-crawl.getPPUPublisherBalance.query.billable`; boolean, optional) — Select billable earnings or the non-billable test flow.
  - default: `true`
- `per_page` (`pay-per-crawl.getPPUPublisherBalance.query.per_page`; integer, optional) — Number of monthly statements to return.
  - maximum: `100` · minimum: `1` · default: `12`
- `cursor` (`pay-per-crawl.getPPUPublisherBalance.query.cursor`; string, optional) — Opaque cursor returned by the previous page.

## Code samples

### cf CLI

```cf
cf pay-per-use publisher balance get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/publisher/balance \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Publisher balance returned successfully

#### Example

```json
{
  "result": {
    "accumulated": {
      "amount_usd_microcents": 0,
      "since": "2019-08-24T14:15:22Z"
    },
    "incoming": {
      "amount_usd_microcents": 0
    },
    "minimum_payout_usd_microcents": 0,
    "next_payout_at": "2019-08-24T14:15:22Z",
    "payouts": [
      {
        "amount_usd_cents": 0,
        "billing_method": "manual",
        "id": "string",
        "paid_at": "2019-08-24T14:15:22Z",
        "state": "processing"
      }
    ],
    "statements": [
      {
        "gross_usd_microcents": 0,
        "month": "string",
        "net_usd_microcents": 0,
        "payout_id": "string"
      }
    ]
  },
  "result_info": {
    "cursor": "string",
    "per_page": 0
  },
  "success": true
}
```

- `result` (`pay-per-crawl.getPPUPublisherBalance.response.200.result`; object, required) — Publisher balance, statements, and payouts.
  - `accumulated` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.accumulated`; object, required) — Closed-month earnings not yet assigned to a payout. These carry into the next payout run.
    - `amount_usd_microcents` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.accumulated.amount_usd_microcents`; integer, required) — Closed-month publisher earnings not yet assigned to a payout, in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
    - `since` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.accumulated.since`; string, required, nullable) — Start of the period containing accumulated earnings, or null when there are none.
      - format: `date-time`
  - `incoming` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.incoming`; object, required) — Current-month earnings processed by billing and not yet assigned to a payout.
    - `amount_usd_microcents` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.incoming.amount_usd_microcents`; integer, required) — Publisher earnings in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
  - `minimum_payout_usd_microcents` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.minimum_payout_usd_microcents`; integer, required) — Minimum accumulated publisher share required to create a payout, in USD microcents.
    - format: `int64` · minimum: `0`
  - `next_payout_at` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.next_payout_at`; string, required) — Next UTC cutoff at which completed earnings can be considered for payout.
    - format: `date-time`
  - `payouts` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.payouts`; array of object, required) — Payouts linked to statements on this page only.
    - `amount_usd_cents` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.payouts.amount_usd_cents`; integer, required) — Rounded payout amount in USD cents.
      - format: `int64` · minimum: `0`
    - `billing_method` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.payouts.billing_method`; string, required, nullable) — Settlement method, or null for a non-billable payout.
      - one of `"manual"`, `"stripe"`
    - `id` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.payouts.id`; string, required) — Identifier of the payout.
      - pattern: `^[0-9a-f]{32}$`
    - `paid_at` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.payouts.paid_at`; string, required, nullable) — Time a paid or reversed payout was paid. Null for every other state and for historical successful payouts created before paid-at tracking.
      - format: `date-time`
    - `state` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.payouts.state`; string, required) — Current payout state exposed to the publisher.
      - one of `"processing"`, `"paid"`, `"reversed"`, `"void"`, `"non_billable"`
  - `statements` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.statements`; array of object, required) — Complete UTC-month statements in this page, newest first.
    - `gross_usd_microcents` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.statements.gross_usd_microcents`; integer, required) — Full gross value of usage in the month, in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
    - `month` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.statements.month`; string, required) — Complete UTC month in YYYY-MM form.
      - pattern: `^[0-9]{4}-(0[1-9]|1[0-2])$`
    - `net_usd_microcents` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.statements.net_usd_microcents`; integer, required) — Publisher's share for the month, after the Cloudflare take rate that applied to the usage. A deal with no rate gives the publisher the full gross; zone usage keeps the 30% cut.
      - format: `int64` · minimum: `0`
    - `payout_id` (`pay-per-crawl.getPPUPublisherBalance.response.200.result.statements.payout_id`; string, required, nullable) — Identifier of the active payout containing this statement, or null when it has not entered a payout.
      - pattern: `^[0-9a-f]{32}$`
- `success` (`pay-per-crawl.getPPUPublisherBalance.response.200.success`; boolean, required) — Whether the request succeeded. Always true for this response.
- `result_info` (`pay-per-crawl.getPPUPublisherBalance.response.200.result_info`; object, optional) — Pagination information for the statement list.
  - `cursor` (`pay-per-crawl.getPPUPublisherBalance.response.200.result_info.cursor`; string, required, nullable) — Opaque cursor for the next statement page, or null when this is the last page.
  - `per_page` (`pay-per-crawl.getPPUPublisherBalance.response.200.result_info.per_page`; integer, required) — Maximum number of statements returned in this page.
    - format: `int64`

### 400

A query parameter or cursor was invalid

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

- `errors` (`pay-per-crawl.getPPUPublisherBalance.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherBalance.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherBalance.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherBalance.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherBalance.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherBalance.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherBalance.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherBalance.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUPublisherBalance.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherBalance.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherBalance.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherBalance.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherBalance.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherBalance.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherBalance.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherBalance.response.403.success`; boolean, optional)

### 500

Publisher balance could not be retrieved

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

- `errors` (`pay-per-crawl.getPPUPublisherBalance.response.500.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherBalance.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherBalance.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherBalance.response.500.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherBalance.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherBalance.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherBalance.response.500.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherBalance.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/publisher/balance/methods/get/index.md
