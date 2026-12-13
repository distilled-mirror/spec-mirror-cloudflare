---
title: "Create User Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create User Subscription

Path: API Reference › User › Subscriptions

`POST /user/subscriptions`

URL: `https://api.cloudflare.com/client/v4/user/subscriptions`

Creates a user subscription.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Request body

_Required._

- `app` (`user-subscription-create-user-subscription.app`; object, optional, deprecated) — Cloudflare Apps Marketplace is sunset. This field is retained for legacy grandfathered app subscriptions only.
  - `install_id` (`user-subscription-create-user-subscription.app.install_id`; string, optional, deprecated) — app install id.
- `component_values` (`user-subscription-create-user-subscription.component_values`; array of object, optional) — Configurable component values for the subscription.
  - `default` (`user-subscription-create-user-subscription.component_values.default`; number, optional) — The default amount assigned.
    - example: `5`
  - `display_name` (`user-subscription-create-user-subscription.component_values.display_name`; string, optional) — A human-readable version of the component name.
    - example: `"Page Rules"`
  - `kind` (`user-subscription-create-user-subscription.component_values.kind`; string, optional) — The type of component value. "enum" for discrete values (including boolean on/off toggles where 0=off and 1=on), "sum" for countable quantities, "usage" for metered billing components.
    - one of `"enum"`, `"sum"`, `"usage"` · example: `"sum"`
  - `name` (`user-subscription-create-user-subscription.component_values.name`; string, optional) — The name of the component value.
    - example: `"page_rules"`
  - `price` (`user-subscription-create-user-subscription.component_values.price`; number, optional) — The unit price for the component value.
    - example: `5`
  - `value` (`user-subscription-create-user-subscription.component_values.value`; number, optional) — The amount of the component value assigned.
    - example: `20`
- `frequency` (`user-subscription-create-user-subscription.frequency`; string, optional) — How often the subscription is renewed automatically.
  - one of `"weekly"`, `"monthly"`, `"quarterly"`, `"yearly"` · example: `"monthly"`
- `rate_plan` (`user-subscription-create-user-subscription.rate_plan`; object, optional) — The rate plan applied to the subscription.
  - `currency` (`user-subscription-create-user-subscription.rate_plan.currency`; string, optional) — The currency applied to the rate plan subscription.
    - example: `"USD"`
  - `externally_managed` (`user-subscription-create-user-subscription.rate_plan.externally_managed`; boolean, optional) — Whether this rate plan is managed externally from Cloudflare.
    - example: `false`
  - `id` (`user-subscription-create-user-subscription.rate_plan.id`; string, optional) — The ID of the rate plan.
    - example: `"business"`
  - `is_contract` (`user-subscription-create-user-subscription.rate_plan.is_contract`; boolean, optional) — Whether a rate plan is enterprise-based (or newly adopted term contract).
    - example: `false`
  - `public_name` (`user-subscription-create-user-subscription.rate_plan.public_name`; string, optional) — The full name of the rate plan.
    - example: `"Business Plan"`
  - `scope` (`user-subscription-create-user-subscription.rate_plan.scope`; string, optional) — The scope that this rate plan applies to.
    - example: `"zone"`
  - `sets` (`user-subscription-create-user-subscription.rate_plan.sets`; array of string, optional) — The list of sets this rate plan applies to. Returns array of strings.
    - example: `[]`
- `zone` (`user-subscription-create-user-subscription.zone`; object, optional) — A simple zone object. May have null properties if not a zone subscription.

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

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/user/subscriptions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"currency":"USD","current_period_end":"2014-03-31T12:20:00Z","current_period_start":"2014-05-11T12:20:00Z","frequency":"monthly","id":"506e3185e9c882d175a2d0cb0093d9f2","price":20,"state":"Paid"}'
```

## Responses

### 200

Create User Subscription response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`user-subscription-create-user-subscription.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-subscription-create-user-subscription.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-subscription-create-user-subscription.response.200.errors.message`; string, required)
- `messages` (`user-subscription-create-user-subscription.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-subscription-create-user-subscription.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-subscription-create-user-subscription.response.200.messages.message`; string, required)
- `result` (`user-subscription-create-user-subscription.response.200.result`; object, required)
- `success` (`user-subscription-create-user-subscription.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create User Subscription response failure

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

- `errors` (`user-subscription-create-user-subscription.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-subscription-create-user-subscription.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-subscription-create-user-subscription.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-subscription-create-user-subscription.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/subscriptions/methods/create/index.md
