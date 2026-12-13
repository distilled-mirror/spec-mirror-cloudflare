---
title: "Get Rate Limiting Analytics"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Rate Limiting Analytics

> **Deprecated.**

Path: API Reference › Rate Limit Analytics

`GET /zones/{zone_id}/rate_limit_analytics`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/rate_limit_analytics`

Returns rate limiting analytics for a zone over the specified time period.
The time period divides into time segments of a given length. Each segment
contains total action counts and action counts broken down by colo.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Analytics Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`rate-limit-analytics-get-zone-analytics.path.zone_id`; string, required) — Identifier of the zone.
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `since` (`rate-limit-analytics-get-zone-analytics.query.since`; string, required) — The start of the queried time period. Time must be rounded to the time segment boundary and formatted as RFC 3339.
  - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
- `until` (`rate-limit-analytics-get-zone-analytics.query.until`; string, required) — The exclusive end of the queried time period. Time must be rounded to the time segment boundary and formatted as RFC 3339.
  - format: `date-time` · example: `"2024-01-02T00:00:00Z"`
- `time_delta` (`rate-limit-analytics-get-zone-analytics.query.time_delta`; integer, required) — Length (in seconds) of each time segment dividing the entire time period. Accepted values are 60 (minute), 3600 (hour), 86400 (day), and 2592000 (month).
  - one of `60`, `3600`, `86400`, `2592000` · example: `3600`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/rate_limit_analytics \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "since=$SINCE" \
    --url-query "until=$UNTIL" \
    --url-query "time_delta=$TIME_DELTA"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "labels": {
    "123e4567-e89b-12d3-a456-426655440000": "block login brute force on /login",
    "66698345-bc87-d312-a456-937482934748": "rate limit whole site"
  },
  "since": "2024-01-01T00:00:00Z",
  "time_delta": 3600,
  "timeseries": [
    {
      "rules": {
        "property1": {
          "actions": {
            "all": 700,
            "allow": 500,
            "ban": 50,
            "error": 50,
            "simulate": 100
          },
          "colos": {
            "property1": {
              "actions": {}
            },
            "property2": {
              "actions": {}
            }
          },
          "versions": 1
        },
        "property2": {
          "actions": {
            "all": 700,
            "allow": 500,
            "ban": 50,
            "error": 50,
            "simulate": 100
          },
          "colos": {
            "property1": {
              "actions": {}
            },
            "property2": {
              "actions": {}
            }
          },
          "versions": 1
        }
      },
      "since": "2019-08-24T14:15:22Z",
      "until": "2019-08-24T14:15:22Z"
    }
  ],
  "until": "2024-01-02T00:00:00Z",
  "zone_id": 123
}
```

- `labels` (`rate-limit-analytics-get-zone-analytics.response.200.labels`; map of string, required) — Mapping from rule ID to human-readable description of the rule.
  - example: `{"123e4567-e89b-12d3-a456-426655440000":"block login brute force on /login","66698345-bc87-d312-a456-937482934748":"rate limit whole site"}`
- `since` (`rate-limit-analytics-get-zone-analytics.response.200.since`; string, required) — Start of the queried time period formatted as RFC 3339.
  - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
- `time_delta` (`rate-limit-analytics-get-zone-analytics.response.200.time_delta`; integer, required) — Length (in seconds) of the time segments dividing the entire time period.
  - one of `60`, `3600`, `86400`, `2592000` · example: `3600`
- `timeseries` (`rate-limit-analytics-get-zone-analytics.response.200.timeseries`; array of object, required) — Time series with analytics data for each time segment.
  - `rules` (`rate-limit-analytics-get-zone-analytics.response.200.timeseries.rules`; map of rlanalytics\_rate\_limit\_analytics\_rule\_rollup, required) — Contains rule-level analytics for this time segment.
  - `since` (`rate-limit-analytics-get-zone-analytics.response.200.timeseries.since`; string, required) — Start of the time segment formatted as RFC 3339.
    - format: `date-time`
  - `until` (`rate-limit-analytics-get-zone-analytics.response.200.timeseries.until`; string, required) — Exclusive end of the time segment formatted as RFC 3339.
    - format: `date-time`
- `until` (`rate-limit-analytics-get-zone-analytics.response.200.until`; string, required) — Exclusive end of the queried time period formatted as RFC 3339.
  - format: `date-time` · example: `"2024-01-02T00:00:00Z"`
- `zone_id` (`rate-limit-analytics-get-zone-analytics.response.200.zone_id`; integer, optional) — Numeric ID of the zone.
  - format: `int64` · example: `123`

### 400

Bad request. Invalid or missing parameters.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`rate-limit-analytics-get-zone-analytics.response.400.errors`; array of object, required)
  - `code` (`rate-limit-analytics-get-zone-analytics.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`rate-limit-analytics-get-zone-analytics.response.400.errors.message`; string, required)
- `messages` (`rate-limit-analytics-get-zone-analytics.response.400.messages`; array of object, required)
  - `code` (`rate-limit-analytics-get-zone-analytics.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`rate-limit-analytics-get-zone-analytics.response.400.messages.message`; string, required)
- `success` (`rate-limit-analytics-get-zone-analytics.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 401

Unauthorized. Missing or invalid authentication credentials.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`rate-limit-analytics-get-zone-analytics.response.401.errors`; array of object, required)
  - `code` (`rate-limit-analytics-get-zone-analytics.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`rate-limit-analytics-get-zone-analytics.response.401.errors.message`; string, required)
- `messages` (`rate-limit-analytics-get-zone-analytics.response.401.messages`; array of object, required)
  - `code` (`rate-limit-analytics-get-zone-analytics.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`rate-limit-analytics-get-zone-analytics.response.401.messages.message`; string, required)
- `success` (`rate-limit-analytics-get-zone-analytics.response.401.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 403

Forbidden. Insufficient permissions for the requested resource.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`rate-limit-analytics-get-zone-analytics.response.403.errors`; array of object, required)
  - `code` (`rate-limit-analytics-get-zone-analytics.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`rate-limit-analytics-get-zone-analytics.response.403.errors.message`; string, required)
- `messages` (`rate-limit-analytics-get-zone-analytics.response.403.messages`; array of object, required)
  - `code` (`rate-limit-analytics-get-zone-analytics.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`rate-limit-analytics-get-zone-analytics.response.403.messages.message`; string, required)
- `success` (`rate-limit-analytics-get-zone-analytics.response.403.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`rate-limit-analytics-get-zone-analytics.response.500.errors`; array of object, required)
  - `code` (`rate-limit-analytics-get-zone-analytics.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`rate-limit-analytics-get-zone-analytics.response.500.errors.message`; string, required)
- `messages` (`rate-limit-analytics-get-zone-analytics.response.500.messages`; array of object, required)
  - `code` (`rate-limit-analytics-get-zone-analytics.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`rate-limit-analytics-get-zone-analytics.response.500.messages.message`; string, required)
- `success` (`rate-limit-analytics-get-zone-analytics.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rate-limit-analytics/methods/get/index.md
