---
title: "Get Account Billable Usage Info (Version 1, Alpha)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Account Billable Usage Info (Version 1, Alpha)

Path: API Reference › Billing › Usage

`GET /accounts/{account_id}/billable-usage/info`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billable-usage/info`

Returns high-level usage information for the account, including coverage,
and subscription metadata.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`billable-usage-get-v1-account-usage-info.path.account_id`; string, required) — Identifies the Cloudflare account.
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf billing usage get-info-v1
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billable-usage/info \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.billing.usage.getAccountUsageInfoV1({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.covered);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.billing.usage.get_account_usage_info_v1(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.covered)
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
  response, err := client.Billing.Usage.GetAccountUsageInfoV1(context.TODO(), billing.UsageGetAccountUsageInfoV1Params{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Covered)
}

```

## Responses

### 200

Indicates account usage data was successfully retrieved.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "covered": true,
    "subscriptions": [
      {
        "billing_cycle_anchor_timestamp": "2023-01-01T00:00:00Z",
        "end_timestamp": "2023-12-31T23:59:59Z",
        "id": "3F3CD4CQ6N7FXO7IK6NVFJBOYA",
        "start_timestamp": "2023-01-01T00:00:00Z"
      }
    ]
  },
  "success": true
}
```

- `errors` (`billable-usage-get-v1-account-usage-info.response.200.errors`; array of object, required, nullable) — Contains error details if the request failed.
  - `message` (`billable-usage-get-v1-account-usage-info.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-get-v1-account-usage-info.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-get-v1-account-usage-info.response.200.messages`; array of object, required, nullable) — Contains any informational messages from the API.
  - `message` (`billable-usage-get-v1-account-usage-info.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-get-v1-account-usage-info.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-get-v1-account-usage-info.response.200.result`; object, required) — Contains the usage info.
  - `covered` (`billable-usage-get-v1-account-usage-info.response.200.result.covered`; boolean, required) — Indicates whether the account is covered.
    - example: `true`
  - `subscriptions` (`billable-usage-get-v1-account-usage-info.response.200.result.subscriptions`; array of object, required) — List of subscriptions for the account.
    - `billing_cycle_anchor_timestamp` (`billable-usage-get-v1-account-usage-info.response.200.result.subscriptions.billing_cycle_anchor_timestamp`; string, required) — The subscription billing cycle anchor timestamp.
      - format: `date-time` · example: `"2023-01-01T00:00:00Z"`
    - `id` (`billable-usage-get-v1-account-usage-info.response.200.result.subscriptions.id`; string, required) — The identifier for the Cloudflare subscription.
      - example: `"3F3CD4CQ6N7FXO7IK6NVFJBOYA"`
    - `start_timestamp` (`billable-usage-get-v1-account-usage-info.response.200.result.subscriptions.start_timestamp`; string, required) — The subscription start timestamp.
      - format: `date-time` · example: `"2023-01-01T00:00:00Z"`
    - `end_timestamp` (`billable-usage-get-v1-account-usage-info.response.200.result.subscriptions.end_timestamp`; string, optional) — The subscription end timestamp. Omitted for active subscriptions; present only when the subscription has been cancelled.
      - format: `date-time` · example: `"2023-12-31T23:59:59Z"`
- `success` (`billable-usage-get-v1-account-usage-info.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Indicates the request failed.

#### Example

```json
{
  "errors": [
    {
      "code": 1183,
      "message": "Invalid request parameters: Please ensure all required parameters are included and correctly formatted."
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`billable-usage-get-v1-account-usage-info.response.4XX.errors`; array of object, required) — Contains error details describing why the request failed.
  - example: `[{"code":1183,"message":"Invalid request parameters: Please ensure all required parameters are included and correctly formatted."}]`
  - `message` (`billable-usage-get-v1-account-usage-info.response.4XX.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-get-v1-account-usage-info.response.4XX.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-get-v1-account-usage-info.response.4XX.messages`; array of object, required, nullable) — Contains informational notices about the response.
  - `message` (`billable-usage-get-v1-account-usage-info.response.4XX.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-get-v1-account-usage-info.response.4XX.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-get-v1-account-usage-info.response.4XX.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`billable-usage-get-v1-account-usage-info.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/usage/methods/get-info-v1/index.md
