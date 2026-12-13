---
title: "Get pay-per-use usage statistics for a buyer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get pay-per-use usage statistics for a buyer

Path: API Reference › Pay Per Use › Buyer › Usage Stats

`GET /accounts/{account_id}/pay-per-use/buyer/usage-stats`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/buyer/usage-stats`

Returns the usage the requesting buyer reported against its deals with publishers, and its full gross value, over an explicit UTC range of at most 90 days, grouped by publisher and price agreement. Usage of domains returned by the enabled domains endpoint is not included. Ranges up to and including 7 days use hourly data points; longer ranges use daily data points. Because source data is aggregated hourly, both requested bounds are rounded down to the selected UTC interval and the resolved bounds are returned in the response. The resolved range must contain at least one complete interval. Empty periods are omitted. usage_count counts reported events and unit_count the units they report, which is what they are charged for. Publishers and their data points are paginated, while totals cover every publisher in the range. The account needs the pay-per-use operator entitlement; a buyer without usage gets empty lists.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-crawl.getPPUBuyerUsageStats.path.account_id`; string, required) — account id

## Query parameters

- `since` (`pay-per-crawl.getPPUBuyerUsageStats.query.since`; string, required) — Requested inclusive beginning of the statistics range as an RFC3339 timestamp. Rounded down to the selected UTC interval.
  - format: `date-time`
- `until` (`pay-per-crawl.getPPUBuyerUsageStats.query.until`; string, required) — Requested exclusive end of the statistics range as an RFC3339 timestamp. Rounded down to the selected UTC interval. The requested duration from since cannot exceed 90 days.
  - format: `date-time`
- `publisher_id` (`pay-per-crawl.getPPUBuyerUsageStats.query.publisher_id`; string, optional) — Reports only this publisher, totals included. A publisher the buyer has no usage of gives an empty result.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
- `page` (`pay-per-crawl.getPPUBuyerUsageStats.query.page`; integer, optional) — Page number.
  - minimum: `1` · default: `1`
- `per_page` (`pay-per-crawl.getPPUBuyerUsageStats.query.per_page`; integer, optional) — Results per page.
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf pay-per-use buyer usage-stats get \
    --since <since> \
    --until <until>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/buyer/usage-stats \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "since=$SINCE" \
    --url-query "until=$UNTIL"
