---
title: "Get time series of certificate distribution by dimension"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get time series of certificate distribution by dimension

Path: API Reference › Radar › CT

`GET /radar/ct/timeseries_groups/{dimension}`

URL: `https://api.cloudflare.com/client/v4/radar/ct/timeseries_groups/{dimension}`

Retrieves the distribution of certificates grouped by the specified dimension over time.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dimension` (`radar-get-ct-timeseries-group.path.dimension`; string, required) — Specifies the certificate attribute by which to group the results.
  - one of `"CA"`, `"CA_OWNER"`, `"DURATION"`, `"ENTRY_TYPE"`, `"EXPIRATION_STATUS"`, `"HAS_IPS"`, `"HAS_WILDCARDS"`, `"LOG"`, `"LOG_API"`, `"LOG_OPERATOR"`, `"PUBLIC_KEY_ALGORITHM"`, `"SIGNATURE_ALGORITHM"`, `"TLD"`, `"VALIDATION_LEVEL"`

## Query parameters

- `aggInterval` (`radar-get-ct-timeseries-group.query.aggInterval`; string, optional) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/). When omitted, the interval is auto-selected from the requested date range; finer intervals are only available for shorter ranges. If the requested interval is too granular for the date range, the request is rejected.
  - one of `"15m"`, `"1h"`, `"1d"`, `"1w"` · example: `"1h"`
- `name` (`radar-get-ct-timeseries-group.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-ct-timeseries-group.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-ct-timeseries-group.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-ct-timeseries-group.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `limitPerGroup` (`radar-get-ct-timeseries-group.query.limitPerGroup`; integer, optional) — Limits the number of objects per group to the top items within the specified time range. When item count exceeds the limit, extra items appear grouped under an "other" category. Only supported on high-cardinality dimensions; otherwise the request is rejected. Minimum value is 2.
  - example: `10`
- `ca` (`radar-get-ct-timeseries-group.query.ca`; array of string, optional) — Filters results by certificate authority.
- `caOwner` (`radar-get-ct-timeseries-group.query.caOwner`; array of string, optional) — Filters results by certificate authority owner.
- `duration` (`radar-get-ct-timeseries-group.query.duration`; array of string, optional) — Filters results by certificate duration.
- `entryType` (`radar-get-ct-timeseries-group.query.entryType`; array of string, optional) — Filters results by entry type (certificate vs. pre-certificate). Incompatible with the `tld` filter/dimension.
- `expirationStatus` (`radar-get-ct-timeseries-group.query.expirationStatus`; array of string, optional) — Filters results by expiration status (expired vs. valid).
- `hasIps` (`radar-get-ct-timeseries-group.query.hasIps`; array of boolean, optional) — Filters results based on whether the certificates are bound to specific IP addresses.
- `hasWildcards` (`radar-get-ct-timeseries-group.query.hasWildcards`; array of boolean, optional) — Filters results based on whether the certificates contain wildcard domains.
- `log` (`radar-get-ct-timeseries-group.query.log`; array of string, optional) — Filters results by certificate log. Incompatible with the `tld` filter/dimension.
- `logApi` (`radar-get-ct-timeseries-group.query.logApi`; array of string, optional) — Filters results by certificate log API (RFC6962 vs. static). Incompatible with the `tld` filter/dimension.
- `logOperator` (`radar-get-ct-timeseries-group.query.logOperator`; array of string, optional) — Filters results by certificate log operator. Incompatible with the `tld` filter/dimension.
- `publicKeyAlgorithm` (`radar-get-ct-timeseries-group.query.publicKeyAlgorithm`; array of string, optional) — Filters results by public key algorithm.
- `signatureAlgorithm` (`radar-get-ct-timeseries-group.query.signatureAlgorithm`; array of string, optional) — Filters results by signature algorithm.
- `validationLevel` (`radar-get-ct-timeseries-group.query.validationLevel`; array of string, optional) — Filters results by validation level.
- `tld` (`radar-get-ct-timeseries-group.query.tld`; array of string, optional) — Filters results by top-level domain. Incompatible with the `log`, `logApi`, `logOperator`, and `entryType` filters/dimensions.
  - example: `"com"`
- `normalization` (`radar-get-ct-timeseries-group.query.normalization`; string, optional) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
  - one of `"RAW_VALUES"`, `"PERCENTAGE"` · default: `"RAW_VALUES"` · example: `"RAW_VALUES"`
