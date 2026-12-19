---
title: "Get certificate distribution by dimension"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get certificate distribution by dimension

Path: API Reference › Radar › CT

`GET /radar/ct/summary/{dimension}`

URL: `https://api.cloudflare.com/client/v4/radar/ct/summary/{dimension}`

Retrieves an aggregated summary of certificates grouped by the specified dimension.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dimension` (`radar-get-ct-summary.path.dimension`; string, required) — Specifies the certificate attribute by which to group the results.
  - one of `"CA"`, `"CA_OWNER"`, `"DURATION"`, `"ENTRY_TYPE"`, `"EXPIRATION_STATUS"`, `"HAS_IPS"`, `"HAS_WILDCARDS"`, `"LOG"`, `"LOG_API"`, `"LOG_OPERATOR"`, `"PUBLIC_KEY_ALGORITHM"`, `"SIGNATURE_ALGORITHM"`, `"TLD"`, `"VALIDATION_LEVEL"`

## Query parameters

- `name` (`radar-get-ct-summary.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-ct-summary.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-ct-summary.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-ct-summary.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `limitPerGroup` (`radar-get-ct-summary.query.limitPerGroup`; integer, optional) — Limits the number of objects per group to the top items within the specified time range. When item count exceeds the limit, extra items appear grouped under an "other" category. Only supported on high-cardinality dimensions; otherwise the request is rejected. Minimum value is 2.
  - example: `10`
- `ca` (`radar-get-ct-summary.query.ca`; array of string, optional) — Filters results by certificate authority.
- `caOwner` (`radar-get-ct-summary.query.caOwner`; array of string, optional) — Filters results by certificate authority owner.
- `duration` (`radar-get-ct-summary.query.duration`; array of string, optional) — Filters results by certificate duration.
- `entryType` (`radar-get-ct-summary.query.entryType`; array of string, optional) — Filters results by entry type (certificate vs. pre-certificate). Incompatible with the `tld` filter/dimension.
- `expirationStatus` (`radar-get-ct-summary.query.expirationStatus`; array of string, optional) — Filters results by expiration status (expired vs. valid).
- `hasIps` (`radar-get-ct-summary.query.hasIps`; array of boolean, optional) — Filters results based on whether the certificates are bound to specific IP addresses.
- `hasWildcards` (`radar-get-ct-summary.query.hasWildcards`; array of boolean, optional) — Filters results based on whether the certificates contain wildcard domains.
- `log` (`radar-get-ct-summary.query.log`; array of string, optional) — Filters results by certificate log. Incompatible with the `tld` filter/dimension.
- `logApi` (`radar-get-ct-summary.query.logApi`; array of string, optional) — Filters results by certificate log API (RFC6962 vs. static). Incompatible with the `tld` filter/dimension.
- `logOperator` (`radar-get-ct-summary.query.logOperator`; array of string, optional) — Filters results by certificate log operator. Incompatible with the `tld` filter/dimension.
- `publicKeyAlgorithm` (`radar-get-ct-summary.query.publicKeyAlgorithm`; array of string, optional) — Filters results by public key algorithm.
- `signatureAlgorithm` (`radar-get-ct-summary.query.signatureAlgorithm`; array of string, optional) — Filters results by signature algorithm.
- `tld` (`radar-get-ct-summary.query.tld`; array of string, optional) — Filters results by top-level domain. Incompatible with the `log`, `logApi`, `logOperator`, and `entryType` filters/dimensions.
  - example: `"com"`
- `validationLevel` (`radar-get-ct-summary.query.validationLevel`; array of string, optional) — Filters results by validation level.
- `uniqueEntries` (`radar-get-ct-summary.query.uniqueEntries`; array of string, optional) — Specifies whether to filter out duplicate certificates and pre-certificates. Set to true for unique entries only.
- `normalization` (`radar-get-ct-summary.query.normalization`; string, optional) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
  - one of `"RAW_VALUES"`, `"PERCENTAGE"` · default: `"RAW_VALUES"` · example: `"RAW_VALUES"`