```

## Responses

### 200

Usage statistics returned successfully

#### Example

```json
{
  "result": {
    "data": [
      {
        "agreement_id": "stringstringstringstringstringst",
        "period_start": "2019-08-24T14:15:22Z",
        "publisher_id": "stringstringstringstringstringst",
        "total_price_usd_microcents": 1,
        "unit_count": 1,
        "usage_count": 1
      }
    ],
    "interval": "hour",
    "last_updated_at": "2019-08-24T14:15:22Z",
    "publishers": [
      {
        "prices": [
          {
            "agreement_id": "stringstringstringstringstringst",
            "deal_id": "stringstringstringstringstringst",
            "labels": [
              "string"
            ],
            "total_price_usd_microcents": 1,
            "unit_count": 1,
            "usage_count": 1
          }
        ],
        "publisher_id": "stringstringstringstringstringst",
        "publisher_name": "string",
        "total_price_usd_microcents": 1,
        "unit_count": 1,
        "usage_count": 1
      }
    ],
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

- `result` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result`; object, required)
  - `data` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.data`; array of object, required) — Sparse time-series data for the publishers on the current page, ordered by period.
    - `agreement_id` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.data.agreement_id`; string, required) — Identifier of the price agreement the usage was charged against.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
    - `period_start` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.data.period_start`; string, required) — Inclusive start of the UTC hour or day represented by this data point.
      - format: `date-time`
    - `publisher_id` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.data.publisher_id`; string, required) — Identifier of the publisher.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.data.total_price_usd_microcents`; integer, required) — Full gross value of that usage in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `1`
    - `unit_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.data.unit_count`; integer, required) — Number of units those events report in this period for this price agreement, which is what they are charged for.
      - format: `int64` · minimum: `1`
    - `usage_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.data.usage_count`; integer, required) — Number of reported usage events in this period for this price agreement. An event counts once, however many units it reports.
      - format: `int64` · minimum: `1`
  - `interval` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.interval`; string, required) — UTC aggregation interval selected from the requested range duration.
    - one of `"hour"`, `"day"`
  - `last_updated_at` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.last_updated_at`; string, required, nullable) — Time the latest included usage-report rollup run finished, or null before the first run completes.
    - format: `date-time`
  - `publishers` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers`; array of object, required) — Range-wide usage for the current publisher page, ordered by publisher name and then publisher ID.
    - `prices` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.prices`; array of object, required) — The price agreements the usage was charged against, by deal and then in the order they were proposed.
      - `agreement_id` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.prices.agreement_id`; string, required) — Identifier of the price agreement, as usage reports name it.
        - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
      - `deal_id` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.prices.deal_id`; string, required) — Identifier of the deal the price agreement belongs to. A replaced deal still reports the usage charged against it.
        - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
      - `labels` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.prices.labels`; array of string, required) — Labels that say what the price agreement prices, such as its content type and its unit, in the order they were proposed. Empty when only a unit the buyer suggested says it, which the deal shows.
        - maxLength: `64` · pattern: `^[a-z][a-z0-9_.-]{0,63}$`
      - `total_price_usd_microcents` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.prices.total_price_usd_microcents`; integer, required) — Full gross value of that usage in USD microcents. 1 USD = 100,000,000 microcents.
        - format: `int64` · minimum: `1`
      - `unit_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.prices.unit_count`; integer, required) — Number of units those events report for this price agreement, which is what they are charged for.
        - format: `int64` · minimum: `1`
      - `usage_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.prices.usage_count`; integer, required) — Number of reported usage events for this price agreement. An event counts once, however many units it reports.
        - format: `int64` · minimum: `1`
    - `publisher_id` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.publisher_id`; string, required) — Identifier of the publisher.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
    - `publisher_name` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.publisher_name`; string, required) — Display name of the publisher.
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.total_price_usd_microcents`; integer, required) — Full gross value of that usage in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `1`
    - `unit_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.unit_count`; integer, required) — Number of units those events report for this publisher, which is what they are charged for.
      - format: `int64` · minimum: `1`
    - `usage_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.publishers.usage_count`; integer, required) — Number of reported usage events for this publisher. An event counts once, however many units it reports.
      - format: `int64` · minimum: `1`
  - `since` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.since`; string, required) — Inclusive beginning of the resolved range after UTC interval alignment.
    - format: `date-time`
  - `totals` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.totals`; object, required)
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.totals.total_price_usd_microcents`; integer, required) — Full gross value of that usage in USD microcents. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
    - `unit_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.totals.unit_count`; integer, required) — Number of units those events report in the resolved range, across every publisher, which is what they are charged for.
      - format: `int64` · minimum: `0`
    - `usage_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.totals.usage_count`; integer, required) — Number of reported usage events in the resolved range, across every publisher. An event counts once, however many units it reports.
      - format: `int64` · minimum: `0`
  - `until` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result.until`; string, required) — Exclusive end of the resolved range after UTC interval alignment.
    - format: `date-time`
- `success` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.success`; boolean, required)
- `result_info` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.getPPUBuyerUsageStats.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.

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

- `errors` (`pay-per-crawl.getPPUBuyerUsageStats.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUBuyerUsageStats.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUBuyerUsageStats.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUBuyerUsageStats.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUBuyerUsageStats.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUBuyerUsageStats.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUBuyerUsageStats.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUBuyerUsageStats.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUBuyerUsageStats.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUBuyerUsageStats.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUBuyerUsageStats.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUBuyerUsageStats.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUBuyerUsageStats.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUBuyerUsageStats.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUBuyerUsageStats.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUBuyerUsageStats.response.403.success`; boolean, optional)

### 500

Usage statistics could not be retrieved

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

- `errors` (`pay-per-crawl.getPPUBuyerUsageStats.response.500.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUBuyerUsageStats.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUBuyerUsageStats.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUBuyerUsageStats.response.500.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUBuyerUsageStats.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUBuyerUsageStats.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUBuyerUsageStats.response.500.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUBuyerUsageStats.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/buyer/usage-stats/methods/get/index.md
