---
title: "List Account Billable Metrics (Version 2, Alpha, Restricted)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Account Billable Metrics (Version 2, Alpha, Restricted)

Path: API Reference › Billing › Usage

`GET /accounts/{account_id}/billable/usage/billable-metrics`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billable/usage/billable-metrics`

Lists billable metrics available to the account through contracts and
subscriptions that overlap the requested period. Results are
deduplicated and ordered. If no qualifying contract exists, the
result is an empty array.

When `from` and `to` are omitted, the period defaults to the start of
the current month through today. The maximum date range is 31 days.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`billable-usage-v2-get-account-billable-metrics.path.account_id`; string, required) — Identifies the Cloudflare account.
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `from` (`billable-usage-v2-get-account-billable-metrics.query.from`; string, optional) — Start date for the usage query (ISO 8601). Required if `to` is set. When omitted along with `to`, defaults to the start of the current month. Filters by charge period (when consumption happened), not billing period. The maximum date range is 31 days.
  - format: `date` · example: `"2025-05-01"`
- `to` (`billable-usage-v2-get-account-billable-metrics.query.to`; string, optional) — End date for the usage query (ISO 8601). Required if `from` is set. When omitted along with `from`, defaults to today. Filters by charge period (when consumption happened), not billing period. The maximum date range is 31 days.
  - format: `date` · example: `"2025-05-31"`

## Code samples

### cf CLI

```cf
cf billing usage get-account-billable-metrics
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billable/usage/billable-metrics \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Account billable metrics were successfully retrieved.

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
      "DimensionKeys": [
        "ZONE_ID",
        "REGION"
      ],
      "Id": "string",
      "Name": "string",
      "ProductCategory": [
        {
          "Id": "string",
          "Name": "string"
        }
      ],
      "ProductFamily": [
        {
          "Id": "string",
          "Name": "string"
        }
      ],
      "TagKeys": [
        "environment",
        "team"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`billable-usage-v2-get-account-billable-metrics.response.200.errors`; array of object, required, nullable)
  - `message` (`billable-usage-v2-get-account-billable-metrics.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-get-account-billable-metrics.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-v2-get-account-billable-metrics.response.200.messages`; array of object, required, nullable)
  - `message` (`billable-usage-v2-get-account-billable-metrics.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-get-account-billable-metrics.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-v2-get-account-billable-metrics.response.200.result`; array of object, required)
  - `DimensionKeys` (`billable-usage-v2-get-account-billable-metrics.response.200.result.DimensionKeys`; array of string, required) — Dimension keys defined for this billable metric. Use them as `Key` in a `DIMENSION` `GroupBy` on the account usage endpoint. They do not depend on the requested period, and a key can be listed even when no usage in the period carries it. Empty when the metric defines no dimensions.
    - example: `["ZONE_ID","REGION"]`
  - `Id` (`billable-usage-v2-get-account-billable-metrics.response.200.result.Id`; string, required) — Public catalog identifier of the billable metric.
  - `Name` (`billable-usage-v2-get-account-billable-metrics.response.200.result.Name`; string, required) — Human-readable billable metric name.
  - `ProductCategory` (`billable-usage-v2-get-account-billable-metrics.response.200.result.ProductCategory`; array of object, required)
    - `Id` (`billable-usage-v2-get-account-billable-metrics.response.200.result.ProductCategory.Id`; string, required)
    - `Name` (`billable-usage-v2-get-account-billable-metrics.response.200.result.ProductCategory.Name`; string, required)
  - `ProductFamily` (`billable-usage-v2-get-account-billable-metrics.response.200.result.ProductFamily`; array of object, required)
    - `Id` (`billable-usage-v2-get-account-billable-metrics.response.200.result.ProductFamily.Id`; string, required)
    - `Name` (`billable-usage-v2-get-account-billable-metrics.response.200.result.ProductFamily.Name`; string, required)
  - `TagKeys` (`billable-usage-v2-get-account-billable-metrics.response.200.result.TagKeys`; array of string, required) — Resource-tag keys observed on this metric's usage within the requested period, sorted and deduplicated. Use them as `Key` in a `TAG` `GroupBy` or in `FilterBy.Tags` on the account usage endpoint. Because the list reflects recorded usage, it changes with `from` and `to`, and is empty when no tagged usage exists in the period or tag-key discovery is not available.
    - example: `["environment","team"]`
- `success` (`billable-usage-v2-get-account-billable-metrics.response.200.success`; boolean, required)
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

- `errors` (`billable-usage-v2-get-account-billable-metrics.response.4XX.errors`; array of object, required) — Contains error details describing why the request failed.
  - example: `[{"code":1183,"message":"Invalid request parameters: Please ensure all required parameters are included and correctly formatted."}]`
  - `message` (`billable-usage-v2-get-account-billable-metrics.response.4XX.errors.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-get-account-billable-metrics.response.4XX.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`billable-usage-v2-get-account-billable-metrics.response.4XX.messages`; array of object, required, nullable) — Contains informational notices about the response.
  - `message` (`billable-usage-v2-get-account-billable-metrics.response.4XX.messages.message`; string, required) — Describes the error or notice.
  - `code` (`billable-usage-v2-get-account-billable-metrics.response.4XX.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`billable-usage-v2-get-account-billable-metrics.response.4XX.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`billable-usage-v2-get-account-billable-metrics.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/usage/methods/get-account-billable-metrics/index.md
