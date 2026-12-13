---
title: "Update Zone Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Zone Subscription

Path: API Reference › Zones › Subscriptions

`PUT /zones/{zone_id}/subscription`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/subscription`

Updates zone subscriptions, either plan or add-ons. Updating to the `free` rate plan downgrades the zone to the Free plan, after which the zone has no zone subscription.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`zone-subscription-update-zone-subscription.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `app` (`zone-subscription-update-zone-subscription.app`; object, optional, deprecated) — Cloudflare Apps Marketplace is sunset. This field is retained for legacy grandfathered app subscriptions only.
  - `install_id` (`zone-subscription-update-zone-subscription.app.install_id`; string, optional, deprecated) — app install id.
- `component_values` (`zone-subscription-update-zone-subscription.component_values`; array of object, optional) — Configurable component values for the subscription.
  - `default` (`zone-subscription-update-zone-subscription.component_values.default`; number, optional) — The default amount assigned.
    - example: `5`
  - `display_name` (`zone-subscription-update-zone-subscription.component_values.display_name`; string, optional) — A human-readable version of the component name.
    - example: `"Page Rules"`
  - `kind` (`zone-subscription-update-zone-subscription.component_values.kind`; string, optional) — The type of component value. "enum" for discrete values (including boolean on/off toggles where 0=off and 1=on), "sum" for countable quantities, "usage" for metered billing components.
    - one of `"enum"`, `"sum"`, `"usage"` · example: `"sum"`
  - `name` (`zone-subscription-update-zone-subscription.component_values.name`; string, optional) — The name of the component value.
    - example: `"page_rules"`
  - `price` (`zone-subscription-update-zone-subscription.component_values.price`; number, optional) — The unit price for the component value.
    - example: `5`
  - `value` (`zone-subscription-update-zone-subscription.component_values.value`; number, optional) — The amount of the component value assigned.
    - example: `20`
- `frequency` (`zone-subscription-update-zone-subscription.frequency`; string, optional) — How often the subscription is renewed automatically.
  - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"` · example: `"monthly"`
- `rate_plan` (`zone-subscription-update-zone-subscription.rate_plan`; object, optional) — The rate plan applied to the subscription.
  - `currency` (`zone-subscription-update-zone-subscription.rate_plan.currency`; string, optional) — The currency applied to the rate plan subscription.
    - example: `"USD"`
  - `externally_managed` (`zone-subscription-update-zone-subscription.rate_plan.externally_managed`; boolean, optional) — Whether this rate plan is managed externally from Cloudflare.
    - example: `false`
  - `id` (`zone-subscription-update-zone-subscription.rate_plan.id`; string, optional) — The ID of the rate plan.
    - example: `"business"`
  - `is_contract` (`zone-subscription-update-zone-subscription.rate_plan.is_contract`; boolean, optional) — Whether a rate plan is enterprise-based (or newly adopted term contract).
    - example: `false`
  - `public_name` (`zone-subscription-update-zone-subscription.rate_plan.public_name`; string, optional) — The full name of the rate plan.
    - example: `"Business Plan"`
  - `scope` (`zone-subscription-update-zone-subscription.rate_plan.scope`; string, optional) — The scope that this rate plan applies to.
    - example: `"zone"`
  - `sets` (`zone-subscription-update-zone-subscription.rate_plan.sets`; array of string, optional) — The list of sets this rate plan applies to. Returns array of strings.
    - example: `[]`
- `zone` (`zone-subscription-update-zone-subscription.zone`; object, optional) — A simple zone object. May have null properties if not a zone subscription.

## Example request

```json
{
  "app": {
    "install_id": "string"
  },
  "component_values": [
    {
      "default": 5,
      "display_name": "Page Rules",
      "kind": "sum",
      "name": "page_rules",
      "price": 5,
      "value": 20
    }
  ],
  "frequency": "monthly",
  "rate_plan": {
    "currency": "USD",
    "externally_managed": false,
    "id": "business",
    "is_contract": false,
    "public_name": "Business Plan",
    "scope": "zone",
    "sets": []
  },
  "zone": {}
}
```

