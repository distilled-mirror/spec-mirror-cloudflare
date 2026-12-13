---
title: "Query Account Usage (Version 2, Alpha, Restricted)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query Account Usage (Version 2, Alpha, Restricted)

Path: API Reference › Billing › Usage

`POST /accounts/{account_id}/billable/usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billable/usage`

Returns cost and usage data for a single Cloudflare account, aligned
with the [FinOps FOCUS v1.3](https://focus.finops.org/focus-specification/v1-3/)
Cost and Usage dataset specification.

This is the filterable counterpart to `GET` on the same path. It is a
read-only operation and requires only the `#billing:read` permission;
`POST` is used so that filter criteria can be supplied in a request body
rather than in the query string.

Each record represents one billable metric for one account on one day.
This includes all metered usage, including usage that falls within
free-tier allowances and may result in zero cost.

**Note:** Cost and pricing fields are populated only when `Metric`
is `cost`; otherwise they are absent from responses.

The request body is optional. When it is omitted, or when `TimePeriod`
is omitted, the range defaults to the start of the current month through
today. The maximum date range is 31 days.

Filters of different kinds are combined with AND. Values within one tag
filter are combined with OR. Filter values that do not match usage
produce an empty result set.

Results can be grouped by up to two groups, in any combination of
dimension keys and resource-tag keys. Tag groups are returned in the
`Tags` field. Usage without a requested tag remains in an untagged
group, with that key omitted from `Tags`.

Requests that use tag filtering or tag grouping return HTTP 400 when the
underlying usage data source does not support tags.

Requests that use dimension grouping return HTTP 400 when the
underlying usage data source does not support dimensions.

`Granularity` is optional. When it is omitted, the response is as
described above. With `DAILY`, each record covers one day. With
`PERIOD`, each record covers the whole time period:
`ChargePeriodStart` is the first day of the period and
`ChargePeriodEnd` is the day after its last day. For `usage`,
`ConsumedQuantity` is the sum of the daily quantities in the bucket.

When `Granularity` is set and `Metric` is `cost`, each record is one
billable metric for one bucket. `PricingQuantity` and `BilledCost` are
summed across pricing tiers, so unit prices and the list and
contracted costs derived from them are absent. Only cost held in US
dollars is summed, so a total can be lower than the sum of the `cost`
records returned without `Granularity` for the same range when that
range also holds cost in another credit type.

Requests for `usage` that use `PERIOD` granularity return HTTP 400
when the underlying usage data source does not support it.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`billable-usage-v2-query-account-usage.path.account_id`; string, required) — Identifies the Cloudflare account.
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `FilterBy` (`billable-usage-v2-query-account-usage.FilterBy`; object, optional) — Usage filters. Filters of different kinds are combined with AND, so a record must match every filter present to be returned.
  - `BillableMetricIds` (`billable-usage-v2-query-account-usage.FilterBy.BillableMetricIds`; array of string, optional) — Restrict results to rows whose `x_BillableMetricId` matches one of these billable metric ids (e.g. `workers_standard_requests`). Values must be unique. Cost billed under an archived billable metric carries that metric's catalog public id as `x_BillableMetricId` and is never matched by this filter; omit the filter to include it.
    - maxLength: `128` · example: `["workers_standard_requests","http_transferred_bytes"]`
  - `Dimensions` (`billable-usage-v2-query-account-usage.FilterBy.Dimensions`; array of object, optional) — Restrict results by usage dimensions (e.g. `region`). Filters for different keys are combined with AND, while values within one filter are combined with OR. Keys must be unique and are case-sensitive. Not supported with `Metric` `cost`.
    - `Key` (`billable-usage-v2-query-account-usage.FilterBy.Dimensions.Key`; string, required) — Case-sensitive usage dimension key. `account_id` and `zone_id` are not supported, nor are keys starting with `tag#`; use `Tags` to filter by resource tags.
      - maxLength: `256` · minLength: `1` · example: `"region"`
    - `Values` (`billable-usage-v2-query-account-usage.FilterBy.Dimensions.Values`; array of string, required) — Dimension values to match. Values are combined with OR and must be unique.
      - maxLength: `1024` · example: `["WNAM"]`
  - `ProductFamilyIds` (`billable-usage-v2-query-account-usage.FilterBy.ProductFamilyIds`; array of string, optional) — Restrict results to billable metrics belonging to these product families. Values must be unique UUIDs.
    - format: `uuid` · example: `["3f1b9c1e-0000-4000-8000-000000000000"]`
  - `Tags` (`billable-usage-v2-query-account-usage.FilterBy.Tags`; array of object, optional) — Restrict results by resource tags. Filters for different keys are combined with AND, while values within one filter are combined with OR. Keys must be unique and are case-sensitive.
    - `Key` (`billable-usage-v2-query-account-usage.FilterBy.Tags.Key`; string, required) — Case-sensitive resource-tag key.
      - maxLength: `256` · minLength: `1` · example: `"team"`
    - `Values` (`billable-usage-v2-query-account-usage.FilterBy.Tags.Values`; array of string, required) — Tag values to match. Values are combined with OR and must be unique. An empty string matches a key-only tag.
      - maxLength: `1024` · example: `["fintech"]`
