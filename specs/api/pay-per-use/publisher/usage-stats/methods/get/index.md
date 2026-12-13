---
title: "Get pay-per-use usage statistics for a publisher"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get pay-per-use usage statistics for a publisher

Path: API Reference › Pay Per Use › Publisher › Usage Stats

`GET /accounts/{account_id}/pay-per-use/publisher/usage-stats`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/publisher/usage-stats`

Returns publisher usage reported by buyers under deals over an explicit UTC range of at most 90 days, grouped by buyer and price agreement, plus the publisher's account-wide billable accumulated and incoming earnings. Ranges up to and including 7 days use hourly data points; longer ranges use daily data points. Buyers and their data points are paginated, while totals cover every buyer in the range. The balance buckets are not affected by the range or buyer filter.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.getPPUPublisherUsageStats.path.account_id`; string, required) — account id

## Query parameters

- `since` (`pay-per-crawl.getPPUPublisherUsageStats.query.since`; string, required) — Requested inclusive beginning of the statistics range as an RFC3339 timestamp.
  - format: `date-time`
- `until` (`pay-per-crawl.getPPUPublisherUsageStats.query.until`; string, required) — Requested exclusive end of the statistics range as an RFC3339 timestamp.
  - format: `date-time`
- `buyer_id` (`pay-per-crawl.getPPUPublisherUsageStats.query.buyer_id`; string, optional) — Reports only this buyer, totals included.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `page` (`pay-per-crawl.getPPUPublisherUsageStats.query.page`; integer, optional) — Page number.
  - minimum: `1` · default: `1`
- `per_page` (`pay-per-crawl.getPPUPublisherUsageStats.query.per_page`; integer, optional) — Results per page.
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf pay-per-use publisher usage-stats get \
    --since <since> \
    --until <until>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/publisher/usage-stats \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "since=$SINCE" \
    --url-query "until=$UNTIL"
