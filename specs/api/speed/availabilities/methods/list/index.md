---
title: "Get quota and availability"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get quota and availability

Path: API Reference › Speed › Availabilities

`GET /zones/{zone_id}/speed_api/availabilities`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/speed_api/availabilities`

Retrieves quota for all plans, as well as the current zone quota.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`speed-get-availabilities.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf speed availabilities list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/speed_api/availabilities \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const availability = await client.speed.availabilities.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(availability.quota);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
availability = client.speed.availabilities.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(availability.quota)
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
  availability, err := client.Speed.Availabilities.List(context.TODO(), speed.AvailabilityListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", availability.Quota)
}

```

## Responses

### 200

Page test availability.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "quota": {
      "plan": "free",
      "quotasPerPlan": {
        "value": {
          "business": 1,
          "enterprise": 1,
          "free": 1,
          "pro": 1
        }
      },
      "remainingSchedules": 1,
      "remainingTests": 30,
      "scheduleQuotasPerPlan": {
        "value": {
          "business": 1,
          "enterprise": 1,
          "free": 1,
          "pro": 1
        }
      }
    },
    "regions": [
      {
        "label": "Iowa, USA",
        "value": "us-central1"
      }
    ],
    "regionsPerPlan": {
      "business": [
        {
          "label": "Iowa, USA",
          "value": "us-central1"
        }
      ],
      "enterprise": [
        {
          "label": "Iowa, USA",
          "value": "us-central1"
        }
      ],
      "free": [
        {
          "label": "Iowa, USA",
          "value": "us-central1"
        }
      ],
      "pro": [
        {
          "label": "Iowa, USA",
          "value": "us-central1"
        }
      ]
    }
  }
}
```

- `errors` (`speed-get-availabilities.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`speed-get-availabilities.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-get-availabilities.response.200.errors.message`; string, required)
- `messages` (`speed-get-availabilities.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`speed-get-availabilities.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-get-availabilities.response.200.messages.message`; string, required)
- `success` (`speed-get-availabilities.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`speed-get-availabilities.response.200.result`; object, optional)
  - `quota` (`speed-get-availabilities.response.200.result.quota`; object, optional)
    - `plan` (`speed-get-availabilities.response.200.result.quota.plan`; string, optional) — Cloudflare plan.
      - example: `"free"`
    - `quotasPerPlan` (`speed-get-availabilities.response.200.result.quota.quotasPerPlan`; object, optional) — The number of tests available per plan.
      - `value` (`speed-get-availabilities.response.200.result.quota.quotasPerPlan.value`; object, optional) — Counts per account plan.
        - `business` (`speed-get-availabilities.response.200.result.quota.quotasPerPlan.value.business`; integer, optional)
          - example: `1`
        - `enterprise` (`speed-get-availabilities.response.200.result.quota.quotasPerPlan.value.enterprise`; integer, optional)
          - example: `1`
        - `free` (`speed-get-availabilities.response.200.result.quota.quotasPerPlan.value.free`; integer, optional)
          - example: `1`
        - `pro` (`speed-get-availabilities.response.200.result.quota.quotasPerPlan.value.pro`; integer, optional)
          - example: `1`
    - `remainingSchedules` (`speed-get-availabilities.response.200.result.quota.remainingSchedules`; number, optional) — The number of remaining schedules available.
      - example: `1`
    - `remainingTests` (`speed-get-availabilities.response.200.result.quota.remainingTests`; number, optional) — The number of remaining tests available.
      - example: `30`
    - `scheduleQuotasPerPlan` (`speed-get-availabilities.response.200.result.quota.scheduleQuotasPerPlan`; object, optional) — The number of schedules available per plan.
      - `value` (`speed-get-availabilities.response.200.result.quota.scheduleQuotasPerPlan.value`; object, optional) — Counts per account plan.
        - `business` (`speed-get-availabilities.response.200.result.quota.scheduleQuotasPerPlan.value.business`; integer, optional)
          - example: `1`
        - `enterprise` (`speed-get-availabilities.response.200.result.quota.scheduleQuotasPerPlan.value.enterprise`; integer, optional)
          - example: `1`
        - `free` (`speed-get-availabilities.response.200.result.quota.scheduleQuotasPerPlan.value.free`; integer, optional)
          - example: `1`
        - `pro` (`speed-get-availabilities.response.200.result.quota.scheduleQuotasPerPlan.value.pro`; integer, optional)
          - example: `1`
  - `regions` (`speed-get-availabilities.response.200.result.regions`; array of object, optional)
    - `label` (`speed-get-availabilities.response.200.result.regions.label`; string, optional)
      - example: `"Iowa, USA"`
    - `value` (`speed-get-availabilities.response.200.result.regions.value`; string, optional) — A test region.
      - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
  - `regionsPerPlan` (`speed-get-availabilities.response.200.result.regionsPerPlan`; object, optional) — Available regions.
    - `business` (`speed-get-availabilities.response.200.result.regionsPerPlan.business`; array of object, optional)
      - `label` (`speed-get-availabilities.response.200.result.regionsPerPlan.business.label`; string, optional)
        - example: `"Iowa, USA"`
      - `value` (`speed-get-availabilities.response.200.result.regionsPerPlan.business.value`; string, optional) — A test region.
        - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
    - `enterprise` (`speed-get-availabilities.response.200.result.regionsPerPlan.enterprise`; array of object, optional)
      - `label` (`speed-get-availabilities.response.200.result.regionsPerPlan.enterprise.label`; string, optional)
        - example: `"Iowa, USA"`
      - `value` (`speed-get-availabilities.response.200.result.regionsPerPlan.enterprise.value`; string, optional) — A test region.
        - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
    - `free` (`speed-get-availabilities.response.200.result.regionsPerPlan.free`; array of object, optional)
      - `label` (`speed-get-availabilities.response.200.result.regionsPerPlan.free.label`; string, optional)
        - example: `"Iowa, USA"`
      - `value` (`speed-get-availabilities.response.200.result.regionsPerPlan.free.value`; string, optional) — A test region.
        - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`
    - `pro` (`speed-get-availabilities.response.200.result.regionsPerPlan.pro`; array of object, optional)
      - `label` (`speed-get-availabilities.response.200.result.regionsPerPlan.pro.label`; string, optional)
        - example: `"Iowa, USA"`
      - `value` (`speed-get-availabilities.response.200.result.regionsPerPlan.pro.value`; string, optional) — A test region.
        - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · example: `"us-central1"`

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

- `errors` (`speed-get-availabilities.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`speed-get-availabilities.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`speed-get-availabilities.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`speed-get-availabilities.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/speed/availabilities/methods/list/index.md
