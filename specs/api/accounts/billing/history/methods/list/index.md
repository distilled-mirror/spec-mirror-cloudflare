---
title: "Get Account Billing History"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Account Billing History

Path: API Reference › Accounts › Billing › History

`GET /accounts/{account_id}/billing/history`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/history`

Gets the billing history for an account.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-history-get-billing-history.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`account-billing-history-get-billing-history.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`account-billing-history-get-billing-history.query.per_page`; integer, optional) — Number of items per page. Values above 50 are capped at 50.
  - minimum: `1` · default: `50`
- `status` (`account-billing-history-get-billing-history.query.status`; string, optional) — Filter billing history by status.

## Code samples

### cf CLI

```cf
cf accounts billing history list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const historyListResponse of client.billing.history.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(historyListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.billing.history.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/billing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Billing.History.List(context.TODO(), billing.HistoryListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get Account Billing History response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "action": "subscription",
      "amount": 20.99,
      "amount_to_pay": 0,
      "currency": "USD",
      "description": "The billing item description",
      "external_invoice_id": "string",
      "hosted_invoice_url": "string",
      "id": "b69a9f3492637782896352daae219e7d",
      "invoice_id": "string",
      "occurred_at": "2014-03-01T12:21:59.3456Z",
      "receipt_id": "string",
      "source": "string",
      "source_invoice_id": "string",
      "status": "string",
      "type": "charge"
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

- `errors` (`account-billing-history-get-billing-history.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-history-get-billing-history.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-history-get-billing-history.response.200.errors.message`; string, required)
- `messages` (`account-billing-history-get-billing-history.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-history-get-billing-history.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-history-get-billing-history.response.200.messages.message`; string, required)
- `result` (`account-billing-history-get-billing-history.response.200.result`; array of object, required)
  - `action` (`account-billing-history-get-billing-history.response.200.result.action`; string, optional) — The billing item action.
    - example: `"subscription"`
  - `amount` (`account-billing-history-get-billing-history.response.200.result.amount`; number, optional) — The amount associated with this billing item.
    - example: `20.99`
  - `amount_to_pay` (`account-billing-history-get-billing-history.response.200.result.amount_to_pay`; number, optional) — The amount remaining to pay.
    - example: `0`
  - `currency` (`account-billing-history-get-billing-history.response.200.result.currency`; string, optional) — The currency of the billing item.
    - example: `"USD"`
  - `description` (`account-billing-history-get-billing-history.response.200.result.description`; string, optional) — The billing item description.
    - example: `"The billing item description"`
  - `external_invoice_id` (`account-billing-history-get-billing-history.response.200.result.external_invoice_id`; string, optional) — The external invoice identifier.
  - `hosted_invoice_url` (`account-billing-history-get-billing-history.response.200.result.hosted_invoice_url`; string, optional) — URL to the hosted invoice.
  - `id` (`account-billing-history-get-billing-history.response.200.result.id`; string, optional) — Billing history item identifier.
    - example: `"b69a9f3492637782896352daae219e7d"`
  - `invoice_id` (`account-billing-history-get-billing-history.response.200.result.invoice_id`; string, optional) — The associated invoice identifier.
  - `occurred_at` (`account-billing-history-get-billing-history.response.200.result.occurred_at`; string, optional) — When the billing event occurred.
    - format: `date-time` · example: `"2014-03-01T12:21:59.3456Z"`
  - `receipt_id` (`account-billing-history-get-billing-history.response.200.result.receipt_id`; string, optional) — The associated receipt identifier.
  - `source` (`account-billing-history-get-billing-history.response.200.result.source`; string, optional) — The source of the billing item.
  - `source_invoice_id` (`account-billing-history-get-billing-history.response.200.result.source_invoice_id`; string, optional) — The source invoice identifier.
  - `status` (`account-billing-history-get-billing-history.response.200.result.status`; string, optional) — The status of the billing item.
  - `type` (`account-billing-history-get-billing-history.response.200.result.type`; string, optional) — The billing item type.
    - example: `"charge"`
- `success` (`account-billing-history-get-billing-history.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`account-billing-history-get-billing-history.response.200.result_info`; object, optional)
  - `count` (`account-billing-history-get-billing-history.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`account-billing-history-get-billing-history.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`account-billing-history-get-billing-history.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`account-billing-history-get-billing-history.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

Get Account Billing History response failure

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

- `errors` (`account-billing-history-get-billing-history.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-history-get-billing-history.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-history-get-billing-history.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-history-get-billing-history.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/history/methods/list/index.md
