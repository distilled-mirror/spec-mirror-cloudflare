---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Query Account Usage (Version 2, Alpha, Restricted)
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Billing](https://developers.cloudflare.com/api/resources/billing)

[Usage](https://developers.cloudflare.com/api/resources/billing/subresources/usage)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Query Account Usage (Version 2, Alpha, Restricted)

POST/accounts/{account\_id}/billable/usage

Returns cost and usage data for a single Cloudflare account, aligned with the [FinOps FOCUS v1.3](https://focus.finops.org/focus-specification/v1-3/) Cost and Usage dataset specification.

This is the filterable counterpart to `GET` on the same path. It is a read-only operation and requires only the `#billing:read` permission; `POST` is used so that filter criteria can be supplied in a request body rather than in the query string.

Each record represents one billable metric for one account on one day. This includes all metered usage, including usage that falls within free-tier allowances and may result in zero cost.

**Note:** Cost and pricing fields are populated only when `Metric` is `cost`; otherwise they are absent from responses.

The request body is optional. When it is omitted, or when `TimePeriod` is omitted, the range defaults to the start of the current month through today. The maximum date range is 31 days.

Filters of different kinds are combined with AND. Values within one tag filter are combined with OR. Filter values that do not match usage produce an empty result set.

Results can be grouped by up to two groups, in any combination of dimension keys and resource-tag keys. Tag groups are returned in the `Tags` field. Usage without a requested tag remains in an untagged group, with that key omitted from `Tags`.

Requests that use tag filtering or tag grouping return HTTP 400 when the underlying usage data source does not support tags.

Requests that use dimension grouping return HTTP 400 when the underlying usage data source does not support dimensions.

`Granularity` is optional. When it is omitted, the response is as described above. With `DAILY`, each record covers one day. With `PERIOD`, each record covers the whole time period: `ChargePeriodStart` is the first day of the period and `ChargePeriodEnd` is the day after its last day. For `usage`, `ConsumedQuantity` is the sum of the daily quantities in the bucket.

When `Granularity` is set and `Metric` is `cost`, each record is one billable metric for one bucket. `PricingQuantity` and `BilledCost` are summed across pricing tiers, so unit prices and the list and contracted costs derived from them are absent. Only cost held in US dollars is summed, so a total can be lower than the sum of the `cost` records returned without `Granularity` for the same range when that range also holds cost in another credit type.

Requests for `usage` that use `PERIOD` granularity return HTTP 400 when the underlying usage data source does not support it.

##### Security

<details>

<summary>API Token</summary>



The preferred authorization scheme for interacting with the Cloudflare API. <a href="https://developers.cloudflare.com/fundamentals/api/get-started/create-token/">Create a token</a>.

**Example:**<code>Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY</code>

</details>

<details>

<summary>API Email + API Key</summary>



The previous authorization scheme for interacting with the Cloudflare API, used in conjunction with a Global API key.

**Example:**<code>X-Auth-Email: user@example.com</code>

The previous authorization scheme for interacting with the Cloudflare API. When possible, use API tokens instead of Global API keys.

**Example:**<code>X-Auth-Key: 144c9defac04969c7bfad8efaa8ea194</code>

</details>

##### P ath ParametersExpand Collapse

account\_id: string

Represents a Cloudflare resource identifier tag.

maxLength32

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

<details>

<summary>

FilterBy: optional object { BillableMetricIds, ProductFamilyIds, Tags }

Usage filters. Filters of different kinds are combined with AND, so a record must match every filter present to be returned.

</summary>

BillableMetricIds: optional array of string

Restrict results to rows whose <code>x_BillableMetricId</code> matches one of these billable metric ids (e.g. <code>workers_standard_requests</code>). Values must be unique. Cost billed under an archived billable metric carries that metric’s catalog public id as <code>x_BillableMetricId</code> and is never matched by this filter; omit the filter to include it.

<a href="#">Link to this property</a>

ProductFamilyIds: optional array of string

Restrict results to billable metrics belonging to these product families. Values must be unique UUIDs.

<a href="#">Link to this property</a>

<details>

<summary>

Tags: optional array of object { Key, Values }

Restrict results by resource tags. Filters for different keys are combined with AND, while values within one filter are combined with OR. Keys must be unique and are case-sensitive.

</summary>

Key: string

Case-sensitive resource-tag key.

maxLength256

minLength1

<a href="#">Link to this property</a>

Values: array of string

Tag values to match. Values are combined with OR and must be unique. An empty string matches a key-only tag.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(params)%200%20%3E%20(param)%20FilterBy%20%3E%20(schema)>)

<details>

<summary>

Granularity: optional "DAILY" or "PERIOD"

Optional time bucket to sum records over. <code>DAILY</code> returns one record per day. <code>PERIOD</code> returns one record for the whole time period. When set with <code>Metric</code> <code>cost</code>, cost is summed across pricing tiers into one record per billable metric per bucket. When omitted, records are not summed: <code>usage</code> returns daily records and <code>cost</code> returns one record per rated breakdown. Available only on <code>POST</code> account usage.

</summary>

One of the following:

"DAILY"

<a href="#">Link to this property</a>

"PERIOD"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(params)%200%20%3E%20(param)%20Granularity%20%3E%20(schema)>)

<details>

<summary>

GroupBy: optional array of object { Key, Type }

Grouping definitions used to split result rows. At most two unique keys may be supplied.

</summary>

Key: string

Case-sensitive resource-tag key (for TAG) or dimension key (for DIMENSION), e.g. team, region, account\_id or zone\_id.

maxLength256

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

Type: "TAG" or "DIMENSION"

Group category.

</summary>

One of the following:

"TAG"

<a href="#">Link to this property</a>

"DIMENSION"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(params)%200%20%3E%20(param)%20GroupBy%20%3E%20(schema)>)

