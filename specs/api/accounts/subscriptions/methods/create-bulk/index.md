---
title: "Create Subscriptions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Subscriptions

Path: API Reference › Accounts › Subscriptions

`POST /accounts/{account_id}/bulk/subscriptions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/bulk/subscriptions`

Creates multiple subscriptions for an account in a single request.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-subscriptions-bulk-create-subscription.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `idemp_key` (`account-subscriptions-bulk-create-subscription.query.idemp_key`; string, optional)

## Request body

_Required._

- `coupon_code` (`account-subscriptions-bulk-create-subscription.coupon_code`; string, optional)
- `payment_hold_id` (`account-subscriptions-bulk-create-subscription.payment_hold_id`; integer, optional)
  - format: `int64`
- `subscriptions` (`account-subscriptions-bulk-create-subscription.subscriptions`; array of object, optional)
  - `app` (`account-subscriptions-bulk-create-subscription.subscriptions.app`; object, optional, deprecated) — Cloudflare Apps Marketplace is sunset. This field is retained for legacy grandfathered app subscriptions only.
    - `install_id` (`account-subscriptions-bulk-create-subscription.subscriptions.app.install_id`; string, optional, deprecated) — app install id.
  - `component_values` (`account-subscriptions-bulk-create-subscription.subscriptions.component_values`; array of object, optional) — Configurable component values for the subscription.
    - `default` (`account-subscriptions-bulk-create-subscription.subscriptions.component_values.default`; number, optional) — The default amount assigned.
      - example: `5`
    - `display_name` (`account-subscriptions-bulk-create-subscription.subscriptions.component_values.display_name`; string, optional) — A human-readable version of the component name.
      - example: `"Page Rules"`
    - `kind` (`account-subscriptions-bulk-create-subscription.subscriptions.component_values.kind`; string, optional) — The type of component value. "enum" for discrete values (including boolean on/off toggles where 0=off and 1=on), "sum" for countable quantities, "usage" for metered billing components.
      - one of `"enum"`, `"sum"`, `"usage"` · example: `"sum"`
    - `name` (`account-subscriptions-bulk-create-subscription.subscriptions.component_values.name`; string, optional) — The name of the component value.
      - example: `"page_rules"`
    - `price` (`account-subscriptions-bulk-create-subscription.subscriptions.component_values.price`; number, optional) — The unit price for the component value.
      - example: `5`
    - `value` (`account-subscriptions-bulk-create-subscription.subscriptions.component_values.value`; number, optional) — The amount of the component value assigned.
      - example: `20`
  - `frequency` (`account-subscriptions-bulk-create-subscription.subscriptions.frequency`; string, optional) — How often the subscription is renewed automatically.
    - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"` · example: `"monthly"`
  - `rate_plan` (`account-subscriptions-bulk-create-subscription.subscriptions.rate_plan`; object, optional) — The rate plan applied to the subscription.
    - `currency` (`account-subscriptions-bulk-create-subscription.subscriptions.rate_plan.currency`; string, optional) — The currency applied to the rate plan subscription.
      - example: `"USD"`
    - `externally_managed` (`account-subscriptions-bulk-create-subscription.subscriptions.rate_plan.externally_managed`; boolean, optional) — Whether this rate plan is managed externally from Cloudflare.
      - example: `false`
    - `id` (`account-subscriptions-bulk-create-subscription.subscriptions.rate_plan.id`; string, optional) — The ID of the rate plan.
      - example: `"business"`
    - `is_contract` (`account-subscriptions-bulk-create-subscription.subscriptions.rate_plan.is_contract`; boolean, optional) — Whether a rate plan is enterprise-based (or newly adopted term contract).
      - example: `false`
    - `public_name` (`account-subscriptions-bulk-create-subscription.subscriptions.rate_plan.public_name`; string, optional) — The full name of the rate plan.
      - example: `"Business Plan"`
    - `scope` (`account-subscriptions-bulk-create-subscription.subscriptions.rate_plan.scope`; string, optional) — The scope that this rate plan applies to.
      - example: `"zone"`
    - `sets` (`account-subscriptions-bulk-create-subscription.subscriptions.rate_plan.sets`; array of string, optional) — The list of sets this rate plan applies to. Returns array of strings.
      - example: `[]`
  - `zone` (`account-subscriptions-bulk-create-subscription.subscriptions.zone`; object, optional) — A simple zone object. May have null properties if not a zone subscription.
- `user_is_on_session` (`account-subscriptions-bulk-create-subscription.user_is_on_session`; boolean, optional)

## Example request

```json
{
  "coupon_code": "string",
  "payment_hold_id": 0,
  "subscriptions": [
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
  ],
  "user_is_on_session": true
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/bulk/subscriptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bulk = await client.accounts.subscriptions.bulk.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(bulk.client_secrets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bulk = client.accounts.subscriptions.bulk.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(bulk.client_secrets)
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
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  bulk, err := client.Accounts.Subscriptions.Bulk.New(context.TODO(), accounts.SubscriptionBulkNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bulk.ClientSecrets)
}

```

