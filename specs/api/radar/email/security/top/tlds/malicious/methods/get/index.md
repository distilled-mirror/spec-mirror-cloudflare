---
title: "Get top TLDs by email malicious classification"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top TLDs by email malicious classification

Path: API Reference › Radar › Email › Security › Top › TLDs › Malicious

`GET /radar/email/security/top/tlds/malicious/{malicious}`

URL: `https://api.cloudflare.com/client/v4/radar/email/security/top/tlds/malicious/{malicious}`

Retrieves the top TLDs by emails classified as malicious or not.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `malicious` (`radar-get-email-security-top-tlds-by-malicious.path.malicious`; string, required) — Malicious classification.
  - one of `"MALICIOUS"`, `"NOT_MALICIOUS"` · example: `"MALICIOUS"`

## Query parameters

- `limit` (`radar-get-email-security-top-tlds-by-malicious.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `name` (`radar-get-email-security-top-tlds-by-malicious.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `dateRange` (`radar-get-email-security-top-tlds-by-malicious.query.dateRange`; array of string, optional) — Filters results by relative date range ending at the current time, with each value producing a separate series. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`). Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `7dcontrol` covers days -14 to -7, `10dcontrol` covers days -24 to -14). For example, pass `7d` and `7dcontrol` to compare this week with the previous week. All series must resolve to the same duration as the main series; relative ranges (including `control`) satisfy this automatically. Use this parameter or set specific start and end dates (`dateStart` and `dateEnd` parameters).
  - example: `"7d"`
- `dateStart` (`radar-get-email-security-top-tlds-by-malicious.query.dateStart`; array of string, optional) — Start of the date range. Alternative to `dateRange`; provide together with `dateEnd`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-email-security-top-tlds-by-malicious.query.dateEnd`; array of string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`. When requesting comparison series, every series must resolve to the same duration as the main series. Each `dateStart`/`dateEnd` is floored to the nearest 15 minutes before evaluation, so windows whose durations match only before alignment may be rejected.
  - example: `"2023-09-01T11:41:33.782Z"`
- `arc` (`radar-get-email-security-top-tlds-by-malicious.query.arc`; array of string, optional) — Filters results by ARC (Authenticated Received Chain) validation.
  - example: `"PASS"`
- `dkim` (`radar-get-email-security-top-tlds-by-malicious.query.dkim`; array of string, optional) — Filters results by DKIM (DomainKeys Identified Mail) validation status.
  - example: `"PASS"`
- `dmarc` (`radar-get-email-security-top-tlds-by-malicious.query.dmarc`; array of string, optional) — Filters results by DMARC (Domain-based Message Authentication, Reporting and Conformance) validation status.
  - example: `"PASS"`
- `spf` (`radar-get-email-security-top-tlds-by-malicious.query.spf`; array of string, optional) — Filters results by SPF (Sender Policy Framework) validation status.
  - example: `"PASS"`
- `tlsVersion` (`radar-get-email-security-top-tlds-by-malicious.query.tlsVersion`; array of string, optional) — Filters results by TLS version.
  - example: `"TLSv1_2"`
- `tldCategory` (`radar-get-email-security-top-tlds-by-malicious.query.tldCategory`; string, optional) — Filters results by TLD category.
  - one of `"CLASSIC"`, `"COUNTRY"` · example: `"CLASSIC"`
- `format` (`radar-get-email-security-top-tlds-by-malicious.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar email security top tlds malicious get <malicious>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/email/security/top/tlds/malicious/$MALICIOUS \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const malicious = await client.radar.email.security.top.tlds.malicious.get('MALICIOUS');

console.log(malicious.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
malicious = client.radar.email.security.top.tlds.malicious.get(
    malicious="MALICIOUS",
)
print(malicious.meta)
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
  malicious, err := client.Radar.Email.Security.Top.TLDs.Malicious.Get(
    context.TODO(),
    radar.EmailSecurityTopTLDMaliciousGetParamsMaliciousMalicious,
    radar.EmailSecurityTopTLDMaliciousGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", malicious.Meta)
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
    "top_0": [
      {
        "name": "com.",
        "value": "10"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-email-security-top-tlds-by-malicious.response.200.result`; object, required)
  - `meta` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta`; object, required) — Metadata for the results.
    - `confidenceInfo` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo`; object, required, nullable)
      - `annotations` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations`; array of object, required)
        - `dataSource` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations.dataSource`; string, required) — Data source for annotations.
          - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"`
        - `description` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations.description`; string, required)
          - example: `"Cable cut in Tonga"`
        - `endDate` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations.endDate`; string, required)
          - format: `date-time`
        - `eventType` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations.eventType`; string, required) — Event type for annotations.
          - one of `"GENERAL"`, `"OUTAGE"`, `"PARTIAL_PROJECTION"`, `"PIPELINE"`, `"TRAFFIC_ANOMALY"`
        - `isInstantaneous` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations.isInstantaneous`; boolean, required) — Whether event is a single point in time or a time range.
        - `linkedUrl` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations.linkedUrl`; string, required)
          - format: `uri`
        - `startDate` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations.startDate`; string, required)
          - format: `date-time`
        - `tags` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.annotations.tags`; array of string, optional)
      - `level` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.confidenceInfo.level`; integer, required) — Provides an indication of how much confidence Cloudflare has in the data.
    - `dateRange` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.dateRange`; array of object, required)
      - `endTime` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.dateRange.endTime`; string, required) — Adjusted end of date range.
        - format: `date-time` · example: `"2022-09-17T10:22:57.555Z"`
      - `startTime` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.dateRange.startTime`; string, required) — Adjusted start of date range.
        - format: `date-time` · example: `"2022-09-16T10:22:57.555Z"`
    - `lastUpdated` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `units` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `top_0` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.top_0`; array of object, required)
    - `name` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.top_0.name`; string, required)
      - example: `"com."`
    - `value` (`radar-get-email-security-top-tlds-by-malicious.response.200.result.top_0.value`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
- `success` (`radar-get-email-security-top-tlds-by-malicious.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-email-security-top-tlds-by-malicious.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/email/security/top/tlds/malicious/methods/get/index.md