- `format` (`radar-get-ct-summary.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar ct summary <dimension>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ct/summary/$DIMENSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.ct.summary('CA');

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.ct.summary(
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
  response, err := client.Radar.CT.Summary(
    context.TODO(),
    radar.CTSummaryParamsDimensionCA,
    radar.CTSummaryParams{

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
      "DigiCert": "10.274394",
      "GoDaddy": "8.381743",
      "Internet Security Research Group": "63.40249"
    }
  },
  "success": true
}
```

- `result` (`radar-get-ct-summary.response.200.result`; object, required)
  - `meta` (`radar-get-ct-summary.response.200.result.meta`; object, required) — Metadata for the results.
    - `confidenceInfo` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo`; object, required)
      - `annotations` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-ct-summary.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-ct-summary.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-ct-summary.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-ct-summary.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-ct-summary.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-ct-summary.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-ct-summary.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-ct-summary.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-ct-summary.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `summary_0` (`radar-get-ct-summary.response.200.result.summary_0`; any of, required)
    - any of the following:
      - `map<string>`
      - `object`
        - `rfc6962` (`radar-get-ct-summary.response.200.result.summary_0.2.rfc6962`; string, required)
        - `static` (`radar-get-ct-summary.response.200.result.summary_0.2.static`; string, required)
      - `object`
        - `gt_121d` (`radar-get-ct-summary.response.200.result.summary_0.3.gt_121d`; string, required)
        - `gt_16d_lte_31d` (`radar-get-ct-summary.response.200.result.summary_0.3.gt_16d_lte_31d`; string, required)
        - `gt_31d_lte_91d` (`radar-get-ct-summary.response.200.result.summary_0.3.gt_31d_lte_91d`; string, required)
        - `gt_3d_lte_16d` (`radar-get-ct-summary.response.200.result.summary_0.3.gt_3d_lte_16d`; string, required)
        - `gt_91d_lte_121d` (`radar-get-ct-summary.response.200.result.summary_0.3.gt_91d_lte_121d`; string, required)
        - `lte_3d` (`radar-get-ct-summary.response.200.result.summary_0.3.lte_3d`; string, required)
      - `object`
        - `CERTIFICATE` (`radar-get-ct-summary.response.200.result.summary_0.4.CERTIFICATE`; string, required)
        - `PRECERTIFICATE` (`radar-get-ct-summary.response.200.result.summary_0.4.PRECERTIFICATE`; string, required)
      - `object`
        - `EXPIRED` (`radar-get-ct-summary.response.200.result.summary_0.5.EXPIRED`; string, required)
        - `VALID` (`radar-get-ct-summary.response.200.result.summary_0.5.VALID`; string, required)
      - `object`
        - `NEGATIVE` (`radar-get-ct-summary.response.200.result.summary_0.6.NEGATIVE`; string, required)
        - `POSITIVE` (`radar-get-ct-summary.response.200.result.summary_0.6.POSITIVE`; string, required)
      - `object`
        - `DSA` (`radar-get-ct-summary.response.200.result.summary_0.7.DSA`; string, required)
        - `ECDSA` (`radar-get-ct-summary.response.200.result.summary_0.7.ECDSA`; string, required)
        - `RSA` (`radar-get-ct-summary.response.200.result.summary_0.7.RSA`; string, required)
      - `object`
        - `domain` (`radar-get-ct-summary.response.200.result.summary_0.8.domain`; string, required)
        - `extended` (`radar-get-ct-summary.response.200.result.summary_0.8.extended`; string, required)
        - `organization` (`radar-get-ct-summary.response.200.result.summary_0.8.organization`; string, required)
        - `unknown` (`radar-get-ct-summary.response.200.result.summary_0.8.unknown`; string, required)
- `success` (`radar-get-ct-summary.response.200.success`; boolean, required)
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

- `errors` (`radar-get-ct-summary.response.400.errors`; array of object, required)
  - `message` (`radar-get-ct-summary.response.400.errors.message`; string, required)
- `result` (`radar-get-ct-summary.response.400.result`; object, required)
- `success` (`radar-get-ct-summary.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ct/methods/summary/index.md