## Responses

### 200

Create Subscriptions response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "client_secrets": [
      "string"
    ],
    "subscriptions": [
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
      }
    ]
  },
  "success": true
}
```

- `errors` (`account-subscriptions-bulk-create-subscription.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-bulk-create-subscription.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-bulk-create-subscription.response.200.errors.message`; string, required)
- `messages` (`account-subscriptions-bulk-create-subscription.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-bulk-create-subscription.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-bulk-create-subscription.response.200.messages.message`; string, required)
- `result` (`account-subscriptions-bulk-create-subscription.response.200.result`; object, required)
  - `client_secrets` (`account-subscriptions-bulk-create-subscription.response.200.result.client_secrets`; array of string, optional, nullable)
  - `subscriptions` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions`; array of object, optional)
    - `app` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.app`; object, optional, deprecated) — Cloudflare Apps Marketplace is sunset. This field is retained for legacy grandfathered app subscriptions only.
      - `install_id` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.app.install_id`; string, optional, deprecated) — app install id.
    - `component_values` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.component_values`; array of object, optional) — Configurable component values for the subscription.
      - `default` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.component_values.default`; number, optional) — The default amount assigned.
        - example: `5`
      - `display_name` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.component_values.display_name`; string, optional) — A human-readable version of the component name.
        - example: `"Page Rules"`
      - `kind` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.component_values.kind`; string, optional) — The type of component value. "enum" for discrete values (including boolean on/off toggles where 0=off and 1=on), "sum" for countable quantities, "usage" for metered billing components.
        - one of `"enum"`, `"sum"`, `"usage"` · example: `"sum"`
      - `name` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.component_values.name`; string, optional) — The name of the component value.
        - example: `"page_rules"`
      - `price` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.component_values.price`; number, optional) — The unit price for the component value.
        - example: `5`
      - `value` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.component_values.value`; number, optional) — The amount of the component value assigned.
        - example: `20`
    - `currency` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.currency`; string, optional) — The monetary unit in which pricing information is displayed.
      - example: `"USD"`
    - `current_period_end` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.current_period_end`; string, optional) — The end of the current period and also when the next billing is due.
      - format: `date-time` · example: `"2014-03-31T12:20:00Z"`
    - `current_period_start` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.current_period_start`; string, optional) — When the current billing period started. May match initial_period_start if this is the first period.
      - format: `date-time` · example: `"2014-05-11T12:20:00Z"`
    - `frequency` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.frequency`; string, optional) — How often the subscription is renewed automatically.
      - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"` · example: `"monthly"`
    - `id` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.id`; string, optional) — Subscription identifier tag.
      - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`
    - `price` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.price`; number, optional) — The price of the subscription that will be billed, in US dollars.
      - example: `20`
    - `rate_plan` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.rate_plan`; object, optional) — The rate plan applied to the subscription.
      - `currency` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.rate_plan.currency`; string, optional) — The currency applied to the rate plan subscription.
        - example: `"USD"`
      - `externally_managed` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.rate_plan.externally_managed`; boolean, optional) — Whether this rate plan is managed externally from Cloudflare.
        - example: `false`
      - `id` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.rate_plan.id`; string, optional) — The ID of the rate plan.
        - example: `"business"`
      - `is_contract` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.rate_plan.is_contract`; boolean, optional) — Whether a rate plan is enterprise-based (or newly adopted term contract).
        - example: `false`
      - `public_name` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.rate_plan.public_name`; string, optional) — The full name of the rate plan.
        - example: `"Business Plan"`
      - `scope` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.rate_plan.scope`; string, optional) — The scope that this rate plan applies to.
        - example: `"zone"`
      - `sets` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.rate_plan.sets`; array of string, optional) — The list of sets this rate plan applies to. Returns array of strings.
        - example: `[]`
    - `state` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.state`; string, optional) — The state that the subscription is in.
      - one of `"Trial"`, `"Provisioned"`, `"Paid"`, `"AwaitingPayment"`, `"Cancelled"`, `"Failed"`, `"Expired"` · example: `"Paid"`
    - `zone` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.zone`; object, optional) — A simple zone object. May have null properties if not a zone subscription.
      - `id` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.zone.id`; string, optional) — Identifier
        - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `name` (`account-subscriptions-bulk-create-subscription.response.200.result.subscriptions.zone.name`; string, optional) — The domain name
        - maxLength: `253` · pattern: `^([a-zA-Z0-9][\-a-zA-Z0-9]*\.)+[\-a-zA-Z0-9]{2,20}$` · example: `"example.com"`
- `success` (`account-subscriptions-bulk-create-subscription.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create Subscriptions response failure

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

- `errors` (`account-subscriptions-bulk-create-subscription.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-subscriptions-bulk-create-subscription.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-subscriptions-bulk-create-subscription.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-subscriptions-bulk-create-subscription.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/subscriptions/methods/create-bulk/index.md