- `Granularity` (`billable-usage-v2-query-account-usage.Granularity`; string, optional) — Optional time bucket to sum records over. `DAILY` returns one record per day. `PERIOD` returns one record for the whole time period. When set with `Metric` `cost`, cost is summed across pricing tiers into one record per billable metric per bucket. When omitted, records are not summed: `usage` returns daily records and `cost` returns one record per rated breakdown. Available only on `POST` account usage.
  - one of `"DAILY"`, `"PERIOD"` · example: `"PERIOD"`
- `GroupBy` (`billable-usage-v2-query-account-usage.GroupBy`; array of object, optional) — Grouping definitions used to split result rows. At most two unique keys may be supplied.
  - `Key` (`billable-usage-v2-query-account-usage.GroupBy.Key`; string, required) — Case-sensitive resource-tag key (for TAG) or dimension key (for DIMENSION), e.g. team, region, account_id or zone_id.
    - maxLength: `256` · minLength: `1` · example: `"region"`
  - `Type` (`billable-usage-v2-query-account-usage.GroupBy.Type`; string, required) — Group category.
    - one of `"TAG"`, `"DIMENSION"` · example: `"DIMENSION"`
- `Metric` (`billable-usage-v2-query-account-usage.Metric`; string, optional) — Type of cost/usage records to retrieve. `usage` returns unrated usage quantities. `cost` returns rated usage with cost and pricing fields; it is available only on `POST` account usage and only when the underlying usage data source is ClickHouse (other sources return an empty result set). Requests that combine `cost` with `GroupBy` or `FilterBy.Tags` return HTTP 400. Unrelated to `FilterBy.BillableMetricIds`. Defaults to `usage` when omitted.
  - one of `"usage"`, `"cost"` · default: `"usage"` · example: `"usage"`
- `TimePeriod` (`billable-usage-v2-query-account-usage.TimePeriod`; object, optional) — Charge period to query, i.e. when consumption happened, not when it was billed. `From` is inclusive and `To` is exclusive. `From` and `To` must be supplied together; supplying one without the other is an error. When both are omitted the range defaults to the start of the current month through today.
  - `From` (`billable-usage-v2-query-account-usage.TimePeriod.From`; string, optional) — Start of the range (ISO 8601). Required if `To` is set.
    - format: `date-time` · example: `"2025-05-01T00:00:00Z"`
  - `To` (`billable-usage-v2-query-account-usage.TimePeriod.To`; string, optional) — End of the range (ISO 8601). Required if `From` is set. Must be after `From` and no more than 31 days after it.
    - format: `date-time` · example: `"2025-05-31T00:00:00Z"`

## Example request

