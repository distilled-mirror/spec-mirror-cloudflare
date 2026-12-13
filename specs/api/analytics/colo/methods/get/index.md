---
title: "Get analytics by Co-locations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get analytics by Co-locations

> **Deprecated.**

Path: API Reference › Analytics › Colo

`GET /zones/{zone_id}/analytics/colos`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/analytics/colos`

This view provides a breakdown of analytics data by datacenter. Note: This is available to Enterprise customers only.

Accepted token permissions (at least one required): `Analytics Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `until` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.query.until`; any of, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
  - default: `0` · example: `"2015-01-02T12:23:00Z"`
  - any of the following: `string`, `integer`
- `since` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.query.since`; any of, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
  - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
  - any of the following: `string`, `integer`
- `continuous` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.query.continuous`; boolean, optional) — When set to true, the API will move the requested time window backward, until it finds a region with completely aggregated data. The API response _may not represent the requested time window_.
  - default: `true`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/analytics/colos \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get analytics by Co-locations response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "colo_id": "SFO",
      "timeseries": [
        {
          "bandwidth": {
            "all": 0,
            "cached": 0,
            "uncached": 0
          },
          "requests": {
            "all": 0,
            "cached": 0,
            "country": {
              "AG": 37298,
              "GI": 293846,
              "US": 4181364
            },
            "http_status": {
              "200": 13496983,
              "301": 283,
              "400": 187936,
              "402": 1828,
              "404": 1293
            },
            "uncached": 0
          },
          "since": "2015-01-01T12:23:00Z",
          "threats": {
            "all": 0,
            "country": {
              "AU": 91,
              "CN": 523423,
              "US": 123
            },
            "type": {
              "hot.ban.unknown": 5324,
              "macro.chl.captchaErr": 1341,
              "macro.chl.jschlErr": 5323,
              "user.ban.ip": 123
            }
          },
          "until": "2015-01-02T12:23:00Z"
        }
      ],
      "totals": {
        "bandwidth": {
          "all": 0,
          "cached": 0,
          "uncached": 0
        },
        "requests": {
          "all": 0,
          "cached": 0,
          "country": {
            "AG": 37298,
            "GI": 293846,
            "US": 4181364
          },
          "http_status": {
            "200": 13496983,
            "301": 283,
            "400": 187936,
            "402": 1828,
            "404": 1293
          },
          "uncached": 0
        },
        "since": "2015-01-01T12:23:00Z",
        "threats": {
          "all": 0,
          "country": {
            "AU": 91,
            "CN": 523423,
            "US": 123
          },
          "type": {
            "hot.ban.unknown": 5324,
            "macro.chl.captchaErr": 1341,
            "macro.chl.jschlErr": 5323,
            "user.ban.ip": 123
          }
        },
        "until": "2015-01-02T12:23:00Z"
      }
    }
  ],
  "success": true,
  "query": {
    "since": "2015-01-01T12:23:00Z",
    "time_delta": 0,
    "until": "2015-01-02T12:23:00Z"
  }
}
```

