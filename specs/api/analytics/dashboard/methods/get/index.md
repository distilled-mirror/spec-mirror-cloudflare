---
title: "Get dashboard"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get dashboard

> **Deprecated.**

Path: API Reference › Analytics › Dashboard

`GET /zones/{zone_id}/analytics/dashboard`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/analytics/dashboard`

The dashboard view provides both totals and timeseries data for the given zone and time period across the entire Cloudflare network.

Accepted token permissions (at least one required): `Analytics Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`zone-analytics-(-deprecated)-get-dashboard.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `until` (`zone-analytics-(-deprecated)-get-dashboard.query.until`; any of, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
  - default: `0` · example: `"2015-01-02T12:23:00Z"`
  - any of the following: `string`, `integer`
- `since` (`zone-analytics-(-deprecated)-get-dashboard.query.since`; any of, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
  - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
  - any of the following: `string`, `integer`
- `continuous` (`zone-analytics-(-deprecated)-get-dashboard.query.continuous`; boolean, optional) — When set to true, the API will move the requested time window backward, until it finds a region with completely aggregated data. The API response _may not represent the requested time window_.
  - default: `true`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/analytics/dashboard \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get dashboard response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "timeseries": [
      {
        "bandwidth": {
          "all": 0,
          "cached": 0,
          "content_type": {
            "css": 237421,
            "gif": 1234242,
            "html": 1231290,
            "javascript": 123245,
            "jpeg": 784278
          },
          "country": {
            "AG": 2342483,
            "GI": 984753,
            "US": 123145433
          },
          "ssl": {
            "encrypted": 0,
            "unencrypted": 0
          },
          "ssl_protocols": {
            "TLSv1": 0,
            "TLSv1.1": 0,
            "TLSv1.2": 0,
            "TLSv1.3": 0,
            "none": 0
          },
          "uncached": 0
        },
        "pageviews": {
          "all": 0,
          "search_engine": {
            "baidubot": 1345,
            "bingbot": 5372,
            "googlebot": 35272,
            "pingdom": 13435
          }
        },
        "requests": {
          "all": 0,
          "cached": 0,
          "content_type": {
            "css": 15343,
            "gif": 23178,
            "html": 1234213,
            "javascript": 318236,
            "jpeg": 1982048
          },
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
          "ssl": {
            "encrypted": 0,
            "unencrypted": 0
          },
          "ssl_protocols": {
            "TLSv1": 0,
            "TLSv1.1": 0,
            "TLSv1.2": 0,
            "TLSv1.3": 0,
            "none": 0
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
        "uniques": {
          "all": 0
        },
        "until": "2015-01-02T12:23:00Z"
      }
    ],
    "totals": {
      "bandwidth": {
        "all": 0,
        "cached": 0,
        "content_type": {
          "css": 237421,
          "gif": 1234242,
          "html": 1231290,
          "javascript": 123245,
          "jpeg": 784278
        },
        "country": {
          "AG": 2342483,
          "GI": 984753,
          "US": 123145433
        },
        "ssl": {
          "encrypted": 0,
          "unencrypted": 0
        },
        "ssl_protocols": {
          "TLSv1": 0,
          "TLSv1.1": 0,
          "TLSv1.2": 0,
          "TLSv1.3": 0,
          "none": 0
        },
        "uncached": 0
      },
      "pageviews": {
        "all": 0,
        "search_engine": {
          "baidubot": 1345,
          "bingbot": 5372,
          "googlebot": 35272,
          "pingdom": 13435
        }
      },
      "requests": {
        "all": 0,
        "cached": 0,
        "content_type": {
          "css": 15343,
          "gif": 23178,
          "html": 1234213,
          "javascript": 318236,
          "jpeg": 1982048
        },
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
        "ssl": {
          "encrypted": 0,
          "unencrypted": 0
        },
        "ssl_protocols": {
          "TLSv1": 0,
          "TLSv1.1": 0,
          "TLSv1.2": 0,
          "TLSv1.3": 0,
          "none": 0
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
      "uniques": {
        "all": 0
      },
      "until": "2015-01-02T12:23:00Z"
    }
  },
  "success": true,
  "query": {
    "since": "2015-01-01T12:23:00Z",
    "time_delta": 0,
    "until": "2015-01-02T12:23:00Z"
  }
}
```

