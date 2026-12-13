---
title: "Get pay-per-use usage statistics"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get pay-per-use usage statistics

Path: API Reference › Pay Per Use › Usage Stats

`GET /{account_or_zone}/{account_or_zone_id}/pay-per-use/usage-stats`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/pay-per-use/usage-stats`

Returns reported usage and the full gross value across all Pay Per Use zones and publisher usage for a publisher account or zone over an explicit UTC range of at most 90 days, summed by buyer. Ranges up to and including 7 days use hourly data points; longer ranges use daily data points. Both bounds are rounded down to the selected UTC interval. Empty periods are omitted. Buyers and their data points are paginated, while totals cover every buyer in the range.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`pay-per-crawl.getPPUUsageStats.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`pay-per-crawl.getPPUUsageStats.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.

## Query parameters

- `since` (`pay-per-crawl.getPPUUsageStats.query.since`; string, required) — Requested inclusive beginning of the statistics range as an RFC3339 timestamp. Rounded down to the selected UTC interval.
  - format: `date-time`
- `until` (`pay-per-crawl.getPPUUsageStats.query.until`; string, required) — Requested exclusive end of the statistics range as an RFC3339 timestamp. Rounded down to the selected UTC interval. The requested duration from since cannot exceed 90 days.
  - format: `date-time`
- `page` (`pay-per-crawl.getPPUUsageStats.query.page`; integer, optional) — Page number.
  - minimum: `1` · default: `1`
- `per_page` (`pay-per-crawl.getPPUUsageStats.query.per_page`; integer, optional) — Results per page.
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf pay-per-use usage-stats get-account \
    --since <since> \
    --until <until>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/pay-per-use/usage-stats \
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
    "buyers": [
      {
        "operator_id": "stringstringstringstringstringst",
        "operator_name": "string",
        "total_price_usd_microcents": 1,
        "unit_count": 1,
        "usage_count": 1
      }
    ],
    "data": [
      {
        "operator_id": "stringstringstringstringstringst",
        "operator_name": "string",
        "period_start": "2019-08-24T14:15:22Z",
        "total_price_usd_microcents": 1,
        "unit_count": 1,
        "usage_count": 1
      }
    ],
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

- `result` (`pay-per-crawl.getPPUUsageStats.response.200.result`; object, required)
  - `buyers` (`pay-per-crawl.getPPUUsageStats.response.200.result.buyers`; array of object, required) — Range-wide usage and gross value totals for the current buyer page, ordered by buyer name and operator ID.
    - `operator_id` (`pay-per-crawl.getPPUUsageStats.response.200.result.buyers.operator_id`; string, required) — Stable identifier for the buyer.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
    - `operator_name` (`pay-per-crawl.getPPUUsageStats.response.200.result.buyers.operator_name`; string, required)
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUUsageStats.response.200.result.buyers.total_price_usd_microcents`; integer, required) — Full gross value attributed to this buyer over the resolved range before the publisher revenue share.
      - format: `int64` · minimum: `1`
    - `unit_count` (`pay-per-crawl.getPPUUsageStats.response.200.result.buyers.unit_count`; integer, required) — Number of units attributed to this buyer over the resolved range.
      - format: `int64` · minimum: `1`
    - `usage_count` (`pay-per-crawl.getPPUUsageStats.response.200.result.buyers.usage_count`; integer, required) — Number of reported usage events attributed to this buyer over the resolved range. An event counts once, however many units it reports.
      - format: `int64` · minimum: `1`
  - `data` (`pay-per-crawl.getPPUUsageStats.response.200.result.data`; array of object, required) — Sparse time-series data for buyers on the current page.
    - `operator_id` (`pay-per-crawl.getPPUUsageStats.response.200.result.data.operator_id`; string, required) — Stable identifier for the buyer represented by this data point.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-f]{32}$`
    - `operator_name` (`pay-per-crawl.getPPUUsageStats.response.200.result.data.operator_name`; string, required)
    - `period_start` (`pay-per-crawl.getPPUUsageStats.response.200.result.data.period_start`; string, required) — Inclusive start of the UTC hour or day represented by this data point.
      - format: `date-time`
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUUsageStats.response.200.result.data.total_price_usd_microcents`; integer, required) — Full gross value of this data point in USD microcents before the publisher revenue share.
      - format: `int64` · minimum: `1`
    - `unit_count` (`pay-per-crawl.getPPUUsageStats.response.200.result.data.unit_count`; integer, required) — Number of units represented by this data point.
      - format: `int64` · minimum: `1`
    - `usage_count` (`pay-per-crawl.getPPUUsageStats.response.200.result.data.usage_count`; integer, required)
      - format: `int64` · minimum: `1`
  - `interval` (`pay-per-crawl.getPPUUsageStats.response.200.result.interval`; string, required) — UTC aggregation interval selected from the requested range duration.
    - one of `"hour"`, `"day"`
  - `last_updated_at` (`pay-per-crawl.getPPUUsageStats.response.200.result.last_updated_at`; string, required, nullable) — Time the latest included usage-report rollup run finished, or null before the first run completes.
    - format: `date-time`
  - `since` (`pay-per-crawl.getPPUUsageStats.response.200.result.since`; string, required) — Inclusive beginning of the resolved range after UTC interval alignment.
    - format: `date-time`
  - `totals` (`pay-per-crawl.getPPUUsageStats.response.200.result.totals`; object, required)
    - `total_price_usd_microcents` (`pay-per-crawl.getPPUUsageStats.response.200.result.totals.total_price_usd_microcents`; integer, required) — Full gross value of reported usage in USD microcents before the publisher revenue share. 1 USD = 100,000,000 microcents.
      - format: `int64` · minimum: `0`
    - `unit_count` (`pay-per-crawl.getPPUUsageStats.response.200.result.totals.unit_count`; integer, required) — Number of units reported by those usage events. A zone usage event contributes one unit.
      - format: `int64` · minimum: `0`
    - `usage_count` (`pay-per-crawl.getPPUUsageStats.response.200.result.totals.usage_count`; integer, required) — Number of reported usage events in the selected window. An event counts once, however many units it reports.
      - format: `int64` · minimum: `0`
  - `until` (`pay-per-crawl.getPPUUsageStats.response.200.result.until`; string, required) — Exclusive end of the resolved range after UTC interval alignment.
    - format: `date-time`
- `success` (`pay-per-crawl.getPPUUsageStats.response.200.success`; boolean, required)
- `result_info` (`pay-per-crawl.getPPUUsageStats.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.getPPUUsageStats.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.getPPUUsageStats.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.getPPUUsageStats.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.getPPUUsageStats.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.getPPUUsageStats.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.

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

- `errors` (`pay-per-crawl.getPPUUsageStats.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUUsageStats.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUUsageStats.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUUsageStats.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUUsageStats.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUUsageStats.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUUsageStats.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUUsageStats.response.400.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUUsageStats.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUUsageStats.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUUsageStats.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUUsageStats.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUUsageStats.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUUsageStats.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUUsageStats.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUUsageStats.response.403.success`; boolean, optional)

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

- `errors` (`pay-per-crawl.getPPUUsageStats.response.500.errors`; array of object, optional)
  - `code` (`pay-per-crawl.getPPUUsageStats.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.getPPUUsageStats.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.getPPUUsageStats.response.500.errors.error`; string, optional)
  - `source` (`pay-per-crawl.getPPUUsageStats.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.getPPUUsageStats.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.getPPUUsageStats.response.500.result`; object, optional, nullable)
- `success` (`pay-per-crawl.getPPUUsageStats.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/usage-stats/methods/get-account/index.md