## Code samples

### cf CLI

```cf
cf zones subscriptions update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/subscription \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"currency":"USD","current_period_end":"2014-03-31T12:20:00Z","current_period_start":"2014-05-11T12:20:00Z","frequency":"monthly","id":"506e3185e9c882d175a2d0cb0093d9f2","price":20,"state":"Paid"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subscription = await client.zones.subscriptions.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(subscription.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subscription = client.zones.subscriptions.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(subscription.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/shared"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  subscription, err := client.Zones.Subscriptions.Update(context.TODO(), zones.SubscriptionUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Subscription: shared.SubscriptionParam{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subscription.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zone_subscription" "example_zone_subscription" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  frequency = "monthly"
  rate_plan = {
    id = "free"
    currency = "USD"
    externally_managed = false
    is_contract = false
    public_name = "Business Plan"
    scope = "zone"
    sets = ["string"]
  }
}

# Import an existing cloudflare_zone_subscription:
# terraform import cloudflare_zone_subscription.example '<zone_id>'
```

## Responses

### 200

Update Zone Subscription response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "app": {
      "install_id": "string"
    },
    "component_values": [
      {
        "default": 5,
        "display_name": "Page Rules",
        "kind": "sum",
        "name": "page_rules",
        "price": 5,
        "value": 20
      }
    ],
    "currency": "USD",
    "current_period_end": "2014-03-31T12:20:00Z",
    "current_period_start": "2014-05-11T12:20:00Z",
    "frequency": "weekly",
    "id": "506e3185e9c882d175a2d0cb0093d9f2",
    "price": 20,
    "rate_plan": {
      "currency": "USD",
      "externally_managed": false,
      "id": "business",
      "is_contract": false,
      "public_name": "Business Plan",
      "scope": "zone",
      "sets": []
    },
    "state": "Paid",
    "zone": {
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "name": "example.com"
    }
  },
  "success": true
}
```

- `errors` (`zone-subscription-update-zone-subscription.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-subscription-update-zone-subscription.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-subscription-update-zone-subscription.response.200.errors.message`; string, required)
- `messages` (`zone-subscription-update-zone-subscription.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-subscription-update-zone-subscription.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-subscription-update-zone-subscription.response.200.messages.message`; string, required)
- `result` (`zone-subscription-update-zone-subscription.response.200.result`; object, required)
  - `app` (`zone-subscription-update-zone-subscription.response.200.result.app`; object, optional, deprecated) — Cloudflare Apps Marketplace is sunset. This field is retained for legacy grandfathered app subscriptions only.
    - `install_id` (`zone-subscription-update-zone-subscription.response.200.result.app.install_id`; string, optional, deprecated) — app install id.
  - `component_values` (`zone-subscription-update-zone-subscription.response.200.result.component_values`; array of object, optional) — Configurable component values for the subscription.
    - `default` (`zone-subscription-update-zone-subscription.response.200.result.component_values.default`; number, optional) — The default amount assigned.
      - example: `5`
    - `display_name` (`zone-subscription-update-zone-subscription.response.200.result.component_values.display_name`; string, optional) — A human-readable version of the component name.
      - example: `"Page Rules"`
    - `kind` (`zone-subscription-update-zone-subscription.response.200.result.component_values.kind`; string, optional) — The type of component value. "enum" for discrete values (including boolean on/off toggles where 0=off and 1=on), "sum" for countable quantities, "usage" for metered billing components.
      - one of `"enum"`, `"sum"`, `"usage"` · example: `"sum"`
    - `name` (`zone-subscription-update-zone-subscription.response.200.result.component_values.name`; string, optional) — The name of the component value.
      - example: `"page_rules"`
    - `price` (`zone-subscription-update-zone-subscription.response.200.result.component_values.price`; number, optional) — The unit price for the component value.
      - example: `5`
    - `value` (`zone-subscription-update-zone-subscription.response.200.result.component_values.value`; number, optional) — The amount of the component value assigned.
      - example: `20`
  - `currency` (`zone-subscription-update-zone-subscription.response.200.result.currency`; string, optional) — The monetary unit in which pricing information is displayed.
    - example: `"USD"`
  - `current_period_end` (`zone-subscription-update-zone-subscription.response.200.result.current_period_end`; string, optional) — The end of the current period and also when the next billing is due.
    - format: `date-time` · example: `"2014-03-31T12:20:00Z"`
  - `current_period_start` (`zone-subscription-update-zone-subscription.response.200.result.current_period_start`; string, optional) — When the current billing period started. May match initial_period_start if this is the first period.
    - format: `date-time` · example: `"2014-05-11T12:20:00Z"`
  - `frequency` (`zone-subscription-update-zone-subscription.response.200.result.frequency`; string, optional) — How often the subscription is renewed automatically (computed field).
    - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"`, `"not-applicable"` · example: `"monthly"`
  - `id` (`zone-subscription-update-zone-subscription.response.200.result.id`; string, optional) — Subscription identifier tag.
    - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`
  - `price` (`zone-subscription-update-zone-subscription.response.200.result.price`; number, optional) — The price of the subscription that will be billed, in US dollars.
    - example: `20`
  - `rate_plan` (`zone-subscription-update-zone-subscription.response.200.result.rate_plan`; object, optional) — The rate plan applied to the subscription.
    - `currency` (`zone-subscription-update-zone-subscription.response.200.result.rate_plan.currency`; string, optional) — The currency applied to the rate plan subscription.
      - example: `"USD"`
    - `externally_managed` (`zone-subscription-update-zone-subscription.response.200.result.rate_plan.externally_managed`; boolean, optional) — Whether this rate plan is managed externally from Cloudflare.
      - example: `false`
    - `id` (`zone-subscription-update-zone-subscription.response.200.result.rate_plan.id`; string, optional) — The ID of the rate plan.
      - example: `"business"`
    - `is_contract` (`zone-subscription-update-zone-subscription.response.200.result.rate_plan.is_contract`; boolean, optional) — Whether a rate plan is enterprise-based (or newly adopted term contract).
      - example: `false`
    - `public_name` (`zone-subscription-update-zone-subscription.response.200.result.rate_plan.public_name`; string, optional) — The full name of the rate plan.
      - example: `"Business Plan"`
    - `scope` (`zone-subscription-update-zone-subscription.response.200.result.rate_plan.scope`; string, optional) — The scope that this rate plan applies to.
      - example: `"zone"`
    - `sets` (`zone-subscription-update-zone-subscription.response.200.result.rate_plan.sets`; array of string, optional) — The list of sets this rate plan applies to. Returns array of strings.
      - example: `[]`
  - `state` (`zone-subscription-update-zone-subscription.response.200.result.state`; string, optional) — The state that the subscription is in.
    - one of `"Trial"`, `"Provisioned"`, `"Paid"`, `"AwaitingPayment"`, `"Cancelled"`, `"Failed"`, `"Expired"` · example: `"Paid"`
  - `zone` (`zone-subscription-update-zone-subscription.response.200.result.zone`; object, optional) — A simple zone object. May have null properties if not a zone subscription.
    - `id` (`zone-subscription-update-zone-subscription.response.200.result.zone.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`zone-subscription-update-zone-subscription.response.200.result.zone.name`; string, optional) — The domain name
      - maxLength: `253` · pattern: `^([a-zA-Z0-9][\-a-zA-Z0-9]*\.)+[\-a-zA-Z0-9]{2,20}$` · example: `"example.com"`
- `success` (`zone-subscription-update-zone-subscription.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update Zone Subscription response failure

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

- `errors` (`zone-subscription-update-zone-subscription.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-subscription-update-zone-subscription.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-subscription-update-zone-subscription.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-subscription-update-zone-subscription.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/subscriptions/methods/update/index.md