- `errors` (`zone-analytics-(-deprecated)-get-dashboard.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-analytics-(-deprecated)-get-dashboard.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-analytics-(-deprecated)-get-dashboard.response.200.errors.message`; string, required)
- `messages` (`zone-analytics-(-deprecated)-get-dashboard.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-analytics-(-deprecated)-get-dashboard.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-analytics-(-deprecated)-get-dashboard.response.200.messages.message`; string, required)
- `result` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result`; object, required) — Totals and timeseries data.
  - `timeseries` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries`; array of object, optional) — Time deltas containing metadata about each bucket of time. The number of buckets (resolution) is determined by the amount of time between the since and until parameters.
    - `bandwidth` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth`; object, optional) — Breakdown of totals for bandwidth in the form of bytes.
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.all`; integer, optional) — The total number of bytes served within the time frame.
      - `cached` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.cached`; integer, optional) — The number of bytes that were cached (and served) by Cloudflare.
      - `content_type` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.content_type`; object, optional) — A variable list of key/value pairs where the key represents the type of content served, and the value is the number in bytes served.
        - example: `{"css":237421,"gif":1234242,"html":1231290,"javascript":123245,"jpeg":784278}`
      - `country` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.country`; object, optional) — A variable list of key/value pairs where the key is a two-digit country code and the value is the number of bytes served to that country.
        - example: `{"AG":2342483,"GI":984753,"US":123145433}`
      - `ssl` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl`; object, optional) — A break down of bytes served over HTTPS.
        - `encrypted` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl.encrypted`; integer, optional) — The number of bytes served over HTTPS.
        - `unencrypted` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl.unencrypted`; integer, optional) — The number of bytes served over HTTP.
      - `ssl_protocols` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl_protocols`; object, optional) — A breakdown of requests by their SSL protocol.
        - `TLSv1` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl_protocols.TLSv1`; integer, optional) — The number of requests served over TLS v1.0.
        - `TLSv1.1` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl_protocols.TLSv1.1`; integer, optional) — The number of requests served over TLS v1.1.
        - `TLSv1.2` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl_protocols.TLSv1.2`; integer, optional) — The number of requests served over TLS v1.2.
        - `TLSv1.3` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl_protocols.TLSv1.3`; integer, optional) — The number of requests served over TLS v1.3.
        - `none` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.ssl_protocols.none`; integer, optional) — The number of requests served over HTTP.
      - `uncached` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.bandwidth.uncached`; integer, optional) — The number of bytes that were fetched and served from the origin server.
    - `pageviews` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.pageviews`; object, optional) — Breakdown of totals for pageviews.
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.pageviews.all`; integer, optional) — The total number of pageviews served within the time range.
      - `search_engine` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.pageviews.search_engine`; object, optional) — A variable list of key/value pairs representing the search engine and number of hits.
        - example: `{"baidubot":1345,"bingbot":5372,"googlebot":35272,"pingdom":13435}`
    - `requests` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests`; object, optional) — Breakdown of totals for requests.
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.all`; integer, optional) — Total number of requests served.
      - `cached` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.cached`; integer, optional) — Total number of cached requests served.
      - `content_type` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.content_type`; object, optional) — A variable list of key/value pairs where the key represents the type of content served, and the value is the number of requests.
        - example: `{"css":15343,"gif":23178,"html":1234213,"javascript":318236,"jpeg":1982048}`
      - `country` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.country`; object, optional) — A variable list of key/value pairs where the key is a two-digit country code and the value is the number of requests served to that country.
        - example: `{"AG":37298,"GI":293846,"US":4181364}`
      - `http_status` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.http_status`; object, optional) — Key/value pairs where the key is a HTTP status code and the value is the number of requests served with that code.
        - example: `{"200":13496983,"301":283,"400":187936,"402":1828,"404":1293}`
      - `ssl` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl`; object, optional) — A break down of requests served over HTTPS.
        - `encrypted` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl.encrypted`; integer, optional) — The number of requests served over HTTPS.
        - `unencrypted` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl.unencrypted`; integer, optional) — The number of requests served over HTTP.
      - `ssl_protocols` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl_protocols`; object, optional) — A breakdown of requests by their SSL protocol.
        - `TLSv1` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl_protocols.TLSv1`; integer, optional) — The number of requests served over TLS v1.0.
        - `TLSv1.1` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl_protocols.TLSv1.1`; integer, optional) — The number of requests served over TLS v1.1.
        - `TLSv1.2` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl_protocols.TLSv1.2`; integer, optional) — The number of requests served over TLS v1.2.
        - `TLSv1.3` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl_protocols.TLSv1.3`; integer, optional) — The number of requests served over TLS v1.3.
        - `none` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.ssl_protocols.none`; integer, optional) — The number of requests served over HTTP.
      - `uncached` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.requests.uncached`; integer, optional) — Total number of requests served from the origin.
    - `since` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
      - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
      - any of the following: `string`, `integer`
    - `threats` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.threats`; object, optional) — Breakdown of totals for threats.
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.threats.all`; integer, optional) — The total number of identifiable threats received over the time frame.
      - `country` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.threats.country`; object, optional) — A list of key/value pairs where the key is a two-digit country code and the value is the number of malicious requests received from that country.
        - example: `{"AU":91,"CN":523423,"US":123}`
      - `type` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.threats.type`; object, optional) — The list of key/value pairs where the key is a threat category and the value is the number of requests.
        - example: `{"hot.ban.unknown":5324,"macro.chl.captchaErr":1341,"macro.chl.jschlErr":5323,"user.ban.ip":123}`
    - `uniques` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.uniques`; object, optional)
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.uniques.all`; integer, optional) — Total number of unique IP addresses within the time range.
    - `until` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.timeseries.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
      - default: `0` · example: `"2015-01-02T12:23:00Z"`
      - any of the following: `string`, `integer`
  - `totals` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals`; object, optional) — Breakdown of totals by data type.
    - `bandwidth` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth`; object, optional) — Breakdown of totals for bandwidth in the form of bytes.
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.all`; integer, optional) — The total number of bytes served within the time frame.
      - `cached` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.cached`; integer, optional) — The number of bytes that were cached (and served) by Cloudflare.
      - `content_type` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.content_type`; object, optional) — A variable list of key/value pairs where the key represents the type of content served, and the value is the number in bytes served.
        - example: `{"css":237421,"gif":1234242,"html":1231290,"javascript":123245,"jpeg":784278}`
      - `country` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.country`; object, optional) — A variable list of key/value pairs where the key is a two-digit country code and the value is the number of bytes served to that country.
        - example: `{"AG":2342483,"GI":984753,"US":123145433}`
      - `ssl` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl`; object, optional) — A break down of bytes served over HTTPS.
        - `encrypted` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl.encrypted`; integer, optional) — The number of bytes served over HTTPS.
        - `unencrypted` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl.unencrypted`; integer, optional) — The number of bytes served over HTTP.
      - `ssl_protocols` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl_protocols`; object, optional) — A breakdown of requests by their SSL protocol.
        - `TLSv1` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl_protocols.TLSv1`; integer, optional) — The number of requests served over TLS v1.0.
        - `TLSv1.1` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl_protocols.TLSv1.1`; integer, optional) — The number of requests served over TLS v1.1.
        - `TLSv1.2` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl_protocols.TLSv1.2`; integer, optional) — The number of requests served over TLS v1.2.
        - `TLSv1.3` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl_protocols.TLSv1.3`; integer, optional) — The number of requests served over TLS v1.3.
        - `none` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.ssl_protocols.none`; integer, optional) — The number of requests served over HTTP.
      - `uncached` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.bandwidth.uncached`; integer, optional) — The number of bytes that were fetched and served from the origin server.
    - `pageviews` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.pageviews`; object, optional) — Breakdown of totals for pageviews.
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.pageviews.all`; integer, optional) — The total number of pageviews served within the time range.
      - `search_engine` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.pageviews.search_engine`; object, optional) — A variable list of key/value pairs representing the search engine and number of hits.
        - example: `{"baidubot":1345,"bingbot":5372,"googlebot":35272,"pingdom":13435}`
    - `requests` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests`; object, optional) — Breakdown of totals for requests.
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.all`; integer, optional) — Total number of requests served.
      - `cached` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.cached`; integer, optional) — Total number of cached requests served.
      - `content_type` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.content_type`; object, optional) — A variable list of key/value pairs where the key represents the type of content served, and the value is the number of requests.
        - example: `{"css":15343,"gif":23178,"html":1234213,"javascript":318236,"jpeg":1982048}`
      - `country` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.country`; object, optional) — A variable list of key/value pairs where the key is a two-digit country code and the value is the number of requests served to that country.
        - example: `{"AG":37298,"GI":293846,"US":4181364}`
      - `http_status` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.http_status`; object, optional) — Key/value pairs where the key is a HTTP status code and the value is the number of requests served with that code.
        - example: `{"200":13496983,"301":283,"400":187936,"402":1828,"404":1293}`
      - `ssl` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl`; object, optional) — A break down of requests served over HTTPS.
        - `encrypted` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl.encrypted`; integer, optional) — The number of requests served over HTTPS.
        - `unencrypted` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl.unencrypted`; integer, optional) — The number of requests served over HTTP.
      - `ssl_protocols` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl_protocols`; object, optional) — A breakdown of requests by their SSL protocol.
        - `TLSv1` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl_protocols.TLSv1`; integer, optional) — The number of requests served over TLS v1.0.
        - `TLSv1.1` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl_protocols.TLSv1.1`; integer, optional) — The number of requests served over TLS v1.1.
        - `TLSv1.2` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl_protocols.TLSv1.2`; integer, optional) — The number of requests served over TLS v1.2.
        - `TLSv1.3` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl_protocols.TLSv1.3`; integer, optional) — The number of requests served over TLS v1.3.
        - `none` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.ssl_protocols.none`; integer, optional) — The number of requests served over HTTP.
      - `uncached` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.requests.uncached`; integer, optional) — Total number of requests served from the origin.
    - `since` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
      - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
      - any of the following: `string`, `integer`
    - `threats` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.threats`; object, optional) — Breakdown of totals for threats.
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.threats.all`; integer, optional) — The total number of identifiable threats received over the time frame.
      - `country` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.threats.country`; object, optional) — A list of key/value pairs where the key is a two-digit country code and the value is the number of malicious requests received from that country.
        - example: `{"AU":91,"CN":523423,"US":123}`
      - `type` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.threats.type`; object, optional) — The list of key/value pairs where the key is a threat category and the value is the number of requests.
        - example: `{"hot.ban.unknown":5324,"macro.chl.captchaErr":1341,"macro.chl.jschlErr":5323,"user.ban.ip":123}`
    - `uniques` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.uniques`; object, optional)
      - `all` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.uniques.all`; integer, optional) — Total number of unique IP addresses within the time range.
    - `until` (`zone-analytics-(-deprecated)-get-dashboard.response.200.result.totals.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
      - default: `0` · example: `"2015-01-02T12:23:00Z"`
      - any of the following: `string`, `integer`