```json
{
  "FilterBy": {
    "BillableMetricIds": [
      "workers_standard_requests",
      "http_transferred_bytes"
    ],
    "Dimensions": [
      {
        "Key": "region",
        "Values": [
          "WNAM"
        ]
      }
    ],
    "ProductFamilyIds": [
      "3f1b9c1e-0000-4000-8000-000000000000"
    ],
    "Tags": [
      {
        "Key": "team",
        "Values": [
          "fintech"
        ]
      }
    ]
  },
  "Granularity": "PERIOD",
  "GroupBy": [
    {
      "Key": "region",
      "Type": "DIMENSION"
    }
  ],
  "Metric": "usage",
  "TimePeriod": {
    "From": "2025-05-01T00:00:00Z",
    "To": "2025-05-31T00:00:00Z"
  }
}
```

## Code samples

### cf CLI

```cf
cf billing usage query
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billable/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"Granularity":"PERIOD","Metric":"usage"}'
```

## Responses

### 200

Account usage data was successfully retrieved.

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

- `errors` (`billable-usage-v2-query-account-usage.response.200.errors`; array of object, required, nullable) — Contains error details if the request failed.
  - `message` (`billable-usage-v2-query-account-usage.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-query-account-usage.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-v2-query-account-usage.response.200.messages`; array of object, required, nullable) — Contains informational notices about the response.
  - `message` (`billable-usage-v2-query-account-usage.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-query-account-usage.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-v2-query-account-usage.response.200.result`; array of object, required) — Contains the array of cost and usage records.
  - `ChargeCategory` (`billable-usage-v2-query-account-usage.response.200.result.ChargeCategory`; string, required) — Highest-level classification of a charge based on the nature of how it gets billed. Currently only "Usage" is supported.
    - one of `"Usage"` · example: `"Usage"`
  - `ChargeDescription` (`billable-usage-v2-query-account-usage.response.200.result.ChargeDescription`; string, required) — Self-contained summary of the charge's purpose and price.
    - example: `"Workers Standard Requests"`
  - `ChargeFrequency` (`billable-usage-v2-query-account-usage.response.200.result.ChargeFrequency`; string, required) — Indicates how often a charge occurs. Currently only "Usage-Based" is supported.
    - one of `"Usage-Based"` · example: `"Usage-Based"`
  - `ChargePeriodEnd` (`billable-usage-v2-query-account-usage.response.200.result.ChargePeriodEnd`; string, required) — Exclusive end of the time interval during which the usage was consumed.
    - format: `date-time` · example: `"2025-05-02T00:00:00Z"`
  - `ChargePeriodStart` (`billable-usage-v2-query-account-usage.response.200.result.ChargePeriodStart`; string, required) — Inclusive start of the time interval during which the usage was consumed.
    - format: `date-time` · example: `"2025-05-01T00:00:00Z"`
  - `ConsumedUnit` (`billable-usage-v2-query-account-usage.response.200.result.ConsumedUnit`; string, required) — Unit of measure for the consumed quantity (e.g., "GB", "Requests", "vCPU-Hours").
    - example: `"Requests"`
  - `HostProviderName` (`billable-usage-v2-query-account-usage.response.200.result.HostProviderName`; string, required) — Name of the entity providing the underlying infrastructure or platform.
    - example: `"Cloudflare"`
  - `InvoiceIssuerName` (`billable-usage-v2-query-account-usage.response.200.result.InvoiceIssuerName`; string, required) — Name of the entity responsible for invoicing for the services consumed.
    - example: `"Cloudflare"`
  - `ServiceProviderName` (`billable-usage-v2-query-account-usage.response.200.result.ServiceProviderName`; string, required) — Name of the entity that made the services available for purchase.
    - example: `"Cloudflare"`
  - `x_BillableMetricId` (`billable-usage-v2-query-account-usage.response.200.result.x_BillableMetricId`; string, required) — The unique identifier for the billable metric in the Cloudflare catalog. For cost billed under a since-archived billable metric this is the metric's catalog public id (a UUID) rather than its usage metric name, so it stays separate from the live metric that replaced it. Cloudflare extension; replaces FOCUS SkuId.
    - example: `"workers_standard_requests"`
  - `BilledCost` (`billable-usage-v2-query-account-usage.response.200.result.BilledCost`; number, optional, nullable) — A charge serving as the basis for invoicing, inclusive of all reduced rates and discounts while excluding the amortization of upfront charges (one-time or recurring).
    - example: `0`
  - `BillingAccountId` (`billable-usage-v2-query-account-usage.response.200.result.BillingAccountId`; string, optional) — Public identifier of the Cloudflare account (account tag). Omitted when account is not part of the requested grouping, and always omitted for usage measured at contract level, even when grouping by account: that usage is returned as its own record with no account.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `BillingAccountName` (`billable-usage-v2-query-account-usage.response.200.result.BillingAccountName`; string, optional) — Display name of the Cloudflare account. Omitted when account is not part of the requested grouping, and for usage measured at contract level.
    - example: `"My Account"`
  - `BillingCurrency` (`billable-usage-v2-query-account-usage.response.200.result.BillingCurrency`; string, optional, nullable) — Currency that a charge was billed in (ISO 4217).
    - example: `"USD"`
  - `BillingPeriodEnd` (`billable-usage-v2-query-account-usage.response.200.result.BillingPeriodEnd`; string, optional, nullable) — Exclusive end of the billing cycle that contains this usage record.
    - format: `date-time` · example: `"2025-06-01T00:00:00Z"`
  - `BillingPeriodStart` (`billable-usage-v2-query-account-usage.response.200.result.BillingPeriodStart`; string, optional, nullable) — Inclusive start of the billing cycle that contains this usage record.
    - format: `date-time` · example: `"2025-05-01T00:00:00Z"`
  - `ChargeClass` (`billable-usage-v2-query-account-usage.response.200.result.ChargeClass`; string, optional, nullable) — Indicates whether the row represents a correction to one or more charges invoiced in a previous billing period.
    - one of `"Correction"`
  - `ConsumedQuantity` (`billable-usage-v2-query-account-usage.response.200.result.ConsumedQuantity`; number, optional) — Measured usage amount within the charge period. Reflects raw metered consumption before pricing transformations.
    - example: `150000`
  - `ContractedCost` (`billable-usage-v2-query-account-usage.response.200.result.ContractedCost`; number, optional, nullable) — Cost calculated by multiplying ContractedUnitPrice and the corresponding PricingQuantity.
    - example: `0.75`
  - `ContractedUnitPrice` (`billable-usage-v2-query-account-usage.response.200.result.ContractedUnitPrice`; number, optional, nullable) — The agreed-upon unit price for a single PricingUnit of the associated billable metric, inclusive of negotiated discounts, if present, while excluding any other discounts.
    - example: `0.000005`
  - `EffectiveCost` (`billable-usage-v2-query-account-usage.response.200.result.EffectiveCost`; number, optional, nullable) — The amortized cost of the charge after applying all reduced rates, discounts, and the applicable portion of relevant, prepaid purchases (one-time or recurring) that covered the charge.
    - example: `0`
  - `ListCost` (`billable-usage-v2-query-account-usage.response.200.result.ListCost`; number, optional, nullable) — Cost calculated by multiplying ListUnitPrice and the corresponding PricingQuantity.
    - example: `0.75`
  - `ListUnitPrice` (`billable-usage-v2-query-account-usage.response.200.result.ListUnitPrice`; number, optional, nullable) — Suggested provider-published unit price for a single PricingUnit of the associated billable metric, exclusive of any discounts.
    - example: `0.000005`
  - `PricingQuantity` (`billable-usage-v2-query-account-usage.response.200.result.PricingQuantity`; number, optional, nullable) — Volume of a given service used or purchased, based on the PricingUnit.
    - example: `150000`
  - `PricingUnit` (`billable-usage-v2-query-account-usage.response.200.result.PricingUnit`; string, optional, nullable) — Provider-specified measurement unit for determining unit prices, indicating how the provider rates measured usage after applying pricing rules like block pricing.
    - example: `"Requests"`
  - `RegionId` (`billable-usage-v2-query-account-usage.response.200.result.RegionId`; string, optional, nullable) — Provider-assigned identifier for an isolated geographic area where a service is provided.
    - example: `"EEUR"`
  - `RegionName` (`billable-usage-v2-query-account-usage.response.200.result.RegionName`; string, optional, nullable) — Name of an isolated geographic area where a service is provided.
    - example: `"Eastern Europe"`
  - `SubAccountId` (`billable-usage-v2-query-account-usage.response.200.result.SubAccountId`; string, optional) — Unique identifier assigned to a grouping of services. For Cloudflare, this is the subscription or contract ID.
    - example: `"c9bd752d-9ca8-411d-b804-be44a758057f"`
  - `SubAccountName` (`billable-usage-v2-query-account-usage.response.200.result.SubAccountName`; string, optional) — Name assigned to a grouping of services. For Cloudflare, this is the subscription or contract display name.
    - example: `"My Subscription"`
  - `Tags` (`billable-usage-v2-query-account-usage.response.200.result.Tags`; map of one of, optional) — Tag values for the requested `GroupBy` keys. Omitted when `GroupBy` is not provided. Missing keys are omitted, and key-only tags are returned as boolean `true`. All other tag values are strings.
    - example: `{"team":"fintech"}`
  - `x_BillableMetricName` (`billable-usage-v2-query-account-usage.response.200.result.x_BillableMetricName`; string, optional) — The display name of the billable metric. Cloudflare extension; replaces FOCUS SkuMeter.
    - example: `"Workers Standard Requests"`
  - `x_ProductCategoryName` (`billable-usage-v2-query-account-usage.response.200.result.x_ProductCategoryName`; string, optional) — The product category the charge belongs to (e.g., "Developer", "Cloudflare One"). Cloudflare extension; replaces FOCUS ServiceCategory.
    - example: `"Developer"`
  - `x_ProductFamilyId` (`billable-usage-v2-query-account-usage.response.200.result.x_ProductFamilyId`; string, optional) — The unique identifier for the product family in the Cloudflare catalog. Cloudflare extension; replaces FOCUS ServiceId.
    - example: `"workers"`
  - `x_ProductFamilyName` (`billable-usage-v2-query-account-usage.response.200.result.x_ProductFamilyName`; string, optional) — The product family the charge belongs to (e.g., "R2", "Workers"). Cloudflare extension; replaces FOCUS ServiceName.
    - example: `"Workers"`
  - `x_ZoneId` (`billable-usage-v2-query-account-usage.response.200.result.x_ZoneId`; string, optional, nullable) — The identifier for the Cloudflare zone (zone tag). Omitted when zone is not part of the requested grouping, and always omitted for usage measured at contract level, even when grouping by zone. Cloudflare extension.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `x_ZoneName` (`billable-usage-v2-query-account-usage.response.200.result.x_ZoneName`; string, optional, nullable) — The display name of the Cloudflare zone. Omitted when zone is not part of the requested grouping, and for usage measured at contract level. Cloudflare extension.
    - example: `"example.com"`
- `success` (`billable-usage-v2-query-account-usage.response.200.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`billable-usage-v2-query-account-usage.response.4XX.errors`; array of object, required) — Contains error details describing why the request failed.
  - example: `[{"code":1183,"message":"Invalid request parameters: Please ensure all required parameters are included and correctly formatted."}]`
  - `message` (`billable-usage-v2-query-account-usage.response.4XX.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-query-account-usage.response.4XX.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-v2-query-account-usage.response.4XX.messages`; array of object, required, nullable) — Contains informational notices about the response.
  - `message` (`billable-usage-v2-query-account-usage.response.4XX.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-query-account-usage.response.4XX.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-v2-query-account-usage.response.4XX.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`billable-usage-v2-query-account-usage.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/usage/methods/query/index.md
