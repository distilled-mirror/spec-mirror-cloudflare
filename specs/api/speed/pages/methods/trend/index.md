---
title: "List core web vital metrics trend"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List core web vital metrics trend

Path: API Reference › Speed › Pages

`GET /zones/{zone_id}/speed_api/pages/{url}/trend`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/speed_api/pages/{url}/trend`

Lists the core web vital metrics trend over time for a specific page.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`speed-list-page-trend.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `url` (`speed-list-page-trend.path.url`; string, required) — A URL.
  - example: `"example.com"`

## Query parameters

- `region` (`speed-list-page-trend.query.region`; string, required) — A test region.
  - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
- `deviceType` (`speed-list-page-trend.query.deviceType`; string, required) — The type of device.
  - one of `"DESKTOP"`, `"MOBILE"` · example: `"DESKTOP"`
- `start` (`speed-list-page-trend.query.start`; string, required)
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `tz` (`speed-list-page-trend.query.tz`; string, required) — The timezone of the start and end timestamps.
  - example: `"America/Chicago"`
- `metrics` (`speed-list-page-trend.query.metrics`; string, required) — A comma-separated list of metrics to include in the results.
  - example: `"performanceScore,ttfb,fcp,si,lcp,tti,tbt,cls"`
- `end` (`speed-list-page-trend.query.end`; string, optional)
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

## Code samples

### cf CLI

```cf
cf speed pages trend <url> \
    --region <region> \
    --device-type <device-type> \
    --start <start> \
    --tz <tz> \
    --metrics <metrics>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/speed_api/pages/$URL/trend \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "region=$REGION" \
    --url-query "deviceType=$DEVICETYPE" \
    --url-query "start=$START" \
    --url-query "tz=$TZ" \
    --url-query "metrics=$METRICS"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const trend = await client.speed.pages.trend('example.com', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  deviceType: 'DESKTOP',
  metrics: 'performanceScore,ttfb,fcp,si,lcp,tti,tbt,cls',
  region: 'us-central1',
  start: '2014-01-01T05:20:00.12345Z',
  tz: 'tz',
});

console.log(trend.cls);
```

### Python

```python
import os
from datetime import datetime
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
trend = client.speed.pages.trend(
    url="example.com",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    device_type="DESKTOP",
    metrics="performanceScore,ttfb,fcp,si,lcp,tti,tbt,cls",
    region="us-central1",
    start=datetime.fromisoformat("2014-01-01T05:20:00.12345"),
    tz="tz",
)
print(trend.cls)
```

### Go

```go
package main

import (
  "context"
  "fmt"
  "time"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/speed"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  trend, err := client.Speed.Pages.Trend(
    context.TODO(),
    "example.com",
    speed.PageTrendParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      DeviceType: cloudflare.F(speed.PageTrendParamsDeviceTypeDesktop),
      Metrics: cloudflare.F("performanceScore,ttfb,fcp,si,lcp,tti,tbt,cls"),
      Region: cloudflare.F(speed.PageTrendParamsRegionUsCentral1),
      Start: cloudflare.F(time.Now()),
      Tz: cloudflare.F("tz"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", trend.CLS)
}

```

## Responses

### 200

Page trend.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "cls": [
      0
    ],
    "fcp": [
      0
    ],
    "lcp": [
      0
    ],
    "performanceScore": [
      0
    ],
    "si": [
      0
    ],
    "tbt": [
      0
    ],
    "ttfb": [
      0
    ],
    "tti": [
      0
    ]
  }
}
```

- `errors` (`speed-list-page-trend.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`speed-list-page-trend.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-list-page-trend.response.200.errors.message`; string, required)
- `messages` (`speed-list-page-trend.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`speed-list-page-trend.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-list-page-trend.response.200.messages.message`; string, required)
- `success` (`speed-list-page-trend.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`speed-list-page-trend.response.200.result`; object, optional)
  - `cls` (`speed-list-page-trend.response.200.result.cls`; array of number, optional) — Cumulative Layout Shift trend.
  - `fcp` (`speed-list-page-trend.response.200.result.fcp`; array of number, optional) — First Contentful Paint trend.
  - `lcp` (`speed-list-page-trend.response.200.result.lcp`; array of number, optional) — Largest Contentful Paint trend.
  - `performanceScore` (`speed-list-page-trend.response.200.result.performanceScore`; array of number, optional) — The Lighthouse score trend.
  - `si` (`speed-list-page-trend.response.200.result.si`; array of number, optional) — Speed Index trend.
  - `tbt` (`speed-list-page-trend.response.200.result.tbt`; array of number, optional) — Total Blocking Time trend.
  - `ttfb` (`speed-list-page-trend.response.200.result.ttfb`; array of number, optional) — Time To First Byte trend.
  - `tti` (`speed-list-page-trend.response.200.result.tti`; array of number, optional) — Time To Interactive trend.

### 4XX

Failure response.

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

- `errors` (`speed-list-page-trend.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`speed-list-page-trend.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`speed-list-page-trend.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`speed-list-page-trend.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/speed/pages/methods/trend/index.md
