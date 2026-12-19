---
title: "Get CVEs time series"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get CVEs time series

Path: API Reference › Radar › Cves

`GET /radar/cves/timeseries`

URL: `https://api.cloudflare.com/client/v4/radar/cves/timeseries`

Retrieves the number of CVEs published over time, by publication date (UTC). Counts published CVEs unless filtered by state. `1h` intervals cover up to the last 7 days.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `aggInterval` (`radar-get-cves-timeseries.query.aggInterval`; string, optional) — Aggregation interval of the results, in UTC. Weeks start on Monday. `1h` is only available for time series of up to 7 days. When omitted, it is selected from the date range.
  - one of `"1h"`, `"1d"`, `"1w"`, `"1M"`, `"1y"` · example: `"1d"`
- `name` (`radar-get-cves-timeseries.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-cves-timeseries.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-cves-timeseries.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-cves-timeseries.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `severity` (`radar-get-cves-timeseries.query.severity`; array of string, optional) — Filters results by the severity of the CVE's lead CVSS score. `UNSCORED` is CVEs with no score yet.
  - example: `"CRITICAL"`
- `state` (`radar-get-cves-timeseries.query.state`; array of string, optional) — Filters results by CVE state. Defaults to `PUBLISHED`, except when grouping by state.
  - example: `"PUBLISHED"`
- `kev` (`radar-get-cves-timeseries.query.kev`; boolean, optional) — Filters results by whether the CVE is in CISA's Known Exploited Vulnerabilities (KEV) catalog.
  - example: `true`
- `assigner` (`radar-get-cves-timeseries.query.assigner`; array of string, optional) — Filters results by the name of the CVE Numbering Authority (CNA) that assigned the CVE ID, as in the `assigner` dimension. `UNKNOWN` is CVEs whose CNA NVD doesn't name.
  - example: `"GitHub, Inc."`
- `cvssSource` (`radar-get-cves-timeseries.query.cvssSource`; array of string, optional) — Filters results by the name of the organization that gave the CVE's lead CVSS score, as in the `cvss_source` dimension. `UNSCORED` is CVEs with no score yet.
  - example: `"NIST"`
- `format` (`radar-get-cves-timeseries.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar cves timeseries
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/cves/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "meta": {
      "aggInterval": "ONE_HOUR",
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
    "property1": {
      "timestamps": [
        "2026-11-01T00:00:00Z"
      ],
      "values": [
        "512"
      ]
    },
    "property2": {
      "timestamps": [
        "2026-11-01T00:00:00Z"
      ],
      "values": [
        "512"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-cves-timeseries.response.200.result`; object, required)
  - `meta` (`radar-get-cves-timeseries.response.200.result.meta`; object, required)
    - `aggInterval` (`radar-get-cves-timeseries.response.200.result.meta.aggInterval`; string, required) — Aggregation interval of the results.
      - one of `"ONE_HOUR"`, `"ONE_DAY"`, `"ONE_WEEK"`, `"ONE_MONTH"`, `"ONE_YEAR"`
    - `confidenceInfo` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-cves-timeseries.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-cves-timeseries.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-cves-timeseries.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-cves-timeseries.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-cves-timeseries.response.200.result.meta.lastUpdated`; string, required, nullable) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-cves-timeseries.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-cves-timeseries.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-cves-timeseries.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-cves-timeseries.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
- `success` (`radar-get-cves-timeseries.response.200.success`; boolean, required)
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

- `errors` (`radar-get-cves-timeseries.response.400.errors`; array of object, required)
  - `message` (`radar-get-cves-timeseries.response.400.errors.message`; string, required)
- `result` (`radar-get-cves-timeseries.response.400.result`; object, required)
- `success` (`radar-get-cves-timeseries.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/cves/methods/timeseries/index.md