- `uniqueEntries` (`radar-get-ct-timeseries-group.query.uniqueEntries`; array of string, optional) — Specifies whether to filter out duplicate certificates and pre-certificates. Set to true for unique entries only.
- `format` (`radar-get-ct-timeseries-group.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar ct timeseries-groups <dimension>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ct/timeseries_groups/$DIMENSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.ct.timeseriesGroups('CA');

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.ct.timeseries_groups(
    dimension="CA",
)
print(response.meta)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Radar.CT.TimeseriesGroups(
    context.TODO(),
    radar.CTTimeseriesGroupsParamsDimensionCA,
    radar.CTTimeseriesGroupsParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Meta)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "meta": {
      "aggInterval": "FIFTEEN_MINUTES",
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
    "serie_0": {
      "DigiCert": [
        "10.274394"
      ],
      "GoDaddy": [
        "8.381743"
      ],
      "Internet Security Research Group": [
        "63.40249"
      ],
      "timestamps": [
        "2023-08-08T10:15:00Z"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-ct-timeseries-group.response.200.result`; object, required)
  - `meta` (`radar-get-ct-timeseries-group.response.200.result.meta`; object, required) — Metadata for the results.
    - `aggInterval` (`radar-get-ct-timeseries-group.response.200.result.meta.aggInterval`; string, required) — Aggregation interval of the results (e.g., in 15 minutes or 1 hour intervals). Refer to [Aggregation intervals](https://developers.cloudflare.com/radar/concepts/aggregation-intervals/).
      - one of `"FIFTEEN_MINUTES"`, `"ONE_HOUR"`, `"ONE_DAY"`, `"ONE_WEEK"`, `"ONE_MONTH"`
    - `confidenceInfo` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-ct-timeseries-group.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-ct-timeseries-group.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-ct-timeseries-group.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-ct-timeseries-group.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-ct-timeseries-group.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-ct-timeseries-group.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-ct-timeseries-group.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-ct-timeseries-group.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-ct-timeseries-group.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `serie_0` (`radar-get-ct-timeseries-group.response.200.result.serie_0`; any of, required)
    - any of the following:
      - `object`
        - `timestamps` (`radar-get-ct-timeseries-group.response.200.result.serie_0.1.timestamps`; array of string, required)
          - format: `date-time`
      - `object`
        - `rfc6962` (`radar-get-ct-timeseries-group.response.200.result.serie_0.2.rfc6962`; array of string, required)
        - `static` (`radar-get-ct-timeseries-group.response.200.result.serie_0.2.static`; array of string, required)
      - `object`
        - `gt_121d` (`radar-get-ct-timeseries-group.response.200.result.serie_0.3.gt_121d`; array of string, required)
        - `gt_16d_lte_31d` (`radar-get-ct-timeseries-group.response.200.result.serie_0.3.gt_16d_lte_31d`; array of string, required)
        - `gt_31d_lte_91d` (`radar-get-ct-timeseries-group.response.200.result.serie_0.3.gt_31d_lte_91d`; array of string, required)
        - `gt_3d_lte_16d` (`radar-get-ct-timeseries-group.response.200.result.serie_0.3.gt_3d_lte_16d`; array of string, required)
        - `gt_91d_lte_121d` (`radar-get-ct-timeseries-group.response.200.result.serie_0.3.gt_91d_lte_121d`; array of string, required)
        - `lte_3d` (`radar-get-ct-timeseries-group.response.200.result.serie_0.3.lte_3d`; array of string, required)
      - `object`
        - `CERTIFICATE` (`radar-get-ct-timeseries-group.response.200.result.serie_0.4.CERTIFICATE`; array of string, required)
        - `PRECERTIFICATE` (`radar-get-ct-timeseries-group.response.200.result.serie_0.4.PRECERTIFICATE`; array of string, required)
      - `object`
        - `EXPIRED` (`radar-get-ct-timeseries-group.response.200.result.serie_0.5.EXPIRED`; array of string, required)
        - `VALID` (`radar-get-ct-timeseries-group.response.200.result.serie_0.5.VALID`; array of string, required)
      - `object`
        - `NEGATIVE` (`radar-get-ct-timeseries-group.response.200.result.serie_0.6.NEGATIVE`; array of string, required)
        - `POSITIVE` (`radar-get-ct-timeseries-group.response.200.result.serie_0.6.POSITIVE`; array of string, required)
      - `object`
        - `DSA` (`radar-get-ct-timeseries-group.response.200.result.serie_0.7.DSA`; array of string, required)
        - `ECDSA` (`radar-get-ct-timeseries-group.response.200.result.serie_0.7.ECDSA`; array of string, required)
        - `RSA` (`radar-get-ct-timeseries-group.response.200.result.serie_0.7.RSA`; array of string, required)
      - `object`
        - `domain` (`radar-get-ct-timeseries-group.response.200.result.serie_0.8.domain`; array of string, required)
        - `extended` (`radar-get-ct-timeseries-group.response.200.result.serie_0.8.extended`; array of string, required)
        - `organization` (`radar-get-ct-timeseries-group.response.200.result.serie_0.8.organization`; array of string, required)
        - `unknown` (`radar-get-ct-timeseries-group.response.200.result.serie_0.8.unknown`; array of string, required)
- `success` (`radar-get-ct-timeseries-group.response.200.success`; boolean, required)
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

- `errors` (`radar-get-ct-timeseries-group.response.400.errors`; array of object, required)
  - `message` (`radar-get-ct-timeseries-group.response.400.errors.message`; string, required)
- `result` (`radar-get-ct-timeseries-group.response.400.result`; object, required)
- `success` (`radar-get-ct-timeseries-group.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ct/methods/timeseries-groups/index.md
