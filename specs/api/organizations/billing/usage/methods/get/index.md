---
title: "Get Organization Usage (Version 2, Alpha, Restricted)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Organization Usage (Version 2, Alpha, Restricted)

Path: API Reference › Organizations › Billing › Usage

`GET /organizations/{organization_id}/billable/usage`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/billable/usage`

Returns cost and usage data for all accounts within an organization,
aligned with the [FinOps FOCUS v1.3](https://focus.finops.org/focus-specification/v1-3/)
Cost and Usage dataset specification.

Each record represents one billable metric for one account on one day.
This includes all metered usage, including usage that falls within
free-tier allowances and may result in zero cost. The response
includes usage for every account belonging to the specified
organization.

**Note:** This endpoint serves `usage` records only; cost and pricing
fields are absent from responses. Rated costs are available per
account via `POST /accounts/{account_id}/billable/usage` with
`Metric: cost`.

When `from` and `to` are omitted, defaults to the start of the current
month through today. The maximum date range is 31 days.

An organization with no accounts, or an organization ID that does not
exist, returns a successful response with an empty result set rather
than an error.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`billable-usage-v2-get-organization-usage.path.organization_id`; string, required) — Identifies the Cloudflare organization.
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `from` (`billable-usage-v2-get-organization-usage.query.from`; string, optional) — Start date for the usage query (ISO 8601). Required if `to` is set. When omitted along with `to`, defaults to the start of the current month. Filters by charge period (when consumption happened), not billing period. The maximum date range is 31 days.
  - format: `date` · example: `"2025-05-01"`
- `to` (`billable-usage-v2-get-organization-usage.query.to`; string, optional) — End date for the usage query (ISO 8601). Required if `from` is set. When omitted along with `from`, defaults to today. Filters by charge period (when consumption happened), not billing period. The maximum date range is 31 days.
  - format: `date` · example: `"2025-05-31"`

## Code samples

### cf CLI

```cf
cf organizations billing usage get <organization-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/billable/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const usages = await client.organizations.billing.usage.get('023e105f4ecef8ad9ca31a8372d0c353');

console.log(usages);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
usages = client.organizations.billing.usage.get(
    organization_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(usages)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/organizations"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  usages, err := client.Organizations.Billing.Usage.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    organizations.BillingUsageGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", usages)
}

```

## Responses

### 200

Organization usage data was successfully retrieved.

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
      "BilledCost": 0,
      "BillingAccountId": "023e105f4ecef8ad9ca31a8372d0c353",
      "BillingAccountName": "My Account",
      "BillingCurrency": "USD",
      "BillingPeriodEnd": "2025-06-01T00:00:00Z",
      "BillingPeriodStart": "2025-05-01T00:00:00Z",
      "ChargeCategory": "Usage",
      "ChargeClass": "Correction",
      "ChargeDescription": "Workers Standard Requests",
      "ChargeFrequency": "Usage-Based",
      "ChargePeriodEnd": "2025-05-02T00:00:00Z",
      "ChargePeriodStart": "2025-05-01T00:00:00Z",
      "ConsumedQuantity": 150000,
      "ConsumedUnit": "Requests",
      "ContractedCost": 0.75,
      "ContractedUnitPrice": 0.000005,
      "EffectiveCost": 0,
      "HostProviderName": "Cloudflare",
      "InvoiceIssuerName": "Cloudflare",
      "ListCost": 0.75,
      "ListUnitPrice": 0.000005,
      "PricingQuantity": 150000,
      "PricingUnit": "Requests",
      "RegionId": "EEUR",
      "RegionName": "Eastern Europe",
      "ServiceProviderName": "Cloudflare",
      "SubAccountId": "c9bd752d-9ca8-411d-b804-be44a758057f",
      "SubAccountName": "My Subscription",
      "Tags": {
        "team": "fintech"
      },
      "x_BillableMetricId": "workers_standard_requests",
      "x_BillableMetricName": "Workers Standard Requests",
      "x_ProductCategoryName": "Developer",
      "x_ProductFamilyId": "workers",
      "x_ProductFamilyName": "Workers",
      "x_ZoneId": "023e105f4ecef8ad9ca31a8372d0c353",
      "x_ZoneName": "example.com"
    }
  ],
  "success": true
}
```

