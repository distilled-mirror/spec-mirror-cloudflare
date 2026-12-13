---
title: "Get user analytics dashboard"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get user analytics dashboard

> **Deprecated.**

Path: API Reference › User › Analytics › Dashboard

`GET /user/analytics/dashboard`

URL: `https://api.cloudflare.com/client/v4/user/analytics/dashboard`

The user analytics dashboard provides totals and timeseries data aggregated
across all zones owned by the authenticated user for the given time period.
Only zones for which the user has the `#analytics:read` permission are included.

This endpoint is deprecated. Please use the GraphQL Analytics API instead:
https://developers.cloudflare.com/analytics/graphql-api/

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Query parameters

- `since` (`user-analytics-get-dashboard.query.since`; any of, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
  - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
  - any of the following: `string`, `integer`
- `until` (`user-analytics-get-dashboard.query.until`; any of, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
  - default: `0` · example: `"2015-01-02T12:23:00Z"`
  - any of the following: `string`, `integer`
- `continuous` (`user-analytics-get-dashboard.query.continuous`; boolean, optional) — When set to true, the API will move the requested time window backward, until it finds a region with completely aggregated data. The API response _may not represent the requested time window_.
  - default: `true`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/analytics/dashboard \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get user analytics dashboard response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "query": {
    "since": "2015-01-01T12:23:00Z",
    "until": "2015-01-02T12:23:00Z"
  },
  "result": [
    {
      "timeseries": [
        {
          "bandwidth": {
            "all": 190290,
            "cached": 97717,
            "uncached": 92573
          },
          "requests": {
            "all": 51440
          },
          "since": "2015-01-01T12:23:00Z",
          "until": "2015-01-01T13:23:00Z"
        }
      ],
      "totals": {
        "bandwidth": {
          "all": 4567890,
          "cached": 2345678,
          "uncached": 2222212
        },
        "requests": {
          "all": 1234567
        },
        "since": "2015-01-01T12:23:00Z",
        "until": "2015-01-02T12:23:00Z"
      },
      "zone_id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ],
  "success": true
}
```

- `errors` (`user-analytics-get-dashboard.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-analytics-get-dashboard.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-analytics-get-dashboard.response.200.errors.message`; string, required)
- `messages` (`user-analytics-get-dashboard.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-analytics-get-dashboard.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-analytics-get-dashboard.response.200.messages.message`; string, required)
- `result` (`user-analytics-get-dashboard.response.200.result`; array of object, required) — Per-zone analytics data for all zones accessible to the user.
  - `timeseries` (`user-analytics-get-dashboard.response.200.result.timeseries`; array of object, optional) — Time deltas containing analytics data for each bucket. The number of buckets (resolution) is determined by the time range between since and until.
    - `bandwidth` (`user-analytics-get-dashboard.response.200.result.timeseries.bandwidth`; object, optional) — Breakdown of bandwidth totals for a time period, in bytes.
      - `all` (`user-analytics-get-dashboard.response.200.result.timeseries.bandwidth.all`; integer, optional) — The total number of bytes served.
        - example: `190290`
      - `cached` (`user-analytics-get-dashboard.response.200.result.timeseries.bandwidth.cached`; integer, optional) — The number of bytes served from cache.
        - example: `97717`
      - `uncached` (`user-analytics-get-dashboard.response.200.result.timeseries.bandwidth.uncached`; integer, optional) — The number of bytes served from the origin.
        - example: `92573`
    - `requests` (`user-analytics-get-dashboard.response.200.result.timeseries.requests`; object, optional) — Breakdown of request totals for a time period.
      - `all` (`user-analytics-get-dashboard.response.200.result.timeseries.requests.all`; integer, optional) — Total number of requests served.
        - example: `51440`
    - `since` (`user-analytics-get-dashboard.response.200.result.timeseries.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
      - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
      - any of the following: `string`, `integer`
    - `until` (`user-analytics-get-dashboard.response.200.result.timeseries.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
      - default: `0` · example: `"2015-01-02T12:23:00Z"`
      - any of the following: `string`, `integer`
  - `totals` (`user-analytics-get-dashboard.response.200.result.totals`; object, optional) — Analytics data for a single time period bucket.
    - `bandwidth` (`user-analytics-get-dashboard.response.200.result.totals.bandwidth`; object, optional) — Breakdown of bandwidth totals for a time period, in bytes.
      - `all` (`user-analytics-get-dashboard.response.200.result.totals.bandwidth.all`; integer, optional) — The total number of bytes served.
        - example: `190290`
      - `cached` (`user-analytics-get-dashboard.response.200.result.totals.bandwidth.cached`; integer, optional) — The number of bytes served from cache.
        - example: `97717`
      - `uncached` (`user-analytics-get-dashboard.response.200.result.totals.bandwidth.uncached`; integer, optional) — The number of bytes served from the origin.
        - example: `92573`
    - `requests` (`user-analytics-get-dashboard.response.200.result.totals.requests`; object, optional) — Breakdown of request totals for a time period.
      - `all` (`user-analytics-get-dashboard.response.200.result.totals.requests.all`; integer, optional) — Total number of requests served.
        - example: `51440`
    - `since` (`user-analytics-get-dashboard.response.200.result.totals.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
      - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
      - any of the following: `string`, `integer`
    - `until` (`user-analytics-get-dashboard.response.200.result.totals.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
      - default: `0` · example: `"2015-01-02T12:23:00Z"`
      - any of the following: `string`, `integer`
  - `zone_id` (`user-analytics-get-dashboard.response.200.result.zone_id`; string, optional) — The zone identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `success` (`user-analytics-get-dashboard.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `query` (`user-analytics-get-dashboard.response.200.query`; object, optional) — The exact parameters/timestamps the analytics service used to return data.
  - `since` (`user-analytics-get-dashboard.response.200.query.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
    - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
    - any of the following: `string`, `integer`
  - `time_delta` (`user-analytics-get-dashboard.response.200.query.time_delta`; integer, optional) — The amount of time (in minutes) that each data point in the timeseries represents. The granularity of the time-series returned (e.g. each bucket in the time series representing 1-minute vs 1-day) is calculated by the API based on the time-range provided to the API.
  - `until` (`user-analytics-get-dashboard.response.200.query.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
    - default: `0` · example: `"2015-01-02T12:23:00Z"`
    - any of the following: `string`, `integer`

### 4XX

Get user analytics dashboard response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`user-analytics-get-dashboard.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-analytics-get-dashboard.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-analytics-get-dashboard.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-analytics-get-dashboard.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/analytics/dashboard/methods/get/index.md
