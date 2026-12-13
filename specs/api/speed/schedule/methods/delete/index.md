---
title: "Delete scheduled page test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete scheduled page test

Path: API Reference › Speed › Schedule

`DELETE /zones/{zone_id}/speed_api/schedule/{url}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/speed_api/schedule/{url}`

Deletes a scheduled test for a page.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`speed-delete-test-schedule.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `url` (`speed-delete-test-schedule.path.url`; string, required) — A URL.
  - example: `"example.com"`

## Query parameters

- `region` (`speed-delete-test-schedule.query.region`; string, optional) — A test region.
  - one of `"asia-east1"`, `"asia-northeast1"`, `"asia-northeast2"`, `"asia-south1"`, `"asia-southeast1"`, `"australia-southeast1"`, `"europe-north1"`, `"europe-southwest1"`, `"europe-west1"`, `"europe-west2"`, `"europe-west3"`, `"europe-west4"`, `"europe-west8"`, `"europe-west9"`, `"me-west1"`, `"southamerica-east1"`, `"us-central1"`, `"us-east1"`, `"us-east4"`, `"us-south1"`, `"us-west1"` · default: `"us-central1"`

## Code samples

### cf CLI

```cf
cf speed schedule delete <url>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/speed_api/schedule/$URL \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const schedule = await client.speed.schedule.delete('example.com', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(schedule.count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
schedule = client.speed.schedule.delete(
    url="example.com",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(schedule.count)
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
  schedule, err := client.Speed.Schedule.Delete(
    context.TODO(),
    "example.com",
    speed.ScheduleDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", schedule.Count)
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

Number of deleted tests.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "count": 1
  }
}
```

- `errors` (`speed-delete-test-schedule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`speed-delete-test-schedule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-delete-test-schedule.response.200.errors.message`; string, required)
- `messages` (`speed-delete-test-schedule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`speed-delete-test-schedule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`speed-delete-test-schedule.response.200.messages.message`; string, required)
- `success` (`speed-delete-test-schedule.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`speed-delete-test-schedule.response.200.result`; object, optional)
  - `count` (`speed-delete-test-schedule.response.200.result.count`; number, optional) — Number of items affected.
    - example: `1`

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

- `errors` (`speed-delete-test-schedule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`speed-delete-test-schedule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`speed-delete-test-schedule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`speed-delete-test-schedule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/speed/schedule/methods/delete/index.md
