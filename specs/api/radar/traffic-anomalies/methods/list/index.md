---
title: "Get latest Internet traffic anomalies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get latest Internet traffic anomalies

Path: API Reference › Radar › Traffic Anomalies

`GET /radar/traffic_anomalies`

URL: `https://api.cloudflare.com/client/v4/radar/traffic_anomalies`

Retrieves the latest Internet traffic anomalies, which are signals that might indicate an outage. These alerts are automatically detected by Radar and manually verified by our team.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-traffic-anomalies.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-traffic-anomalies.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `dateRange` (`radar-get-traffic-anomalies.query.dateRange`; string, optional) — Filters results by a relative date range ending at the current time. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`), e.g. `7d`. Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `3dcontrol` covers days -10 to -7, `7dcontrol` covers days -14 to -7, `28dcontrol` covers days -56 to -28, and `10dcontrol` covers days -24 to -14). Mutually exclusive with `dateStart`/`dateEnd`.
  - pattern: `^((([1-9]|[1-9][0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-4])[d](control)?)|(([1-9]|[1-4][0-9]|5[0-2])[w](control)?))$` · example: `"7d"`
- `dateStart` (`radar-get-traffic-anomalies.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-traffic-anomalies.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `status` (`radar-get-traffic-anomalies.query.status`; string, optional)
  - one of `"VERIFIED"`, `"UNVERIFIED"`
- `type` (`radar-get-traffic-anomalies.query.type`; array of string, optional) — Filters results by entity type (LOCATION, AS, or ORIGIN).
  - example: `"LOCATION"`
- `dataSource` (`radar-get-traffic-anomalies.query.dataSource`; string, optional) — Filters results by data source.
  - one of `"ALL"`, `"AI_BOTS"`, `"AI_GATEWAY"`, `"BGP"`, `"BOTS"`, `"CONNECTION_ANOMALY"`, `"CT"`, `"DNS"`, `"DNS_MAGNITUDE"`, `"DNS_AS112"`, `"DOS"`, `"EMAIL_ROUTING"`, `"EMAIL_SECURITY"`, `"FW"`, `"FW_PG"`, `"HTTP"`, `"HTTP_CONTROL"`, `"HTTP_CRAWLER_REFERER"`, `"HTTP_ORIGINS"`, `"IQI"`, `"LEAKED_CREDENTIALS"`, `"NET"`, `"ROBOTS_TXT"`, `"SPEED"`, `"WORKERS_AI"` · example: `"ALL"`
- `asn` (`radar-get-traffic-anomalies.query.asn`; integer, optional) — Filters results by Autonomous System. Specify a single Autonomous System Number (ASN) as integer.
  - example: `174`
- `location` (`radar-get-traffic-anomalies.query.location`; string, optional) — Filters results by location. Specify an alpha-2 location code.
  - maxLength: `2` · minLength: `2` · example: `"US"`
- `origin` (`radar-get-traffic-anomalies.query.origin`; string, optional) — Filters results by origin.
  - maxLength: `100` · example: `"amazon-us-east-1"`
- `format` (`radar-get-traffic-anomalies.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar traffic-anomalies list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/traffic_anomalies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const trafficAnomaly = await client.radar.trafficAnomalies.get();

console.log(trafficAnomaly.trafficAnomalies);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
traffic_anomaly = client.radar.traffic_anomalies.get()
print(traffic_anomaly.traffic_anomalies)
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
  trafficAnomaly, err := client.Radar.TrafficAnomalies.Get(context.TODO(), radar.TrafficAnomalyGetParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", trafficAnomaly.TrafficAnomalies)
}

```

## Responses

### 200

List of Internet traffic anomalies.

#### Example

```json
{
  "result": {
    "trafficAnomalies": [
      {
        "asnDetails": {
          "asn": "189",
          "location": {
            "code": "US",
            "name": "United States"
          },
          "name": "LUMEN-LEGACY-L3-PARTITION"
        },
        "endDate": "2019-08-24T14:15:22Z",
        "locationDetails": {
          "code": "US",
          "name": "United States"
        },
        "originDetails": {
          "name": "us-east-1 Amazon Web Services",
          "origin": "amazon-us-east-1"
        },
        "outageId": "1234",
        "startDate": "2023-08-02T23:15:00Z",
        "status": "UNVERIFIED",
        "type": "LOCATION",
        "uuid": "55a57f33-8bc0-4984-b4df-fdaff72df39d",
        "visibleInDataSources": [
          "string"
        ]
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-traffic-anomalies.response.200.result`; object, required)
  - `trafficAnomalies` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies`; array of object, required)
    - `asnDetails` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.asnDetails`; object, required, nullable)
      - `asn` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.asnDetails.asn`; string, required)
        - example: `"189"`
      - `location` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.asnDetails.location`; object, required, nullable)
        - `code` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.asnDetails.location.code`; string, required)
          - example: `"US"`
        - `name` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.asnDetails.location.name`; string, required)
          - example: `"United States"`
      - `name` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.asnDetails.name`; string, required, nullable)
        - example: `"LUMEN-LEGACY-L3-PARTITION"`
    - `endDate` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.endDate`; string, required, nullable)
      - format: `date-time`
    - `locationDetails` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.locationDetails`; object, required, nullable)
      - `code` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.locationDetails.code`; string, required)
        - example: `"US"`
      - `name` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.locationDetails.name`; string, required)
        - example: `"United States"`
    - `originDetails` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.originDetails`; object, required, nullable)
      - `name` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.originDetails.name`; string, required, nullable)
        - example: `"us-east-1 Amazon Web Services"`
      - `origin` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.originDetails.origin`; string, required)
        - example: `"amazon-us-east-1"`
    - `outageId` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.outageId`; string, required, nullable) — ID of the published outage this anomaly was confirmed as, if any.
      - example: `"1234"`
    - `startDate` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.startDate`; string, required)
      - format: `date-time` · example: `"2023-08-02T23:15:00Z"`
    - `status` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.status`; string, required) — Verification status: UNVERIFIED (automatically detected, not yet validated by Radar), TP (verified by Radar) or VERIFIED (verified by Radar and a third-party source).
      - example: `"UNVERIFIED"`
    - `type` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.type`; string, required)
      - example: `"LOCATION"`
    - `uuid` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.uuid`; string, required)
      - example: `"55a57f33-8bc0-4984-b4df-fdaff72df39d"`
    - `visibleInDataSources` (`radar-get-traffic-anomalies.response.200.result.trafficAnomalies.visibleInDataSources`; array of string, required, nullable)
- `success` (`radar-get-traffic-anomalies.response.200.success`; boolean, required)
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

- `errors` (`radar-get-traffic-anomalies.response.400.errors`; array of object, required)
  - `message` (`radar-get-traffic-anomalies.response.400.errors.message`; string, required)
- `result` (`radar-get-traffic-anomalies.response.400.result`; object, required)
- `success` (`radar-get-traffic-anomalies.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/traffic-anomalies/methods/list/index.md