<details>

<summary>

Metric: optional "usage" or "cost"

Type of cost/usage records to retrieve. <code>usage</code> returns unrated usage quantities. <code>cost</code> returns rated usage with cost and pricing fields; it is available only on <code>POST</code> account usage and only when the underlying usage data source is ClickHouse (other sources return an empty result set). Requests that combine <code>cost</code> with <code>GroupBy</code> or <code>FilterBy.Tags</code> return HTTP 400. Unrelated to <code>FilterBy.BillableMetricIds</code>. Defaults to <code>usage</code> when omitted.

</summary>

One of the following:

"usage"

<a href="#">Link to this property</a>

"cost"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(params)%200%20%3E%20(param)%20Metric%20%3E%20(schema)>)

<details>

<summary>

TimePeriod: optional object { From, To }

Charge period to query, i.e. when consumption happened, not when it was billed. <code>From</code> is inclusive and <code>To</code> is exclusive. <code>From</code> and <code>To</code> must be supplied together; supplying one without the other is an error. When both are omitted the range defaults to the start of the current month through today.

</summary>

From: optional string

Start of the range (ISO 8601). Required if <code>To</code> is set.

formatdate-time

<a href="#">Link to this property</a>

To: optional string

End of the range (ISO 8601). Required if <code>From</code> is set. Must be after <code>From</code> and no more than 31 days after it.

formatdate-time

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(params)%200%20%3E%20(param)%20TimePeriod%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

errors: array of object { message, code }

Contains error details if the request failed.

</summary>

message: string

Describes the error or notice.

<a href="#">Link to this property</a>

code: optional number

Identifies the error or notice type.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

<details>

<summary>

messages: array of object { message, code }

Contains informational notices about the response.

</summary>

message: string

Describes the error or notice.

<a href="#">Link to this property</a>

code: optional number

Identifies the error or notice type.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(network%20schema)%20%3E%20(property)%20messages>)

<details>

<summary>

result: array of object { ChargeCategory, ChargeDescription, ChargeFrequency, 33 more }

Contains the array of cost and usage records.

</summary>

ChargeCategory: "Usage"

Highest-level classification of a charge based on the nature of how it gets billed. Currently only “Usage” is supported.

<a href="#">Link to this property</a>

ChargeDescription: string

Self-contained summary of the charge’s purpose and price.

<a href="#">Link to this property</a>

ChargeFrequency: "Usage-Based"

Indicates how often a charge occurs. Currently only “Usage-Based” is supported.

<a href="#">Link to this property</a>

ChargePeriodEnd: string

Exclusive end of the time interval during which the usage was consumed.

formatdate-time

<a href="#">Link to this property</a>

ChargePeriodStart: string

Inclusive start of the time interval during which the usage was consumed.

formatdate-time

<a href="#">Link to this property</a>

ConsumedUnit: string

Unit of measure for the consumed quantity (e.g., “GB”, “Requests”, “vCPU-Hours”).

<a href="#">Link to this property</a>

HostProviderName: string

Name of the entity providing the underlying infrastructure or platform.

<a href="#">Link to this property</a>

