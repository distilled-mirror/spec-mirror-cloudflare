---
title: "Create Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Subscription

Path: API Reference › Accounts › Subscriptions

`POST /{account_or_zone}/{account_or_zone_id}/subscriptions`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/subscriptions`

Creates an account or zone subscription.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`account-subscriptions-create-subscription.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`account-subscriptions-create-subscription.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `app` (`account-subscriptions-create-subscription.app`; object, optional, deprecated) — Cloudflare Apps Marketplace is sunset. This field is retained for legacy grandfathered app subscriptions only.
  - `install_id` (`account-subscriptions-create-subscription.app.install_id`; string, optional, deprecated) — app install id.
- `component_values` (`account-subscriptions-create-subscription.component_values`; array of object, optional) — Configurable component values for the subscription.
  - `default` (`account-subscriptions-create-subscription.component_values.default`; number, optional) — The default amount assigned.
    - example: `5`
  - `display_name` (`account-subscriptions-create-subscription.component_values.display_name`; string, optional) — A human-readable version of the component name.
    - example: `"Page Rules"`
  - `kind` (`account-subscriptions-create-subscription.component_values.kind`; string, optional) — The type of component value. "enum" for discrete values (including boolean on/off toggles where 0=off and 1=on), "sum" for countable quantities, "usage" for metered billing components.
    - one of `"enum"`, `"sum"`, `"usage"` · example: `"sum"`
  - `name` (`account-subscriptions-create-subscription.component_values.name`; string, optional) — The name of the component value.
    - example: `"page_rules"`
  - `price` (`account-subscriptions-create-subscription.component_values.price`; number, optional) — The unit price for the component value.
    - example: `5`
  - `value` (`account-subscriptions-create-subscription.component_values.value`; number, optional) — The amount of the component value assigned.
    - example: `20`
- `frequency` (`account-subscriptions-create-subscription.frequency`; string, optional) — How often the subscription is renewed automatically.
  - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"` · example: `"monthly"`
- `rate_plan` (`account-subscriptions-create-subscription.rate_plan`; object, optional) — The rate plan applied to the subscription.
  - `currency` (`account-subscriptions-create-subscription.rate_plan.currency`; string, optional) — The currency applied to the rate plan subscription.
    - example: `"USD"`
  - `externally_managed` (`account-subscriptions-create-subscription.rate_plan.externally_managed`; boolean, optional) — Whether this rate plan is managed externally from Cloudflare.
    - example: `false`
  - `id` (`account-subscriptions-create-subscription.rate_plan.id`; string, optional) — The ID of the rate plan.
    - example: `"business"`
  - `is_contract` (`account-subscriptions-create-subscription.rate_plan.is_contract`; boolean, optional) — Whether a rate plan is enterprise-based (or newly adopted term contract).
    - example: `false`
  - `public_name` (`account-subscriptions-create-subscription.rate_plan.public_name`; string, optional) — The full name of the rate plan.
    - example: `"Business Plan"`
  - `scope` (`account-subscriptions-create-subscription.rate_plan.scope`; string, optional) — The scope that this rate plan applies to.
    - example: `"zone"`
  - `sets` (`account-subscriptions-create-subscription.rate_plan.sets`; array of string, optional) — The list of sets this rate plan applies to. Returns array of strings.
    - example: `[]`
- `zone` (`account-subscriptions-create-subscription.zone`; object, optional) — A simple zone object. May have null properties if not a zone subscription.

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
cf accounts subscriptions create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/subscriptions \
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

const subscription = await client.accounts.subscriptions.create({ account_id: 'account_id' });