- `errors` (`billable-usage-v2-get-organization-usage.response.200.errors`; array of object, required, nullable) — Contains error details if the request failed.
  - `message` (`billable-usage-v2-get-organization-usage.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-get-organization-usage.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-v2-get-organization-usage.response.200.messages`; array of object, required, nullable) — Contains informational notices about the response.
  - `message` (`billable-usage-v2-get-organization-usage.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-get-organization-usage.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-v2-get-organization-usage.response.200.result`; array of object, required) — Contains the array of cost and usage records.
  - `ChargeCategory` (`billable-usage-v2-get-organization-usage.response.200.result.ChargeCategory`; string, required) — Highest-level classification of a charge based on the nature of how it gets billed. Currently only "Usage" is supported.
    - one of `"Usage"` · example: `"Usage"`
  - `ChargeDescription` (`billable-usage-v2-get-organization-usage.response.200.result.ChargeDescription`; string, required) — Self-contained summary of the charge's purpose and price.
    - example: `"Workers Standard Requests"`
  - `ChargeFrequency` (`billable-usage-v2-get-organization-usage.response.200.result.ChargeFrequency`; string, required) — Indicates how often a charge occurs. Currently only "Usage-Based" is supported.
    - one of `"Usage-Based"` · example: `"Usage-Based"`
  - `ChargePeriodEnd` (`billable-usage-v2-get-organization-usage.response.200.result.ChargePeriodEnd`; string, required) — Exclusive end of the time interval during which the usage was consumed.
    - format: `date-time` · example: `"2025-05-02T00:00:00Z"`
  - `ChargePeriodStart` (`billable-usage-v2-get-organization-usage.response.200.result.ChargePeriodStart`; string, required) — Inclusive start of the time interval during which the usage was consumed.
    - format: `date-time` · example: `"2025-05-01T00:00:00Z"`
  - `ConsumedUnit` (`billable-usage-v2-get-organization-usage.response.200.result.ConsumedUnit`; string, required) — Unit of measure for the consumed quantity (e.g., "GB", "Requests", "vCPU-Hours").
    - example: `"Requests"`
  - `HostProviderName` (`billable-usage-v2-get-organization-usage.response.200.result.HostProviderName`; string, required) — Name of the entity providing the underlying infrastructure or platform.
    - example: `"Cloudflare"`
  - `InvoiceIssuerName` (`billable-usage-v2-get-organization-usage.response.200.result.InvoiceIssuerName`; string, required) — Name of the entity responsible for invoicing for the services consumed.
    - example: `"Cloudflare"`
  - `ServiceProviderName` (`billable-usage-v2-get-organization-usage.response.200.result.ServiceProviderName`; string, required) — Name of the entity that made the services available for purchase.
    - example: `"Cloudflare"`
  - `x_BillableMetricId` (`billable-usage-v2-get-organization-usage.response.200.result.x_BillableMetricId`; string, required) — The unique identifier for the billable metric in the Cloudflare catalog. For cost billed under a since-archived billable metric this is the metric's catalog public id (a UUID) rather than its usage metric name, so it stays separate from the live metric that replaced it. Cloudflare extension; replaces FOCUS SkuId.
    - example: `"workers_standard_requests"`
  - `BilledCost` (`billable-usage-v2-get-organization-usage.response.200.result.BilledCost`; number, optional, nullable) — A charge serving as the basis for invoicing, inclusive of all reduced rates and discounts while excluding the amortization of upfront charges (one-time or recurring).
    - example: `0`
  - `BillingAccountId` (`billable-usage-v2-get-organization-usage.response.200.result.BillingAccountId`; string, optional) — Public identifier of the Cloudflare account (account tag). Omitted when account is not part of the requested grouping, and always omitted for usage measured at contract level, even when grouping by account: that usage is returned as its own record with no account.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `BillingAccountName` (`billable-usage-v2-get-organization-usage.response.200.result.BillingAccountName`; string, optional) — Display name of the Cloudflare account. Omitted when account is not part of the requested grouping, and for usage measured at contract level.
    - example: `"My Account"`
  - `BillingCurrency` (`billable-usage-v2-get-organization-usage.response.200.result.BillingCurrency`; string, optional, nullable) — Currency that a charge was billed in (ISO 4217).
    - example: `"USD"`
  - `BillingPeriodEnd` (`billable-usage-v2-get-organization-usage.response.200.result.BillingPeriodEnd`; string, optional, nullable) — Exclusive end of the billing cycle that contains this usage record.
    - format: `date-time` · example: `"2025-06-01T00:00:00Z"`
  - `BillingPeriodStart` (`billable-usage-v2-get-organization-usage.response.200.result.BillingPeriodStart`; string, optional, nullable) — Inclusive start of the billing cycle that contains this usage record.
    - format: `date-time` · example: `"2025-05-01T00:00:00Z"`
  - `ChargeClass` (`billable-usage-v2-get-organization-usage.response.200.result.ChargeClass`; string, optional, nullable) — Indicates whether the row represents a correction to one or more charges invoiced in a previous billing period.
    - one of `"Correction"`
  - `ConsumedQuantity` (`billable-usage-v2-get-organization-usage.response.200.result.ConsumedQuantity`; number, optional) — Measured usage amount within the charge period. Reflects raw metered consumption before pricing transformations.
    - example: `150000`
  - `ContractedCost` (`billable-usage-v2-get-organization-usage.response.200.result.ContractedCost`; number, optional, nullable) — Cost calculated by multiplying ContractedUnitPrice and the corresponding PricingQuantity.
    - example: `0.75`
  - `ContractedUnitPrice` (`billable-usage-v2-get-organization-usage.response.200.result.ContractedUnitPrice`; number, optional, nullable) — The agreed-upon unit price for a single PricingUnit of the associated billable metric, inclusive of negotiated discounts, if present, while excluding any other discounts.
    - example: `0.000005`
  - `EffectiveCost` (`billable-usage-v2-get-organization-usage.response.200.result.EffectiveCost`; number, optional, nullable) — The amortized cost of the charge after applying all reduced rates, discounts, and the applicable portion of relevant, prepaid purchases (one-time or recurring) that covered the charge.
    - example: `0`
  - `ListCost` (`billable-usage-v2-get-organization-usage.response.200.result.ListCost`; number, optional, nullable) — Cost calculated by multiplying ListUnitPrice and the corresponding PricingQuantity.
    - example: `0.75`
  - `ListUnitPrice` (`billable-usage-v2-get-organization-usage.response.200.result.ListUnitPrice`; number, optional, nullable) — Suggested provider-published unit price for a single PricingUnit of the associated billable metric, exclusive of any discounts.
    - example: `0.000005`
  - `PricingQuantity` (`billable-usage-v2-get-organization-usage.response.200.result.PricingQuantity`; number, optional, nullable) — Volume of a given service used or purchased, based on the PricingUnit.
    - example: `150000`
  - `PricingUnit` (`billable-usage-v2-get-organization-usage.response.200.result.PricingUnit`; string, optional, nullable) — Provider-specified measurement unit for determining unit prices, indicating how the provider rates measured usage after applying pricing rules like block pricing.
    - example: `"Requests"`
  - `RegionId` (`billable-usage-v2-get-organization-usage.response.200.result.RegionId`; string, optional, nullable) — Provider-assigned identifier for an isolated geographic area where a service is provided.
    - example: `"EEUR"`
  - `RegionName` (`billable-usage-v2-get-organization-usage.response.200.result.RegionName`; string, optional, nullable) — Name of an isolated geographic area where a service is provided.
    - example: `"Eastern Europe"`
  - `SubAccountId` (`billable-usage-v2-get-organization-usage.response.200.result.SubAccountId`; string, optional) — Unique identifier assigned to a grouping of services. For Cloudflare, this is the subscription or contract ID.
    - example: `"c9bd752d-9ca8-411d-b804-be44a758057f"`
  - `SubAccountName` (`billable-usage-v2-get-organization-usage.response.200.result.SubAccountName`; string, optional) — Name assigned to a grouping of services. For Cloudflare, this is the subscription or contract display name.
    - example: `"My Subscription"`
  - `Tags` (`billable-usage-v2-get-organization-usage.response.200.result.Tags`; map of one of, optional) — Tag values for the requested `GroupBy` keys. Omitted when `GroupBy` is not provided. Missing keys are omitted, and key-only tags are returned as boolean `true`. All other tag values are strings.
    - example: `{"team":"fintech"}`
  - `x_BillableMetricName` (`billable-usage-v2-get-organization-usage.response.200.result.x_BillableMetricName`; string, optional) — The display name of the billable metric. Cloudflare extension; replaces FOCUS SkuMeter.
    - example: `"Workers Standard Requests"`
  - `x_ProductCategoryName` (`billable-usage-v2-get-organization-usage.response.200.result.x_ProductCategoryName`; string, optional) — The product category the charge belongs to (e.g., "Developer", "Cloudflare One"). Cloudflare extension; replaces FOCUS ServiceCategory.
    - example: `"Developer"`
  - `x_ProductFamilyId` (`billable-usage-v2-get-organization-usage.response.200.result.x_ProductFamilyId`; string, optional) — The unique identifier for the product family in the Cloudflare catalog. Cloudflare extension; replaces FOCUS ServiceId.
    - example: `"workers"`
  - `x_ProductFamilyName` (`billable-usage-v2-get-organization-usage.response.200.result.x_ProductFamilyName`; string, optional) — The product family the charge belongs to (e.g., "R2", "Workers"). Cloudflare extension; replaces FOCUS ServiceName.
    - example: `"Workers"`
  - `x_ZoneId` (`billable-usage-v2-get-organization-usage.response.200.result.x_ZoneId`; string, optional, nullable) — The identifier for the Cloudflare zone (zone tag). Omitted when zone is not part of the requested grouping, and always omitted for usage measured at contract level, even when grouping by zone. Cloudflare extension.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `x_ZoneName` (`billable-usage-v2-get-organization-usage.response.200.result.x_ZoneName`; string, optional, nullable) — The display name of the Cloudflare zone. Omitted when zone is not part of the requested grouping, and for usage measured at contract level. Cloudflare extension.
    - example: `"example.com"`
- `success` (`billable-usage-v2-get-organization-usage.response.200.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`billable-usage-v2-get-organization-usage.response.4XX.errors`; array of object, required) — Contains error details describing why the request failed.
  - example: `[{"code":1183,"message":"Invalid request parameters: Please ensure all required parameters are included and correctly formatted."}]`
  - `message` (`billable-usage-v2-get-organization-usage.response.4XX.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-get-organization-usage.response.4XX.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-v2-get-organization-usage.response.4XX.messages`; array of object, required, nullable) — Contains informational notices about the response.
  - `message` (`billable-usage-v2-get-organization-usage.response.4XX.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-get-organization-usage.response.4XX.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-v2-get-organization-usage.response.4XX.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`billable-usage-v2-get-organization-usage.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/organizations/billing/usage/methods/get/index.md