InvoiceIssuerName: string

Name of the entity responsible for invoicing for the services consumed.

<a href="#">Link to this property</a>

ServiceProviderName: string

Name of the entity that made the services available for purchase.

<a href="#">Link to this property</a>

x\_BillableMetricId: string

The unique identifier for the billable metric in the Cloudflare catalog. For cost billed under a since-archived billable metric this is the metric’s catalog public id (a UUID) rather than its usage metric name, so it stays separate from the live metric that replaced it. Cloudflare extension; replaces FOCUS SkuId.

<a href="#">Link to this property</a>

BilledCost: optional number

A charge serving as the basis for invoicing, inclusive of all reduced rates and discounts while excluding the amortization of upfront charges (one-time or recurring).

<a href="#">Link to this property</a>

BillingAccountId: optional string

Public identifier of the Cloudflare account (account tag). Omitted when account is not part of the requested grouping, and always omitted for usage measured at contract level, even when grouping by account: that usage is returned as its own record with no account.

<a href="#">Link to this property</a>

BillingAccountName: optional string

Display name of the Cloudflare account. Omitted when account is not part of the requested grouping, and for usage measured at contract level.

<a href="#">Link to this property</a>

BillingCurrency: optional string

Currency that a charge was billed in (ISO 4217).

<a href="#">Link to this property</a>

BillingPeriodEnd: optional string

Exclusive end of the billing cycle that contains this usage record.

formatdate-time

<a href="#">Link to this property</a>

BillingPeriodStart: optional string

Inclusive start of the billing cycle that contains this usage record.

formatdate-time

<a href="#">Link to this property</a>

ChargeClass: optional "Correction"

Indicates whether the row represents a correction to one or more charges invoiced in a previous billing period.

<a href="#">Link to this property</a>

ConsumedQuantity: optional number

Measured usage amount within the charge period. Reflects raw metered consumption before pricing transformations.

<a href="#">Link to this property</a>

ContractedCost: optional number

Cost calculated by multiplying ContractedUnitPrice and the corresponding PricingQuantity.

<a href="#">Link to this property</a>

ContractedUnitPrice: optional number

The agreed-upon unit price for a single PricingUnit of the associated billable metric, inclusive of negotiated discounts, if present, while excluding any other discounts.

<a href="#">Link to this property</a>

EffectiveCost: optional number

The amortized cost of the charge after applying all reduced rates, discounts, and the applicable portion of relevant, prepaid purchases (one-time or recurring) that covered the charge.

<a href="#">Link to this property</a>

ListCost: optional number

Cost calculated by multiplying ListUnitPrice and the corresponding PricingQuantity.

<a href="#">Link to this property</a>

ListUnitPrice: optional number

Suggested provider-published unit price for a single PricingUnit of the associated billable metric, exclusive of any discounts.

<a href="#">Link to this property</a>

PricingQuantity: optional number

Volume of a given service used or purchased, based on the PricingUnit.

<a href="#">Link to this property</a>

PricingUnit: optional string

Provider-specified measurement unit for determining unit prices, indicating how the provider rates measured usage after applying pricing rules like block pricing.

<a href="#">Link to this property</a>

RegionId: optional string

Provider-assigned identifier for an isolated geographic area where a service is provided.

<a href="#">Link to this property</a>

RegionName: optional string

Name of an isolated geographic area where a service is provided.

<a href="#">Link to this property</a>

SubAccountId: optional string

Unique identifier assigned to a grouping of services. For Cloudflare, this is the subscription or contract ID.

<a href="#">Link to this property</a>

SubAccountName: optional string

Name assigned to a grouping of services. For Cloudflare, this is the subscription or contract display name.

<a href="#">Link to this property</a>

<details>

<summary>

Tags: optional map\[string or true]

Tag values for the requested <code>GroupBy</code> keys. Omitted when <code>GroupBy</code> is not provided. Missing keys are omitted, and key-only tags are returned as boolean <code>true</code>. All other tag values are strings.

</summary>

One of the following:

string

<a href="#">Link to this property</a>

true

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

x\_BillableMetricName: optional string

The display name of the billable metric. Cloudflare extension; replaces FOCUS SkuMeter.

<a href="#">Link to this property</a>

x\_ProductCategoryName: optional string

The product category the charge belongs to (e.g., “Developer”, “Cloudflare One”). Cloudflare extension; replaces FOCUS ServiceCategory.

<a href="#">Link to this property</a>

x\_ProductFamilyId: optional string