- `errors` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.errors.message`; string, required)
- `messages` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.messages.message`; string, required)
- `result` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result`; array of object, required) — A breakdown of all dashboard analytics data by co-locations. This is limited to Enterprise zones only.
  - `colo_id` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.colo_id`; string, optional) — The airport code identifer for the co-location.
    - example: `"SFO"`
  - `timeseries` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries`; array of object, optional) — Time deltas containing metadata about each bucket of time. The number of buckets (resolution) is determined by the amount of time between the since and until parameters.
    - `bandwidth` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.bandwidth`; object, optional) — Breakdown of totals for bandwidth in the form of bytes.
      - `all` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.bandwidth.all`; integer, optional) — The total number of bytes served within the time frame.
      - `cached` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.bandwidth.cached`; integer, optional) — The number of bytes that were cached (and served) by Cloudflare.
      - `uncached` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.bandwidth.uncached`; integer, optional) — The number of bytes that were fetched and served from the origin server.
    - `requests` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.requests`; object, optional) — Breakdown of totals for requests.
      - `all` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.requests.all`; integer, optional) — Total number of requests served.
      - `cached` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.requests.cached`; integer, optional) — Total number of cached requests served.
      - `country` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.requests.country`; object, optional) — Key/value pairs where the key is a two-digit country code and the value is the number of requests served to that country.
        - example: `{"AG":37298,"GI":293846,"US":4181364}`
      - `http_status` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.requests.http_status`; object, optional) — A variable list of key/value pairs where the key is a HTTP status code and the value is the number of requests with that code served.
        - example: `{"200":13496983,"301":283,"400":187936,"402":1828,"404":1293}`
      - `uncached` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.requests.uncached`; integer, optional) — Total number of requests served from the origin.
    - `since` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
      - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
      - any of the following: `string`, `integer`
    - `threats` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.threats`; object, optional) — Breakdown of totals for threats.
      - `all` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.threats.all`; integer, optional) — The total number of identifiable threats received over the time frame.
      - `country` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.threats.country`; object, optional) — A list of key/value pairs where the key is a two-digit country code and the value is the number of malicious requests received from that country.
        - example: `{"AU":91,"CN":523423,"US":123}`
      - `type` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.threats.type`; object, optional) — The list of key/value pairs where the key is a threat category and the value is the number of requests.
        - example: `{"hot.ban.unknown":5324,"macro.chl.captchaErr":1341,"macro.chl.jschlErr":5323,"user.ban.ip":123}`
    - `until` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.timeseries.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
      - default: `0` · example: `"2015-01-02T12:23:00Z"`
      - any of the following: `string`, `integer`
  - `totals` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals`; object, optional) — Breakdown of totals by data type.
    - `bandwidth` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.bandwidth`; object, optional) — Breakdown of totals for bandwidth in the form of bytes.
      - `all` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.bandwidth.all`; integer, optional) — The total number of bytes served within the time frame.
      - `cached` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.bandwidth.cached`; integer, optional) — The number of bytes that were cached (and served) by Cloudflare.
      - `uncached` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.bandwidth.uncached`; integer, optional) — The number of bytes that were fetched and served from the origin server.
    - `requests` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.requests`; object, optional) — Breakdown of totals for requests.
      - `all` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.requests.all`; integer, optional) — Total number of requests served.
      - `cached` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.requests.cached`; integer, optional) — Total number of cached requests served.
      - `country` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.requests.country`; object, optional) — Key/value pairs where the key is a two-digit country code and the value is the number of requests served to that country.
        - example: `{"AG":37298,"GI":293846,"US":4181364}`
      - `http_status` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.requests.http_status`; object, optional) — A variable list of key/value pairs where the key is a HTTP status code and the value is the number of requests with that code served.
        - example: `{"200":13496983,"301":283,"400":187936,"402":1828,"404":1293}`
      - `uncached` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.requests.uncached`; integer, optional) — Total number of requests served from the origin.
    - `since` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
      - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
      - any of the following: `string`, `integer`
    - `threats` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.threats`; object, optional) — Breakdown of totals for threats.
      - `all` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.threats.all`; integer, optional) — The total number of identifiable threats received over the time frame.
      - `country` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.threats.country`; object, optional) — A list of key/value pairs where the key is a two-digit country code and the value is the number of malicious requests received from that country.
        - example: `{"AU":91,"CN":523423,"US":123}`
      - `type` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.threats.type`; object, optional) — The list of key/value pairs where the key is a threat category and the value is the number of requests.
        - example: `{"hot.ban.unknown":5324,"macro.chl.captchaErr":1341,"macro.chl.jschlErr":5323,"user.ban.ip":123}`
    - `until` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.result.totals.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
      - default: `0` · example: `"2015-01-02T12:23:00Z"`
      - any of the following: `string`, `integer`
- `success` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `query` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.query`; object, optional) — The exact parameters/timestamps the analytics service used to return data.
  - `since` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.query.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
    - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
    - any of the following: `string`, `integer`
  - `time_delta` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.query.time_delta`; integer, optional) — The amount of time (in minutes) that each data point in the timeseries represents. The granularity of the time-series returned (e.g. each bucket in the time series representing 1-minute vs 1-day) is calculated by the API based on the time-range provided to the API.
  - `until` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.200.query.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
    - default: `0` · example: `"2015-01-02T12:23:00Z"`
    - any of the following: `string`, `integer`

### 4XX

Get analytics by Co-locations response failure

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

- `errors` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-analytics-(-deprecated)-get-analytics-by-co-locations.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/analytics/colo/methods/get/index.md