```

## Responses

### 200

Publisher usage statistics returned successfully

#### Example

```json
{
  "result": {
    "accumulated": {
      "amount_usd_microcents": 0,
      "since": "2019-08-24T14:15:22Z"
    },
    "buyers": [
      {
        "total_price_usd_microcents": 0,
        "unit_count": 0,
        "usage_count": 0,
        "buyer_id": "string",
        "buyer_name": "string",
        "prices": [
          {
            "total_price_usd_microcents": 0,
            "unit_count": 0,
            "usage_count": 0,
            "agreement_id": "string",
            "deal_id": "string",
            "labels": [
              "string"
            ]
          }
        ]
      }
    ],
    "data": [
      {
        "total_price_usd_microcents": 0,
        "unit_count": 0,
        "usage_count": 0,
        "agreement_id": "string",
        "buyer_id": "string",
        "period_start": "2019-08-24T14:15:22Z"
      }
    ],
    "incoming": {
      "amount_usd_microcents": 0
    },
    "interval": "hour",
    "last_updated_at": "2019-08-24T14:15:22Z",
    "since": "2019-08-24T14:15:22Z",
    "totals": {
      "total_price_usd_microcents": 0,
      "unit_count": 0,
      "usage_count": 0
    },
    "until": "2019-08-24T14:15:22Z"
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

- `result` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result`; object, required) — Publisher usage statistics for the resolved range.
  - `accumulated` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.accumulated`; object, required) — Account-wide billable closed-month earnings not yet assigned to a payout. This is independent of the requested usage range and buyer filter.
    - `amount_usd_microcents` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.accumulated.amount_usd_microcents`; integer, required) — Closed-month publisher earnings not yet assigned to a payout, in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
    - `since` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.accumulated.since`; string, required, nullable) — Start of the period containing accumulated earnings, or null when there are none.
      - format: `date-time`
  - `buyers` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers`; array of unknown, required) — Range-wide usage for the current buyer page, ordered by buyer name and then buyer ID.
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.total_price_usd_microcents`; integer, required) — Full gross value of that usage in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
    - `unit_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.unit_count`; integer, required) — Number of units those events report in the resolved range, across every publisher, which is what they are charged for.
      - format: `int64` · minimum: `0`
    - `usage_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.usage_count`; integer, required) — Number of reported usage events in the resolved range, across every publisher. An event counts once, however many units it reports.
      - format: `int64` · minimum: `0`
    - `buyer_id` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.buyer_id`; string, required) — Identifier of the buyer that reported the usage.
      - pattern: `^[0-9a-f]{32}$`
    - `buyer_name` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.buyer_name`; string, required) — Display name of the buyer.
    - `prices` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.prices`; array of unknown, required) — Range-wide usage grouped by the buyer's price agreements.
      - `total_price_usd_microcents` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.prices.total_price_usd_microcents`; integer, required) — Full gross value of that usage in USD microcents. 1 USD = 100,000,000 microcents.
        - format: `int64` · minimum: `0`
      - `unit_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.prices.unit_count`; integer, required) — Number of units those events report in the resolved range, across every publisher, which is what they are charged for.
        - format: `int64` · minimum: `0`
      - `usage_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.prices.usage_count`; integer, required) — Number of reported usage events in the resolved range, across every publisher. An event counts once, however many units it reports.
        - format: `int64` · minimum: `0`
      - `agreement_id` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.prices.agreement_id`; string, required) — Identifier of the price agreement this usage was charged against.
        - pattern: `^[0-9a-f]{32}$`
      - `deal_id` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.prices.deal_id`; string, required) — Identifier of the deal containing the price agreement.
        - pattern: `^[0-9a-f]{32}$`
      - `labels` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.buyers.prices.labels`; array of string, required) — Labels that describe what the price agreement charges for.
  - `data` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.data`; array of unknown, required) — Sparse time-series data for the buyers on the current page, ordered by period.
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.data.total_price_usd_microcents`; integer, required) — Full gross value of that usage in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
    - `unit_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.data.unit_count`; integer, required) — Number of units those events report in the resolved range, across every publisher, which is what they are charged for.
      - format: `int64` · minimum: `0`
    - `usage_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.data.usage_count`; integer, required) — Number of reported usage events in the resolved range, across every publisher. An event counts once, however many units it reports.
      - format: `int64` · minimum: `0`
    - `agreement_id` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.data.agreement_id`; string, required) — Identifier of the price agreement the usage was charged against.
      - pattern: `^[0-9a-f]{32}$`
    - `buyer_id` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.data.buyer_id`; string, required) — Identifier of the buyer whose usage is represented.
      - pattern: `^[0-9a-f]{32}$`
    - `period_start` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.data.period_start`; string, required) — Inclusive start of the UTC hour or day represented by this data point.
      - format: `date-time`
  - `incoming` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.incoming`; object, required) — Account-wide billable current-month earnings processed by billing and not yet assigned to a payout. This is independent of the requested usage range and buyer filter.
    - `amount_usd_microcents` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.incoming.amount_usd_microcents`; integer, required) — Publisher earnings in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
  - `interval` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.interval`; string, required) — UTC aggregation interval selected from the requested range duration.
    - one of `"hour"`, `"day"`
  - `last_updated_at` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.last_updated_at`; string, required, nullable) — Time the latest included usage-report rollup run finished, or null before the first run completes.
    - format: `date-time`
  - `since` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.since`; string, required) — Inclusive beginning of the resolved range after UTC interval alignment.
    - format: `date-time`
  - `totals` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.totals`; object, required) — Range-wide totals across every buyer, including buyers outside the current page.
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.totals.total_price_usd_microcents`; integer, required) — Full gross value of that usage in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
    - `unit_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.totals.unit_count`; integer, required) — Number of units those events report in the resolved range, across every publisher, which is what they are charged for.
      - format: `int64` · minimum: `0`
    - `usage_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.totals.usage_count`; integer, required) — Number of reported usage events in the resolved range, across every publisher. An event counts once, however many units it reports.
      - format: `int64` · minimum: `0`
  - `until` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result.until`; string, required) — Exclusive end of the resolved range after UTC interval alignment.
    - format: `date-time`
- `success` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.success`; boolean, required) — Whether the request succeeded. Always true for this response.
- `result_info` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result_info`; object, optional) — Pagination information for the buyer list.
  - `count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.getPPUPublisherUsageStats.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.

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

- `errors` (`pay-per-crawl.getPPUPublisherUsageStats.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherUsageStats.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherUsageStats.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherUsageStats.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherUsageStats.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherUsageStats.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherUsageStats.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherUsageStats.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUPublisherUsageStats.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherUsageStats.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherUsageStats.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherUsageStats.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherUsageStats.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherUsageStats.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherUsageStats.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherUsageStats.response.403.success`; boolean, optional)

### 500

Publisher usage statistics could not be retrieved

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

- `errors` (`pay-per-crawl.getPPUPublisherUsageStats.response.500.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUPublisherUsageStats.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUPublisherUsageStats.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUPublisherUsageStats.response.500.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUPublisherUsageStats.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUPublisherUsageStats.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUPublisherUsageStats.response.500.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUPublisherUsageStats.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/publisher/usage-stats/methods/get/index.md