- `success` (`zone-analytics-(-deprecated)-get-dashboard.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `query` (`zone-analytics-(-deprecated)-get-dashboard.response.200.query`; object, optional) — The exact parameters/timestamps the analytics service used to return data.
  - `since` (`zone-analytics-(-deprecated)-get-dashboard.response.200.query.since`; zone-analytics-api\_since, optional) — The (inclusive) beginning of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. At this point in time, it cannot exceed a time in the past greater than one year. Ranges that the Cloudflare web application provides will provide the following period length for each point: - Last 60 minutes (from -59 to -1): 1 minute resolution - Last 7 hours (from -419 to -60): 15 minutes resolution - Last 15 hours (from -899 to -420): 30 minutes resolution - Last 72 hours (from -4320 to -900): 1 hour resolution - Older than 3 days (-525600 to -4320): 1 day resolution.
    - default: `-10080` · example: `"2015-01-01T12:23:00Z"`
    - any of the following: `string`, `integer`
  - `time_delta` (`zone-analytics-(-deprecated)-get-dashboard.response.200.query.time_delta`; integer, optional) — The amount of time (in minutes) that each data point in the timeseries represents. The granularity of the time-series returned (e.g. each bucket in the time series representing 1-minute vs 1-day) is calculated by the API based on the time-range provided to the API.
  - `until` (`zone-analytics-(-deprecated)-get-dashboard.response.200.query.until`; zone-analytics-api\_until, optional) — The (exclusive) end of the requested time frame. This value can be a negative integer representing the number of minutes in the past relative to time the request is made, or can be an absolute timestamp that conforms to RFC 3339. If omitted, the time of the request is used.
    - default: `0` · example: `"2015-01-02T12:23:00Z"`
    - any of the following: `string`, `integer`

### 4XX

Get dashboard response failure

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

- `errors` (`zone-analytics-(-deprecated)-get-dashboard.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-analytics-(-deprecated)-get-dashboard.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-analytics-(-deprecated)-get-dashboard.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-analytics-(-deprecated)-get-dashboard.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/analytics/dashboard/methods/get/index.md
