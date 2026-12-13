---
title: "List tested webpages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tested webpages

Path: API Reference › Speed › Pages

`GET /zones/{zone_id}/speed_api/pages`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/speed_api/pages`

Lists all webpages which have been tested.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`speed-list-pages.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf speed pages list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/speed_api/pages \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const pageListResponse of client.speed.pages.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(pageListResponse.region);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.speed.pages.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.region)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/speed"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Speed.Pages.List(context.TODO(), speed.PageListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of pages.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "region": {
        "label": "Iowa, USA",
        "value": "us-central1"
      },
      "scheduleFrequency": "DAILY",
      "tests": [
        {
          "date": "2014-01-01T05:20:00.12345Z",
          "desktopReport": {
            "cls": 100,
            "deviceType": "DESKTOP",
            "error": {
              "code": "NOT_REACHABLE",
              "detail": "Details: net::ERR_CONNECTION_CLOSED",
              "finalDisplayedUrl": "example.com"
            },
            "fcp": 100,
            "jsonReportUrl": "string",
            "lcp": 100,
            "performanceScore": 90,
            "si": 100,
            "state": "COMPLETE",
            "tbt": 100,
            "ttfb": 100,
            "tti": 100
          },
          "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
          "mobileReport": {
            "cls": 100,
            "deviceType": "DESKTOP",
            "error": {
              "code": "NOT_REACHABLE",
              "detail": "Details: net::ERR_CONNECTION_CLOSED",
              "finalDisplayedUrl": "example.com"
            },
            "fcp": 100,
            "jsonReportUrl": "string",
            "lcp": 100,
            "performanceScore": 90,
            "si": 100,
            "state": "COMPLETE",
            "tbt": 100,
            "ttfb": 100,
            "tti": 100
          },
          "region": {
            "label": "Iowa, USA",
            "value": "us-central1"
          },
          "scheduleFrequency": "DAILY",
          "url": "example.com"
        }
      ],
      "url": "example.com"
    }
  ]
}
```

- `errors` (`speed-list-pages.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`speed-list-pages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-list-pages.response.200.errors.message`; string, required)
- `messages` (`speed-list-pages.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`speed-list-pages.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-list-pages.response.200.messages.message`; string, required)
- `success` (`speed-list-pages.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`speed-list-pages.response.200.result`; array of object, optional)
  - `region` (`speed-list-pages.response.200.result.region`; object, optional) — A test region with a label.
    - `label` (`speed-list-pages.response.200.result.region.label`; string, optional)
      - example: `"Iowa, USA"`
    - `value` (`speed-list-pages.response.200.result.region.value`; string, optional) — A test region.
      - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
  - `scheduleFrequency` (`speed-list-pages.response.200.result.scheduleFrequency`; string, optional) — The frequency of the test.
    - one of `"DAILY"`, `"WEEKLY"` · example: `"DAILY"`
  - `tests` (`speed-list-pages.response.200.result.tests`; array of object, optional)
    - `date` (`speed-list-pages.response.200.result.tests.date`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `desktopReport` (`speed-list-pages.response.200.result.tests.desktopReport`; object, optional) — The Lighthouse report.
      - `cls` (`speed-list-pages.response.200.result.tests.desktopReport.cls`; number, optional) — Cumulative Layout Shift.
        - example: `100`
      - `deviceType` (`speed-list-pages.response.200.result.tests.desktopReport.deviceType`; string, optional) — The type of device.
        - one of `"DESKTOP"`, `"MOBILE"` · example: `"DESKTOP"`
      - `error` (`speed-list-pages.response.200.result.tests.desktopReport.error`; object, optional)
        - `code` (`speed-list-pages.response.200.result.tests.desktopReport.error.code`; string, optional) — The error code of the Lighthouse result.
          - one of `"NOT_REACHABLE"`, `"DNS_FAILURE"`, `"NOT_HTML"`, `"LIGHTHOUSE_TIMEOUT"`, `"UNKNOWN"` · example: `"NOT_REACHABLE"`
        - `detail` (`speed-list-pages.response.200.result.tests.desktopReport.error.detail`; string, optional) — Detailed error message.
          - example: `"Details: net::ERR_CONNECTION_CLOSED"`
        - `finalDisplayedUrl` (`speed-list-pages.response.200.result.tests.desktopReport.error.finalDisplayedUrl`; string, optional) — The final URL displayed to the user.
          - example: `"example.com"`
      - `fcp` (`speed-list-pages.response.200.result.tests.desktopReport.fcp`; number, optional) — First Contentful Paint.
        - example: `100`
      - `jsonReportUrl` (`speed-list-pages.response.200.result.tests.desktopReport.jsonReportUrl`; string, optional) — The URL to the full Lighthouse JSON report.
      - `lcp` (`speed-list-pages.response.200.result.tests.desktopReport.lcp`; number, optional) — Largest Contentful Paint.
        - example: `100`
      - `performanceScore` (`speed-list-pages.response.200.result.tests.desktopReport.performanceScore`; number, optional) — The Lighthouse performance score.
        - example: `90`
      - `si` (`speed-list-pages.response.200.result.tests.desktopReport.si`; number, optional) — Speed Index.
        - example: `100`
      - `state` (`speed-list-pages.response.200.result.tests.desktopReport.state`; string, optional) — The state of the Lighthouse report.
        - one of `"RUNNING"`, `"COMPLETE"`, `"FAILED"` · example: `"COMPLETE"`
      - `tbt` (`speed-list-pages.response.200.result.tests.desktopReport.tbt`; number, optional) — Total Blocking Time.
        - example: `100`
      - `ttfb` (`speed-list-pages.response.200.result.tests.desktopReport.ttfb`; number, optional) — Time To First Byte.
        - example: `100`
      - `tti` (`speed-list-pages.response.200.result.tests.desktopReport.tti`; number, optional) — Time To Interactive.
        - example: `100`
    - `id` (`speed-list-pages.response.200.result.tests.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `mobileReport` (`speed-list-pages.response.200.result.tests.mobileReport`; object, optional) — The Lighthouse report.
      - `cls` (`speed-list-pages.response.200.result.tests.mobileReport.cls`; number, optional) — Cumulative Layout Shift.
        - example: `100`
      - `deviceType` (`speed-list-pages.response.200.result.tests.mobileReport.deviceType`; string, optional) — The type of device.
        - one of `"DESKTOP"`, `"MOBILE"` · example: `"DESKTOP"`
      - `error` (`speed-list-pages.response.200.result.tests.mobileReport.error`; object, optional)
        - `code` (`speed-list-pages.response.200.result.tests.mobileReport.error.code`; string, optional) — The error code of the Lighthouse result.
          - one of `"NOT_REACHABLE"`, `"DNS_FAILURE"`, `"NOT_HTML"`, `"LIGHTHOUSE_TIMEOUT"`, `"UNKNOWN"` · example: `"NOT_REACHABLE"`
        - `detail` (`speed-list-pages.response.200.result.tests.mobileReport.error.detail`; string, optional) — Detailed error message.
          - example: `"Details: net::ERR_CONNECTION_CLOSED"`
        - `finalDisplayedUrl` (`speed-list-pages.response.200.result.tests.mobileReport.error.finalDisplayedUrl`; string, optional) — The final URL displayed to the user.
          - example: `"example.com"`
      - `fcp` (`speed-list-pages.response.200.result.tests.mobileReport.fcp`; number, optional) — First Contentful Paint.
        - example: `100`
      - `jsonReportUrl` (`speed-list-pages.response.200.result.tests.mobileReport.jsonReportUrl`; string, optional) — The URL to the full Lighthouse JSON report.
      - `lcp` (`speed-list-pages.response.200.result.tests.mobileReport.lcp`; number, optional) — Largest Contentful Paint.
        - example: `100`
      - `performanceScore` (`speed-list-pages.response.200.result.tests.mobileReport.performanceScore`; number, optional) — The Lighthouse performance score.
        - example: `90`
      - `si` (`speed-list-pages.response.200.result.tests.mobileReport.si`; number, optional) — Speed Index.
        - example: `100`
      - `state` (`speed-list-pages.response.200.result.tests.mobileReport.state`; string, optional) — The state of the Lighthouse report.
        - one of `"RUNNING"`, `"COMPLETE"`, `"FAILED"` · example: `"COMPLETE"`
      - `tbt` (`speed-list-pages.response.200.result.tests.mobileReport.tbt`; number, optional) — Total Blocking Time.
        - example: `100`
      - `ttfb` (`speed-list-pages.response.200.result.tests.mobileReport.ttfb`; number, optional) — Time To First Byte.
        - example: `100`
      - `tti` (`speed-list-pages.response.200.result.tests.mobileReport.tti`; number, optional) — Time To Interactive.
        - example: `100`
    - `region` (`speed-list-pages.response.200.result.tests.region`; object, optional) — A test region with a label.
      - `label` (`speed-list-pages.response.200.result.tests.region.label`; string, optional)
        - example: `"Iowa, USA"`
      - `value` (`speed-list-pages.response.200.result.tests.region.value`; string, optional) — A test region.
        - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
    - `scheduleFrequency` (`speed-list-pages.response.200.result.tests.scheduleFrequency`; string, optional) — The frequency of the test.
      - one of `"DAILY"`, `"WEEKLY"` · example: `"DAILY"`
    - `url` (`speed-list-pages.response.200.result.tests.url`; string, optional) — A URL.
      - example: `"example.com"`
  - `url` (`speed-list-pages.response.200.result.url`; string, optional) — A URL.
    - example: `"example.com"`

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

- `errors` (`speed-list-pages.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`speed-list-pages.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`speed-list-pages.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`speed-list-pages.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/speed/pages/methods/list/index.md
