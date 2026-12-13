---
title: "Get Account Billable Usage (Version 1, Alpha)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Account Billable Usage (Version 1, Alpha)

Path: API Reference › Billing › Usage

`GET /accounts/{account_id}/billable-usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billable-usage`

Returns billable usage data for the account.
When no query parameters are provided, returns usage for the current
billing period.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`billable-usage-get-v1-account-usage.path.account_id`; string, required) — Identifies the Cloudflare account.
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `from` (`billable-usage-get-v1-account-usage.query.from`; string, optional) — Start date for the usage query (ISO 8601). The provided time range must include the subscription billing cycle anchor day, otherwise no usage data is returned. Use the info endpoint to retrieve the subscription anchor day.
  - format: `date` · example: `"2025-05-01"`
- `to` (`billable-usage-get-v1-account-usage.query.to`; string, optional) — End date for the usage query (ISO 8601).
  - format: `date` · example: `"2025-05-31"`

## Code samples

### cf CLI

```cf
cf billing usage get-v1
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billable-usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.billing.usage.getAccountUsageV1({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.billing.usage.get_account_usage_v1(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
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
  response, err := client.Billing.Usage.GetAccountUsageV1(context.TODO(), billing.UsageGetAccountUsageV1Params{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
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
  "result": [
    {
      "BilledCost": 0.75,
      "BillingAccountId": "023e105f4ecef8ad9ca31a8372d0c353",
      "BillingAccountName": "Example Account",
      "BillingCurrency": "USD",
      "BillingPeriodStart": "2025-02-01T00:00:00Z",
      "ChargeCategory": "Usage",
      "ChargeClass": "string",
      "ChargeDescription": "Workers Standard usage measured in Count",
      "ChargePeriodEnd": "2025-02-02T00:00:00Z",
      "ChargePeriodStart": "2025-02-01T00:00:00Z",
      "ConsumedQuantity": 150000,
      "ConsumedUnit": "GB-months",
      "ContractedCost": 0.75,
      "CumulatedContractedCost": 2.25,
      "CumulatedPricingQuantity": 4500000,
      "EffectiveCost": 0.75,
      "HostProviderName": "Cloudflare, Inc.",
      "InvoiceIssuerName": "Cloudflare, Inc.",
      "ListCost": 0.75,
      "PricingQuantity": 150000,
      "PricingUnit": "Count",
      "ServiceFamilyName": "Workers",
      "ServiceName": "Workers Standard",
      "ServiceProviderName": "Cloudflare, Inc.",
      "SubscriptionId": "3F3CD4CQ6N7FXO7IK6NVFJBOYA",
      "ZoneId": "023e105f4ecef8ad9ca31a8372d0c353",
      "ZoneName": "example.com"
    }
  ],
  "success": true
}
```

