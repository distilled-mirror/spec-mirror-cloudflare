---
title: "Get origin metrics distribution by dimension"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get origin metrics distribution by dimension

Path: API Reference › Radar › Origins

`GET /radar/origins/summary/{dimension}`

URL: `https://api.cloudflare.com/client/v4/radar/origins/summary/{dimension}`

Retrieves an aggregated summary of origin metrics grouped by the specified dimension.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dimension` (`radar-get-origins-summary.path.dimension`; string, required) — Specifies the origin attribute by which to group the results. `ORIGIN` groups across all providers and does not accept an `origin` or `region`. `REGION` requires an `origin`. `SUCCESS_RATE` and `PERCENTILE` require both an `origin` and a `region` and constrain the `metric` (`SUCCESS_RATE` supports only `REQUESTS`; `PERCENTILE` supports any metric except `REQUESTS`). `limitPerGroup` is only supported on the `REGION` dimension.
  - one of `"ORIGIN"`, `"REGION"`, `"SUCCESS_RATE"`, `"PERCENTILE"`

## Query parameters

- `metric` (`radar-get-origins-summary.query.metric`; string, required) — Specifies the metric to retrieve. Allowed metrics depend on the selected dimension (see the `dimension` path parameter).
  - one of `"CONNECTION_FAILURES"`, `"REQUESTS"`, `"RESPONSE_HEADER_RECEIVE_DURATION"`, `"TCP_HANDSHAKE_DURATION"`, `"TCP_RTT"`, `"TLS_HANDSHAKE_DURATION"` · example: `"REQUESTS"`
- `name` (`radar-get-origins-summary.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-origins-summary.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-origins-summary.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-origins-summary.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `limitPerGroup` (`radar-get-origins-summary.query.limitPerGroup`; integer, optional) — Limits the number of objects per group to the top items within the specified time range. When item count exceeds the limit, extra items appear grouped under an "other" category. Only supported on high-cardinality dimensions; otherwise the request is rejected. Minimum value is 2.
  - example: `10`
- `origin` (`radar-get-origins-summary.query.origin`; array of string, optional) — Filters results by origin. Required for every dimension except `ORIGIN`; must not be set on the `ORIGIN` dimension, which groups across all providers.
  - example: `["AMAZON"]`
- `region` (`radar-get-origins-summary.query.region`; array of string, optional) — Filters results by origin region. Requires `origin` to be set and is validated against it.
  - example: `["us-east-1"]`
- `format` (`radar-get-origins-summary.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar origins summary <dimension> \
    --metric <metric>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/origins/summary/$DIMENSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "metric=$METRIC"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "meta": {
      "confidenceInfo": {
        "annotations": [
          {
            "dataSource": "ALL",
            "description": "Cable cut in Tonga",
            "endDate": "2019-08-24T14:15:22Z",
            "eventType": "GENERAL",
            "isInstantaneous": true,
            "linkedUrl": "http://example.com",
            "startDate": "2019-08-24T14:15:22Z",
            "tags": [
              "BOT_CLASS"
            ]
          }
        ],
        "level": 0
      },
      "dateRange": [
        {
          "endTime": "2022-09-17T10:22:57.555Z",
          "startTime": "2022-09-16T10:22:57.555Z"
        }
      ],
      "lastUpdated": "2019-08-24T14:15:22Z",
      "normalization": "PERCENTAGE",
      "units": [
        {
          "name": "*",
          "value": "requests"
        }
      ]
    },
    "summary_0": {
      "eu-west-1": "52.14",
      "us-east-1": "45.23",
      "us-west-2": "38.67"
    }
  },
  "success": true
}
```

- `result` (`radar-get-origins-summary.response.200.result`; object, required)
  - `meta` (`radar-get-origins-summary.response.200.result.meta`; object, required) — Metadata for the results.
    - `confidenceInfo` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-origins-summary.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-origins-summary.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-origins-summary.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-origins-summary.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-origins-summary.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-origins-summary.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-origins-summary.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-origins-summary.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-origins-summary.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `summary_0` (`radar-get-origins-summary.response.200.result.summary_0`; map of string, required)
    - example: `{"eu-west-1":"52.14","us-east-1":"45.23","us-west-2":"38.67"}`
- `success` (`radar-get-origins-summary.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-origins-summary.response.400.errors`; array of object, required)
  - `message` (`radar-get-origins-summary.response.400.errors.message`; string, required)
- `result` (`radar-get-origins-summary.response.400.result`; object, required)
- `success` (`radar-get-origins-summary.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/origins/methods/summary/index.md