console.log(subscription.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subscription = client.accounts.subscriptions.create(
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/shared"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  subscription, err := client.Accounts.Subscriptions.New(context.TODO(), accounts.SubscriptionNewParams{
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
resource "cloudflare_account_subscription" "example_account_subscription" {
  account_id = "account_id"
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

# Import an existing cloudflare_account_subscription:
# terraform import cloudflare_account_subscription.example '<account_id>/<subscription_id>'
```

## Responses

### 200

Create Subscription response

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
    "frequency": "monthly",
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

- `errors` (`account-subscriptions-create-subscription.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-create-subscription.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-create-subscription.response.200.errors.message`; string, required)
- `messages` (`account-subscriptions-create-subscription.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-create-subscription.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-create-subscription.response.200.messages.message`; string, required)
- `result` (`account-subscriptions-create-subscription.response.200.result`; object, required)
  - `app` (`account-subscriptions-create-subscription.response.200.result.app`; object, optional, deprecated) — Cloudflare Apps Marketplace is sunset. This field is retained for legacy grandfathered app subscriptions only.
    - `install_id` (`account-subscriptions-create-subscription.response.200.result.app.install_id`; string, optional, deprecated) — app install id.
  - `component_values` (`account-subscriptions-create-subscription.response.200.result.component_values`; array of object, optional) — Configurable component values for the subscription.
    - `default` (`account-subscriptions-create-subscription.response.200.result.component_values.default`; number, optional) — The default amount assigned.
      - example: `5`
    - `display_name` (`account-subscriptions-create-subscription.response.200.result.component_values.display_name`; string, optional) — A human-readable version of the component name.
      - example: `"Page Rules"`
    - `kind` (`account-subscriptions-create-subscription.response.200.result.component_values.kind`; string, optional) — The type of component value. "enum" for discrete values (including boolean on/off toggles where 0=off and 1=on), "sum" for countable quantities, "usage" for metered billing components.
      - one of `"enum"`, `"sum"`, `"usage"` · example: `"sum"`
    - `name` (`account-subscriptions-create-subscription.response.200.result.component_values.name`; string, optional) — The name of the component value.
      - example: `"page_rules"`
    - `price` (`account-subscriptions-create-subscription.response.200.result.component_values.price`; number, optional) — The unit price for the component value.
      - example: `5`
    - `value` (`account-subscriptions-create-subscription.response.200.result.component_values.value`; number, optional) — The amount of the component value assigned.
      - example: `20`
  - `currency` (`account-subscriptions-create-subscription.response.200.result.currency`; string, optional) — The monetary unit in which pricing information is displayed.
    - example: `"USD"`
  - `current_period_end` (`account-subscriptions-create-subscription.response.200.result.current_period_end`; string, optional) — The end of the current period and also when the next billing is due.
    - format: `date-time` · example: `"2014-03-31T12:20:00Z"`
  - `current_period_start` (`account-subscriptions-create-subscription.response.200.result.current_period_start`; string, optional) — When the current billing period started. May match initial_period_start if this is the first period.
    - format: `date-time` · example: `"2014-05-11T12:20:00Z"`
  - `frequency` (`account-subscriptions-create-subscription.response.200.result.frequency`; string, optional) — How often the subscription is renewed automatically.
    - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"` · example: `"monthly"`
  - `id` (`account-subscriptions-create-subscription.response.200.result.id`; string, optional) — Subscription identifier tag.
    - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`
  - `price` (`account-subscriptions-create-subscription.response.200.result.price`; number, optional) — The price of the subscription that will be billed, in US dollars.
    - example: `20`
  - `rate_plan` (`account-subscriptions-create-subscription.response.200.result.rate_plan`; object, optional) — The rate plan applied to the subscription.
    - `currency` (`account-subscriptions-create-subscription.response.200.result.rate_plan.currency`; string, optional) — The currency applied to the rate plan subscription.
      - example: `"USD"`
    - `externally_managed` (`account-subscriptions-create-subscription.response.200.result.rate_plan.externally_managed`; boolean, optional) — Whether this rate plan is managed externally from Cloudflare.
      - example: `false`
    - `id` (`account-subscriptions-create-subscription.response.200.result.rate_plan.id`; string, optional) — The ID of the rate plan.
      - example: `"business"`
    - `is_contract` (`account-subscriptions-create-subscription.response.200.result.rate_plan.is_contract`; boolean, optional) — Whether a rate plan is enterprise-based (or newly adopted term contract).
      - example: `false`
    - `public_name` (`account-subscriptions-create-subscription.response.200.result.rate_plan.public_name`; string, optional) — The full name of the rate plan.
      - example: `"Business Plan"`
    - `scope` (`account-subscriptions-create-subscription.response.200.result.rate_plan.scope`; string, optional) — The scope that this rate plan applies to.
      - example: `"zone"`
    - `sets` (`account-subscriptions-create-subscription.response.200.result.rate_plan.sets`; array of string, optional) — The list of sets this rate plan applies to. Returns array of strings.
      - example: `[]`
  - `state` (`account-subscriptions-create-subscription.response.200.result.state`; string, optional) — The state that the subscription is in.
    - one of `"Trial"`, `"Provisioned"`, `"Paid"`, `"AwaitingPayment"`, `"Cancelled"`, `"Failed"`, `"Expired"` · example: `"Paid"`
  - `zone` (`account-subscriptions-create-subscription.response.200.result.zone`; object, optional) — A simple zone object. May have null properties if not a zone subscription.
    - `id` (`account-subscriptions-create-subscription.response.200.result.zone.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`account-subscriptions-create-subscription.response.200.result.zone.name`; string, optional) — The domain name
      - maxLength: `253` · pattern: `^([a-zA-Z0-9][\-a-zA-Z0-9]*\.)+[\-a-zA-Z0-9]{2,20}$` · example: `"example.com"`
- `success` (`account-subscriptions-create-subscription.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create Subscription response failure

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

- `errors` (`account-subscriptions-create-subscription.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-subscriptions-create-subscription.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-subscriptions-create-subscription.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-subscriptions-create-subscription.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/subscriptions/methods/create/index.md