- `errors` (`billable-usage-get-v1-account-usage.response.200.errors`; array of object, required, nullable) — Contains error details if the request failed.
  - `message` (`billable-usage-get-v1-account-usage.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-get-v1-account-usage.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-get-v1-account-usage.response.200.messages`; array of object, required, nullable) — Contains informational notices about the response.
  - `message` (`billable-usage-get-v1-account-usage.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-get-v1-account-usage.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-get-v1-account-usage.response.200.result`; array of object, required) — Contains the array of billable usage records.
  - `BilledCost` (`billable-usage-get-v1-account-usage.response.200.result.BilledCost`; number, required) — The amount invoiced for this charge. PayGo is billed directly by Cloudflare, so this equals ContractedCost.
    - example: `0.75`
  - `BillingAccountId` (`billable-usage-get-v1-account-usage.response.200.result.BillingAccountId`; string, required) — The identifier of the account the charge is billed to (account tag).
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `BillingAccountName` (`billable-usage-get-v1-account-usage.response.200.result.BillingAccountName`; string, required, nullable) — The display name of the billing account. Null when the name could not be resolved.
    - example: `"Example Account"`
  - `BillingCurrency` (`billable-usage-get-v1-account-usage.response.200.result.BillingCurrency`; string, required) — Specifies the billing currency code (ISO 4217).
    - example: `"USD"`
  - `BillingPeriodStart` (`billable-usage-get-v1-account-usage.response.200.result.BillingPeriodStart`; string, required) — Indicates the start of the billing period. There is no `BillingPeriodEnd` counterpart; see the known gaps described on this schema.
    - format: `date-time` · example: `"2025-02-01T00:00:00Z"`
  - `ChargeCategory` (`billable-usage-get-v1-account-usage.response.200.result.ChargeCategory`; string, required) — Describes the nature of the charge. Always "Usage" for this endpoint, which only returns metered usage.
    - one of `"Usage"` · example: `"Usage"`
  - `ChargeClass` (`billable-usage-get-v1-account-usage.response.200.result.ChargeClass`; string, required, nullable) — Indicates whether the row corrects a previously invoiced billing period. Always null for this endpoint, which does not return corrections.
  - `ChargeDescription` (`billable-usage-get-v1-account-usage.response.200.result.ChargeDescription`; string, required, nullable) — A human-readable summary of the charge.
    - example: `"Workers Standard usage measured in Count"`
  - `ChargePeriodEnd` (`billable-usage-get-v1-account-usage.response.200.result.ChargePeriodEnd`; string, required) — Indicates the end of the charge period.
    - format: `date-time` · example: `"2025-02-02T00:00:00Z"`
  - `ChargePeriodStart` (`billable-usage-get-v1-account-usage.response.200.result.ChargePeriodStart`; string, required) — Indicates the start of the charge period.
    - format: `date-time` · example: `"2025-02-01T00:00:00Z"`
  - `ConsumedQuantity` (`billable-usage-get-v1-account-usage.response.200.result.ConsumedQuantity`; number, required) — Specifies the quantity consumed during this charge period.
    - example: `150000`
  - `ConsumedUnit` (`billable-usage-get-v1-account-usage.response.200.result.ConsumedUnit`; string, required) — A display name for the unit of measurement used for the product (for example, "GB-months", "GB-seconds"). May be empty when the unit is implicit in the service name.
    - example: `"GB-months"`
  - `ContractedCost` (`billable-usage-get-v1-account-usage.response.200.result.ContractedCost`; number, required) — Specifies the cost for this charge period in the billing currency.
    - example: `0.75`
  - `CumulatedContractedCost` (`billable-usage-get-v1-account-usage.response.200.result.CumulatedContractedCost`; number, required) — Specifies the cumulated cost for the billing period in the billing currency.
    - example: `2.25`
  - `CumulatedPricingQuantity` (`billable-usage-get-v1-account-usage.response.200.result.CumulatedPricingQuantity`; integer, required) — Specifies the portion of usage that is actually subject to a unit price.
    - example: `4500000`
  - `EffectiveCost` (`billable-usage-get-v1-account-usage.response.200.result.EffectiveCost`; number, required) — The amortized cost of the charge. PayGo has no upfront commitments, so this equals ContractedCost.
    - example: `0.75`
  - `HostProviderName` (`billable-usage-get-v1-account-usage.response.200.result.HostProviderName`; string, required) — The provider that hosts the infrastructure or platform the service runs on.
    - example: `"Cloudflare, Inc."`
  - `InvoiceIssuerName` (`billable-usage-get-v1-account-usage.response.200.result.InvoiceIssuerName`; string, required) — The entity that issues the invoice for this charge.
    - example: `"Cloudflare, Inc."`
  - `ListCost` (`billable-usage-get-v1-account-usage.response.200.result.ListCost`; number, required) — The cost at published list prices, before any discount. PayGo has no commitment discounts, so this equals ContractedCost.
    - example: `0.75`
  - `PricingQuantity` (`billable-usage-get-v1-account-usage.response.200.result.PricingQuantity`; integer, required) — Specifies the pricing quantity for this charge period.
    - example: `150000`
  - `PricingUnit` (`billable-usage-get-v1-account-usage.response.200.result.PricingUnit`; string, required) — The unit that PricingQuantity is expressed in. Unlike ConsumedUnit this is never empty; it falls back to "Count" when the service has no explicit unit.
    - example: `"Count"`
  - `ServiceName` (`billable-usage-get-v1-account-usage.response.200.result.ServiceName`; string, required) — Identifies the Cloudflare service.
    - example: `"Workers Standard"`
  - `ServiceProviderName` (`billable-usage-get-v1-account-usage.response.200.result.ServiceProviderName`; string, required) — The provider of the purchased service.
    - example: `"Cloudflare, Inc."`
  - `ServiceFamilyName` (`billable-usage-get-v1-account-usage.response.200.result.ServiceFamilyName`; string, optional) — Identifies the product family for the Cloudflare service.
    - example: `"Workers"`
  - `SubscriptionId` (`billable-usage-get-v1-account-usage.response.200.result.SubscriptionId`; string, optional, nullable) — The identifier for the Cloudflare subscription.
    - example: `"3F3CD4CQ6N7FXO7IK6NVFJBOYA"`
  - `ZoneId` (`billable-usage-get-v1-account-usage.response.200.result.ZoneId`; string, optional, nullable) — The identifier for the Cloudflare zone (zone tag).
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `ZoneName` (`billable-usage-get-v1-account-usage.response.200.result.ZoneName`; string, optional, nullable) — The display name of the Cloudflare zone.
    - example: `"example.com"`
- `success` (`billable-usage-get-v1-account-usage.response.200.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`billable-usage-get-v1-account-usage.response.4XX.errors`; array of object, required) — Contains error details describing why the request failed.
  - example: `[{"code":1183,"message":"Invalid request parameters: Please ensure all required parameters are included and correctly formatted."}]`
  - `message` (`billable-usage-get-v1-account-usage.response.4XX.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-get-v1-account-usage.response.4XX.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-get-v1-account-usage.response.4XX.messages`; array of object, required, nullable) — Contains informational notices about the response.
  - `message` (`billable-usage-get-v1-account-usage.response.4XX.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-get-v1-account-usage.response.4XX.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-get-v1-account-usage.response.4XX.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`billable-usage-get-v1-account-usage.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/usage/methods/get-v1/index.md
