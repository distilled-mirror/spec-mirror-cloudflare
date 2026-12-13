---
title: "List Available Plans"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Available Plans

Path: API Reference › Zones › Plans

`GET /zones/{zone_id}/available_plans`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/available_plans`

Lists available plans the zone can subscribe to.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`zone-rate-plan-list-available-plans.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zones plans list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/available_plans \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const availableRatePlan of client.zones.plans.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(availableRatePlan.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zones.plans.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Zones.Plans.List(context.TODO(), zones.PlanListParams{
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

List Available Plans response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "can_subscribe": true,
      "currency": "USD",
      "externally_managed": false,
      "frequency": "monthly",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "is_subscribed": false,
      "legacy_id": "free",
      "name": "Free Plan",
      "price": 0
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`zone-rate-plan-list-available-plans.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-rate-plan-list-available-plans.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-rate-plan-list-available-plans.response.200.errors.message`; string, required)
- `messages` (`zone-rate-plan-list-available-plans.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-rate-plan-list-available-plans.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-rate-plan-list-available-plans.response.200.messages.message`; string, required)
- `result` (`zone-rate-plan-list-available-plans.response.200.result`; array of object, required)
  - `can_subscribe` (`zone-rate-plan-list-available-plans.response.200.result.can_subscribe`; boolean, optional) — Indicates whether you can subscribe to this plan.
    - default: `false` · example: `true`
  - `currency` (`zone-rate-plan-list-available-plans.response.200.result.currency`; string, optional) — The monetary unit in which pricing information is displayed.
    - example: `"USD"`
  - `externally_managed` (`zone-rate-plan-list-available-plans.response.200.result.externally_managed`; boolean, optional) — Indicates whether this plan is managed externally.
    - default: `false` · example: `false`
  - `frequency` (`zone-rate-plan-list-available-plans.response.200.result.frequency`; string, optional) — The frequency at which you will be billed for this plan.
    - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"` · example: `"monthly"`
  - `id` (`zone-rate-plan-list-available-plans.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `is_subscribed` (`zone-rate-plan-list-available-plans.response.200.result.is_subscribed`; boolean, optional) — Indicates whether you are currently subscribed to this plan.
    - default: `false` · example: `false`
  - `legacy_id` (`zone-rate-plan-list-available-plans.response.200.result.legacy_id`; string, optional) — The legacy identifier for this rate plan, if any.
    - example: `"free"`
  - `name` (`zone-rate-plan-list-available-plans.response.200.result.name`; string, optional) — The plan name.
    - maxLength: `80` · example: `"Free Plan"`
  - `price` (`zone-rate-plan-list-available-plans.response.200.result.price`; number, optional) — The amount you will be billed for this plan.
    - example: `0`
- `success` (`zone-rate-plan-list-available-plans.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`zone-rate-plan-list-available-plans.response.200.result_info`; object, optional)
  - `count` (`zone-rate-plan-list-available-plans.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`zone-rate-plan-list-available-plans.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`zone-rate-plan-list-available-plans.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`zone-rate-plan-list-available-plans.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List Available Plans response failure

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

- `errors` (`zone-rate-plan-list-available-plans.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-rate-plan-list-available-plans.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-rate-plan-list-available-plans.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-rate-plan-list-available-plans.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/plans/methods/list/index.md
