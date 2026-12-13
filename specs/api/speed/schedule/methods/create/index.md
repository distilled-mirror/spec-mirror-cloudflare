---
title: "Create scheduled page test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create scheduled page test

Path: API Reference › Speed › Schedule

`POST /zones/{zone_id}/speed_api/schedule/{url}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/speed_api/schedule/{url}`

Creates a scheduled test for a page.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`speed-create-scheduled-test.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `url` (`speed-create-scheduled-test.path.url`; string, required) — A URL.
  - example: `"example.com"`

## Query parameters

- `region` (`speed-create-scheduled-test.query.region`; string, optional) — A test region.
  - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · default: `"us-central1"`
- `frequency` (`speed-create-scheduled-test.query.frequency`; string, optional) — The frequency of the scheduled test. Defaults to WEEKLY for free plans, DAILY for paid plans.
  - one of `"DAILY"`, `"WEEKLY"` · example: `"DAILY"`

## Code samples

### cf CLI

```cf
cf speed schedule create <url>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/speed_api/schedule/$URL \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const schedule = await client.speed.schedule.create('example.com', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(schedule.schedule);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
schedule = client.speed.schedule.create(
    url="example.com",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(schedule.schedule)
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
  schedule, err := client.Speed.Schedule.New(
    context.TODO(),
    "example.com",
    speed.ScheduleNewParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", schedule.Schedule)
}

```

### Terraform

```terraform
resource "cloudflare_observatory_scheduled_test" "example_observatory_scheduled_test" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  url = "example.com"
}

# Import an existing cloudflare_observatory_scheduled_test:
# Import using zone_id and url (region defaults to us-central1)
# terraform import cloudflare_observatory_scheduled_test.example '<zone_id>/<url>'
#
# Import with an explicit region (required when the schedule is not in us-central1)
# terraform import cloudflare_observatory_scheduled_test.example '<zone_id>/<url>/<region>'
```

## Responses

### 200

Page test schedule.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "schedule": {
      "frequency": "DAILY",
      "region": "us-central1",
      "url": "example.com"
    },
    "test": {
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
  }
}
```

- `errors` (`speed-create-scheduled-test.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`speed-create-scheduled-test.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-create-scheduled-test.response.200.errors.message`; string, required)
- `messages` (`speed-create-scheduled-test.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`speed-create-scheduled-test.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-create-scheduled-test.response.200.messages.message`; string, required)
- `success` (`speed-create-scheduled-test.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`speed-create-scheduled-test.response.200.result`; object, optional)
  - `schedule` (`speed-create-scheduled-test.response.200.result.schedule`; object, optional) — The test schedule.
    - `frequency` (`speed-create-scheduled-test.response.200.result.schedule.frequency`; string, optional) — The frequency of the test.
      - one of `"DAILY"`, `"WEEKLY"` · example: `"DAILY"`
    - `region` (`speed-create-scheduled-test.response.200.result.schedule.region`; string, optional) — A test region.
      - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
    - `url` (`speed-create-scheduled-test.response.200.result.schedule.url`; string, optional) — A URL.
      - example: `"example.com"`
  - `test` (`speed-create-scheduled-test.response.200.result.test`; object, optional)
    - `date` (`speed-create-scheduled-test.response.200.result.test.date`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `desktopReport` (`speed-create-scheduled-test.response.200.result.test.desktopReport`; object, optional) — The Lighthouse report.
      - `cls` (`speed-create-scheduled-test.response.200.result.test.desktopReport.cls`; number, optional) — Cumulative Layout Shift.
        - example: `100`
      - `deviceType` (`speed-create-scheduled-test.response.200.result.test.desktopReport.deviceType`; string, optional) — The type of device.
        - one of `"DESKTOP"`, `"MOBILE"` · example: `"DESKTOP"`
      - `error` (`speed-create-scheduled-test.response.200.result.test.desktopReport.error`; object, optional)
        - `code` (`speed-create-scheduled-test.response.200.result.test.desktopReport.error.code`; string, optional) — The error code of the Lighthouse result.
          - one of `"NOT_REACHABLE"`, `"DNS_FAILURE"`, `"NOT_HTML"`, `"LIGHTHOUSE_TIMEOUT"`, `"UNKNOWN"` · example: `"NOT_REACHABLE"`
        - `detail` (`speed-create-scheduled-test.response.200.result.test.desktopReport.error.detail`; string, optional) — Detailed error message.
          - example: `"Details: net::ERR_CONNECTION_CLOSED"`
        - `finalDisplayedUrl` (`speed-create-scheduled-test.response.200.result.test.desktopReport.error.finalDisplayedUrl`; string, optional) — The final URL displayed to the user.
          - example: `"example.com"`
      - `fcp` (`speed-create-scheduled-test.response.200.result.test.desktopReport.fcp`; number, optional) — First Contentful Paint.
        - example: `100`
      - `jsonReportUrl` (`speed-create-scheduled-test.response.200.result.test.desktopReport.jsonReportUrl`; string, optional) — The URL to the full Lighthouse JSON report.
      - `lcp` (`speed-create-scheduled-test.response.200.result.test.desktopReport.lcp`; number, optional) — Largest Contentful Paint.
        - example: `100`
      - `performanceScore` (`speed-create-scheduled-test.response.200.result.test.desktopReport.performanceScore`; number, optional) — The Lighthouse performance score.
        - example: `90`
      - `si` (`speed-create-scheduled-test.response.200.result.test.desktopReport.si`; number, optional) — Speed Index.
        - example: `100`
      - `state` (`speed-create-scheduled-test.response.200.result.test.desktopReport.state`; string, optional) — The state of the Lighthouse report.
        - one of `"RUNNING"`, `"COMPLETE"`, `"FAILED"` · example: `"COMPLETE"`
      - `tbt` (`speed-create-scheduled-test.response.200.result.test.desktopReport.tbt`; number, optional) — Total Blocking Time.
        - example: `100`
      - `ttfb` (`speed-create-scheduled-test.response.200.result.test.desktopReport.ttfb`; number, optional) — Time To First Byte.
        - example: `100`
      - `tti` (`speed-create-scheduled-test.response.200.result.test.desktopReport.tti`; number, optional) — Time To Interactive.
        - example: `100`
    - `id` (`speed-create-scheduled-test.response.200.result.test.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `mobileReport` (`speed-create-scheduled-test.response.200.result.test.mobileReport`; object, optional) — The Lighthouse report.
      - `cls` (`speed-create-scheduled-test.response.200.result.test.mobileReport.cls`; number, optional) — Cumulative Layout Shift.
        - example: `100`
      - `deviceType` (`speed-create-scheduled-test.response.200.result.test.mobileReport.deviceType`; string, optional) — The type of device.
        - one of `"DESKTOP"`, `"MOBILE"` · example: `"DESKTOP"`
      - `error` (`speed-create-scheduled-test.response.200.result.test.mobileReport.error`; object, optional)
        - `code` (`speed-create-scheduled-test.response.200.result.test.mobileReport.error.code`; string, optional) — The error code of the Lighthouse result.
          - one of `"NOT_REACHABLE"`, `"DNS_FAILURE"`, `"NOT_HTML"`, `"LIGHTHOUSE_TIMEOUT"`, `"UNKNOWN"` · example: `"NOT_REACHABLE"`
        - `detail` (`speed-create-scheduled-test.response.200.result.test.mobileReport.error.detail`; string, optional) — Detailed error message.
          - example: `"Details: net::ERR_CONNECTION_CLOSED"`
        - `finalDisplayedUrl` (`speed-create-scheduled-test.response.200.result.test.mobileReport.error.finalDisplayedUrl`; string, optional) — The final URL displayed to the user.
          - example: `"example.com"`
      - `fcp` (`speed-create-scheduled-test.response.200.result.test.mobileReport.fcp`; number, optional) — First Contentful Paint.
        - example: `100`
      - `jsonReportUrl` (`speed-create-scheduled-test.response.200.result.test.mobileReport.jsonReportUrl`; string, optional) — The URL to the full Lighthouse JSON report.
      - `lcp` (`speed-create-scheduled-test.response.200.result.test.mobileReport.lcp`; number, optional) — Largest Contentful Paint.
        - example: `100`
      - `performanceScore` (`speed-create-scheduled-test.response.200.result.test.mobileReport.performanceScore`; number, optional) — The Lighthouse performance score.
        - example: `90`
      - `si` (`speed-create-scheduled-test.response.200.result.test.mobileReport.si`; number, optional) — Speed Index.
        - example: `100`
      - `state` (`speed-create-scheduled-test.response.200.result.test.mobileReport.state`; string, optional) — The state of the Lighthouse report.
        - one of `"RUNNING"`, `"COMPLETE"`, `"FAILED"` · example: `"COMPLETE"`
      - `tbt` (`speed-create-scheduled-test.response.200.result.test.mobileReport.tbt`; number, optional) — Total Blocking Time.
        - example: `100`
      - `ttfb` (`speed-create-scheduled-test.response.200.result.test.mobileReport.ttfb`; number, optional) — Time To First Byte.
        - example: `100`
      - `tti` (`speed-create-scheduled-test.response.200.result.test.mobileReport.tti`; number, optional) — Time To Interactive.
        - example: `100`
    - `region` (`speed-create-scheduled-test.response.200.result.test.region`; object, optional) — A test region with a label.
      - `label` (`speed-create-scheduled-test.response.200.result.test.region.label`; string, optional)
        - example: `"Iowa, USA"`
      - `value` (`speed-create-scheduled-test.response.200.result.test.region.value`; string, optional) — A test region.
        - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
    - `scheduleFrequency` (`speed-create-scheduled-test.response.200.result.test.scheduleFrequency`; string, optional) — The frequency of the test.
      - one of `"DAILY"`, `"WEEKLY"` · example: `"DAILY"`
    - `url` (`speed-create-scheduled-test.response.200.result.test.url`; string, optional) — A URL.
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

- `errors` (`speed-create-scheduled-test.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`speed-create-scheduled-test.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`speed-create-scheduled-test.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`speed-create-scheduled-test.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/speed/schedule/methods/create/index.md
