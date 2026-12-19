---
title: "Get top locations by total traffic anomalies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get top locations by total traffic anomalies

Path: API Reference › Radar › Traffic Anomalies › Locations

`GET /radar/traffic_anomalies/locations`

URL: `https://api.cloudflare.com/client/v4/radar/traffic_anomalies/locations`

Retrieves the sum of Internet traffic anomalies, grouped by location. These anomalies are signals that might indicate an outage, automatically detected by Radar and manually verified by our team.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-traffic-anomalies-top.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `dateRange` (`radar-get-traffic-anomalies-top.query.dateRange`; string, optional) — Filters results by a relative date range ending at the current time. Use `<n>d` for days (up to `364d`) or `<n>w` for weeks (up to `52w`), e.g. `7d`. Append `control` to request the equivalent previous period for comparison: the comparison window is shifted back by the current window's length rounded up to a whole number of weeks, so it keeps the same weekday alignment and does not overlap the current window (e.g. `3dcontrol` covers days -10 to -7, `7dcontrol` covers days -14 to -7, `28dcontrol` covers days -56 to -28, and `10dcontrol` covers days -24 to -14). Mutually exclusive with `dateStart`/`dateEnd`.
  - pattern: `^((([1-9]|[1-9][0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-4])[d](control)?)|(([1-9]|[1-4][0-9]|5[0-2])[w](control)?))$` · example: `"7d"`
- `dateStart` (`radar-get-traffic-anomalies-top.query.dateStart`; string, optional) — Start of the date range (inclusive). Alternative to `dateRange`; provide together with `dateEnd`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `dateEnd` (`radar-get-traffic-anomalies-top.query.dateEnd`; string, optional) — End of the date range (inclusive). Alternative to `dateRange`; provide together with `dateStart`.
  - format: `date-time` · example: `"2023-09-01T11:41:33.782Z"`
- `status` (`radar-get-traffic-anomalies-top.query.status`; string, optional)
  - one of `"VERIFIED"`, `"UNVERIFIED"`
- `format` (`radar-get-traffic-anomalies-top.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar traffic-anomalies locations get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/traffic_anomalies/locations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const location = await client.radar.trafficAnomalies.locations.get();

console.log(location.trafficAnomalies);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
location = client.radar.traffic_anomalies.locations.get()
print(location.traffic_anomalies)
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
  location, err := client.Radar.TrafficAnomalies.Locations.Get(context.TODO(), radar.TrafficAnomalyLocationGetParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", location.TrafficAnomalies)
}

```

## Responses

### 200

List of locations with number of traffic anomalies.

#### Example

```json
{
  "result": {
    "trafficAnomalies": [
      {
        "clientCountryAlpha2": "PT",
        "clientCountryName": "Portugal",
        "value": "10"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-traffic-anomalies-top.response.200.result`; object, required)
  - `trafficAnomalies` (`radar-get-traffic-anomalies-top.response.200.result.trafficAnomalies`; array of object, required)
    - `clientCountryAlpha2` (`radar-get-traffic-anomalies-top.response.200.result.trafficAnomalies.clientCountryAlpha2`; string, required)
      - example: `"PT"`
    - `clientCountryName` (`radar-get-traffic-anomalies-top.response.200.result.trafficAnomalies.clientCountryName`; string, required)
      - example: `"Portugal"`
    - `value` (`radar-get-traffic-anomalies-top.response.200.result.trafficAnomalies.value`; string, required) — A numeric string.
      - pattern: `^-?\d+(\.\d+)?$` · example: `"10"`
- `success` (`radar-get-traffic-anomalies-top.response.200.success`; boolean, required)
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

- `errors` (`radar-get-traffic-anomalies-top.response.400.errors`; array of object, required)
  - `message` (`radar-get-traffic-anomalies-top.response.400.errors.message`; string, required)
- `result` (`radar-get-traffic-anomalies-top.response.400.result`; object, required)
- `success` (`radar-get-traffic-anomalies-top.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/traffic-anomalies/locations/methods/get/index.md
