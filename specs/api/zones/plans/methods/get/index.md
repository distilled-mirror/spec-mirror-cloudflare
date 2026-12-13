---
title: "Available Plan Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Available Plan Details

Path: API Reference › Zones › Plans

`GET /zones/{zone_id}/available_plans/{plan_identifier}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/available_plans/{plan_identifier}`

Details of the available plan that the zone can subscribe to.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `plan_identifier` (`zone-rate-plan-available-plan-details.path.plan_identifier`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`zone-rate-plan-available-plan-details.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zones plans get <plan-identifier>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/available_plans/$PLAN_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const availableRatePlan = await client.zones.plans.get('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(availableRatePlan.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
available_rate_plan = client.zones.plans.get(
    plan_identifier="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(available_rate_plan.id)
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
  availableRatePlan, err := client.Zones.Plans.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    zones.PlanGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", availableRatePlan.ID)
}

```

## Responses

### 200

Available Plan Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "can_subscribe": true,
    "currency": "USD",
    "externally_managed": false,
    "frequency": "monthly",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "is_subscribed": false,
    "legacy_id": "free",
    "name": "Free Plan",
    "price": 0
  },
  "success": true
}
```

- `errors` (`zone-rate-plan-available-plan-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-rate-plan-available-plan-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-rate-plan-available-plan-details.response.200.errors.message`; string, required)
- `messages` (`zone-rate-plan-available-plan-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-rate-plan-available-plan-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-rate-plan-available-plan-details.response.200.messages.message`; string, required)
- `result` (`zone-rate-plan-available-plan-details.response.200.result`; object, required)
  - `can_subscribe` (`zone-rate-plan-available-plan-details.response.200.result.can_subscribe`; boolean, optional) — Indicates whether you can subscribe to this plan.
    - default: `false` · example: `true`
  - `currency` (`zone-rate-plan-available-plan-details.response.200.result.currency`; string, optional) — The monetary unit in which pricing information is displayed.
    - example: `"USD"`
  - `externally_managed` (`zone-rate-plan-available-plan-details.response.200.result.externally_managed`; boolean, optional) — Indicates whether this plan is managed externally.
    - default: `false` · example: `false`
  - `frequency` (`zone-rate-plan-available-plan-details.response.200.result.frequency`; string, optional) — The frequency at which you will be billed for this plan.
    - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"` · example: `"monthly"`
  - `id` (`zone-rate-plan-available-plan-details.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `is_subscribed` (`zone-rate-plan-available-plan-details.response.200.result.is_subscribed`; boolean, optional) — Indicates whether you are currently subscribed to this plan.
    - default: `false` · example: `false`
  - `legacy_id` (`zone-rate-plan-available-plan-details.response.200.result.legacy_id`; string, optional) — The legacy identifier for this rate plan, if any.
    - example: `"free"`
  - `name` (`zone-rate-plan-available-plan-details.response.200.result.name`; string, optional) — The plan name.
    - maxLength: `80` · example: `"Free Plan"`
  - `price` (`zone-rate-plan-available-plan-details.response.200.result.price`; number, optional) — The amount you will be billed for this plan.
    - example: `0`
- `success` (`zone-rate-plan-available-plan-details.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Available Plan Details response failure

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

- `errors` (`zone-rate-plan-available-plan-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-rate-plan-available-plan-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-rate-plan-available-plan-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-rate-plan-available-plan-details.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/plans/methods/get/index.md
