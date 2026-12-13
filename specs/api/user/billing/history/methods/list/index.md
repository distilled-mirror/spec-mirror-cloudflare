---
title: "Billing History Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Billing History Details

> **Deprecated.**

Path: API Reference › User › Billing › History

`GET /user/billing/history`

URL: `https://api.cloudflare.com/client/v4/user/billing/history`

Accesses your billing history object.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Query parameters

- `page` (`user-billing-history-(-deprecated)-billing-history-details.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`user-billing-history-(-deprecated)-billing-history-details.query.per_page`; number, optional) — Number of items per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `order` (`user-billing-history-(-deprecated)-billing-history-details.query.order`; string, optional) — Field to order billing history by.
  - one of `"type"`, `"occurred_at"`, `"action"` · example: `"occurred_at"`
- `occurred_at` (`user-billing-history-(-deprecated)-billing-history-details.query.occurred_at`; string, optional) — When the billing item was created.
  - format: `date-time` · example: `"2014-03-01T12:21:59.3456Z"`
- `type` (`user-billing-history-(-deprecated)-billing-history-details.query.type`; string, optional) — The billing item type.
  - maxLength: `30` · example: `"charge"`
- `action` (`user-billing-history-(-deprecated)-billing-history-details.query.action`; string, optional) — The billing item action.
  - maxLength: `30` · example: `"subscription"`

## Code samples

### cf CLI

```cf
cf user billing history list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/billing/history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const billingHistory of client.user.billing.history.list()) {
  console.log(billingHistory.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.user.billing.history.list()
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
  "github.com/cloudflare/cloudflare-go/user"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.User.Billing.History.List(context.TODO(), user.BillingHistoryListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Billing History Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "action": "subscription",
      "amount": 20.99,
      "currency": "USD",
      "description": "The billing item description",
      "id": "b69a9f3492637782896352daae219e7d",
      "occurred_at": "2014-03-01T12:21:59.3456Z",
      "type": "charge",
      "zone": {
        "name": "string"
      }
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

- `errors` (`user-billing-history-(-deprecated)-billing-history-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-billing-history-(-deprecated)-billing-history-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-billing-history-(-deprecated)-billing-history-details.response.200.errors.message`; string, required)
- `messages` (`user-billing-history-(-deprecated)-billing-history-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-billing-history-(-deprecated)-billing-history-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-billing-history-(-deprecated)-billing-history-details.response.200.messages.message`; string, required)
- `result` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result`; array of object, required)
  - `action` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.action`; string, required) — The billing item action.
    - maxLength: `30` · example: `"subscription"`
  - `amount` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.amount`; number, required) — The amount associated with this billing item.
    - example: `20.99`
  - `currency` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.currency`; string, required) — The monetary unit in which pricing information is displayed.
    - example: `"USD"`
  - `description` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.description`; string, required) — The billing item description.
    - maxLength: `255` · example: `"The billing item description"`
  - `id` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.id`; string, required) — Billing item identifier tag.
    - maxLength: `32` · example: `"b69a9f3492637782896352daae219e7d"`
  - `occurred_at` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.occurred_at`; string, required) — When the billing item was created.
    - format: `date-time` · example: `"2014-03-01T12:21:59.3456Z"`
  - `type` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.type`; string, required) — The billing item type.
    - maxLength: `30` · example: `"charge"`
  - `zone` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.zone`; object, required)
    - `name` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result.zone.name`; string, optional)
- `success` (`user-billing-history-(-deprecated)-billing-history-details.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result_info`; object, optional)
  - `count` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`user-billing-history-(-deprecated)-billing-history-details.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

Billing History Details response failure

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

- `errors` (`user-billing-history-(-deprecated)-billing-history-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-billing-history-(-deprecated)-billing-history-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-billing-history-(-deprecated)-billing-history-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-billing-history-(-deprecated)-billing-history-details.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/billing/history/methods/list/index.md