The unique identifier for the product family in the Cloudflare catalog. Cloudflare extension; replaces FOCUS ServiceId.

<a href="#">Link to this property</a>

x\_ProductFamilyName: optional string

The product family the charge belongs to (e.g., “R2”, “Workers”). Cloudflare extension; replaces FOCUS ServiceName.

<a href="#">Link to this property</a>

x\_ZoneId: optional string

The identifier for the Cloudflare zone (zone tag). Omitted when zone is not part of the requested grouping, and always omitted for usage measured at contract level, even when grouping by zone. Cloudflare extension.

<a href="#">Link to this property</a>

x\_ZoneName: optional string

The display name of the Cloudflare zone. Omitted when zone is not part of the requested grouping, and for usage measured at contract level. Cloudflare extension.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

Indicates whether the API call was successful.

[Link to this property](#)%20billing.usage%20%3E%20(method)%20query_account_usage_v2%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Query Account Usage (Version 2, Alpha, Restricted)

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billable/usage \
    -X POST \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "errors": [
    {
      "message": "message",
      "code": 0
    }
  ],
  "messages": [
    {
      "message": "message",
      "code": 0
    }
  ],
  "result": [
    {
      "ChargeCategory": "Usage",
      "ChargeDescription": "Workers Standard Requests",
      "ChargeFrequency": "Usage-Based",
      "ChargePeriodEnd": "2025-05-02T00:00:00Z",
      "ChargePeriodStart": "2025-05-01T00:00:00Z",
      "ConsumedUnit": "Requests",
      "HostProviderName": "Cloudflare",
      "InvoiceIssuerName": "Cloudflare",
      "ServiceProviderName": "Cloudflare",
      "x_BillableMetricId": "workers_standard_requests",
      "BilledCost": 0,
      "BillingAccountId": "023e105f4ecef8ad9ca31a8372d0c353",
      "BillingAccountName": "My Account",
      "BillingCurrency": "USD",
      "BillingPeriodEnd": "2025-06-01T00:00:00Z",
      "BillingPeriodStart": "2025-05-01T00:00:00Z",
      "ChargeClass": "Correction",
      "ConsumedQuantity": 150000,
      "ContractedCost": 0.75,
      "ContractedUnitPrice": 0.000005,
      "EffectiveCost": 0,
      "ListCost": 0.75,
      "ListUnitPrice": 0.000005,
      "PricingQuantity": 150000,
      "PricingUnit": "Requests",
      "RegionId": "EEUR",
      "RegionName": "Eastern Europe",
      "SubAccountId": "c9bd752d-9ca8-411d-b804-be44a758057f",
      "SubAccountName": "My Subscription",
      "Tags": {
        "team": "fintech"
      },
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

##### Returns Examples

200 example

```
{
  "errors": [
    {
      "message": "message",
      "code": 0
    }
  ],
  "messages": [
    {
      "message": "message",
      "code": 0
    }
  ],
  "result": [
    {
      "ChargeCategory": "Usage",
      "ChargeDescription": "Workers Standard Requests",
      "ChargeFrequency": "Usage-Based",
      "ChargePeriodEnd": "2025-05-02T00:00:00Z",
      "ChargePeriodStart": "2025-05-01T00:00:00Z",
      "ConsumedUnit": "Requests",
      "HostProviderName": "Cloudflare",
      "InvoiceIssuerName": "Cloudflare",
      "ServiceProviderName": "Cloudflare",
      "x_BillableMetricId": "workers_standard_requests",
      "BilledCost": 0,
      "BillingAccountId": "023e105f4ecef8ad9ca31a8372d0c353",
      "BillingAccountName": "My Account",
      "BillingCurrency": "USD",
      "BillingPeriodEnd": "2025-06-01T00:00:00Z",
      "BillingPeriodStart": "2025-05-01T00:00:00Z",
      "ChargeClass": "Correction",
      "ConsumedQuantity": 150000,
      "ContractedCost": 0.75,
      "ContractedUnitPrice": 0.000005,
      "EffectiveCost": 0,
      "ListCost": 0.75,
      "ListUnitPrice": 0.000005,
      "PricingQuantity": 150000,
      "PricingUnit": "Requests",
      "RegionId": "EEUR",
      "RegionName": "Eastern Europe",
      "SubAccountId": "c9bd752d-9ca8-411d-b804-be44a758057f",
      "SubAccountName": "My Subscription",
      "Tags": {
        "team": "fintech"
      },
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