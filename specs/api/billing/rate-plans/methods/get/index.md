---
title: "Get Rate Plan by Public Key"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Rate Plan by Public Key

Path: API Reference › Billing › Rate Plans

`GET /billing/rate_plans/{public_key}`

URL: `https://api.cloudflare.com/client/v4/billing/rate_plans/{public_key}`

Gets a rate plan's details by its public key (e.g., 'teams_free', 'cf_pro_20_20'). This is a public catalog endpoint, so authentication is not enforced and credentials are accepted but not required.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key` **and** `api_token`, http bearer, header `Authorization`
- 

## Path parameters

- `public_key` (`billing-get-rate-plan.path.public_key`; string, required) — The public key identifier for the rate plan.
  - example: `"teams_free"`

## Code samples

### cf CLI

```cf
cf billing rate-plans get <public-key>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/billing/rate_plans/$PUBLIC_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ratePlan = await client.billing.ratePlans.get('teams_free');

console.log(ratePlan.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rate_plan = client.billing.rate_plans.get(
    "teams_free",
)
print(rate_plan.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  ratePlan, err := client.Billing.RatePlans.Get(context.TODO(), "teams_free")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ratePlan.ID)
}

```

## Responses

### 200

Get Rate Plan response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "components": [
      {}
    ],
    "currency": "USD",
    "id": "TEAMS_FREE",
    "public_name": "Cloudflare Teams Free"
  },
  "success": true
}
```

- `errors` (`billing-get-rate-plan.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`billing-get-rate-plan.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`billing-get-rate-plan.response.200.errors.message`; string, required)
- `messages` (`billing-get-rate-plan.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`billing-get-rate-plan.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`billing-get-rate-plan.response.200.messages.message`; string, required)
- `result` (`billing-get-rate-plan.response.200.result`; object, required)
  - `components` (`billing-get-rate-plan.response.200.result.components`; array of object, optional) — Pricing components that make up this rate plan.
  - `currency` (`billing-get-rate-plan.response.200.result.currency`; string, optional) — Currency of the rate plan pricing.
    - example: `"USD"`
  - `id` (`billing-get-rate-plan.response.200.result.id`; string, optional) — The uppercase rate plan public key.
    - example: `"TEAMS_FREE"`
  - `public_name` (`billing-get-rate-plan.response.200.result.public_name`; string, optional) — Human-readable description of the rate plan.
    - example: `"Cloudflare Teams Free"`
- `success` (`billing-get-rate-plan.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Rate Plan response failure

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

- `errors` (`billing-get-rate-plan.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`billing-get-rate-plan.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`billing-get-rate-plan.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`billing-get-rate-plan.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/rate-plans/methods/get/index.md
