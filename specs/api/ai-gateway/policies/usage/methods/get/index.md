---
title: "Get policy usage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get policy usage

Path: API Reference › AI Gateway › Policies › Usage

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/{id}/usage`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/{id}/usage`

Returns the spend and request count a policy matched in a time range, broken down by each value of the policy's actor dimensions. Costs are in USD. Without `end`, the range ends now. Without `start`, it starts at the beginning of the last `period` that starts before `end` for a `named-interval` limit, `window` seconds before `end` for a `fixed` or `sliding` limit, or 7 days before `end` for any other policy, and never more than 90 days before `end`. The range can't exceed 90 days.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-get-policy-usage.path.account_id`; string, required) — The account ID.
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-get-policy-usage.path.gateway_id`; string, required) — The gateway ID.
  - example: `"my-gateway"`
- `id` (`aig-config-get-policy-usage.path.id`; string, required) — The policy ID.
  - example: `"c8c1b6f0-2f4a-4a3e-9f1a-3d6f1e2b7c90"`

## Query parameters

- `start` (`aig-config-get-policy-usage.query.start`; string, optional) — The start of the range. The operation describes the default.
  - format: `date-time`
- `end` (`aig-config-get-policy-usage.query.end`; string, optional) — The end of the range. Defaults to now.
  - format: `date-time`

## Code samples

### cf CLI

```cf
cf ai-gateway policies usage get <id> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/policies/$ID/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the policy's usage

#### Example

```json
{
  "result": {
    "end": "2019-08-24T14:15:22Z",
    "start": "2019-08-24T14:15:22Z",
    "total_cost": 0,
    "total_requests": 0,
    "usage_by_dimension": {
      "property1": [
        {
          "cost": 0,
          "requests": 0,
          "value": "string"
        }
      ],
      "property2": [
        {
          "cost": 0,
          "requests": 0,
          "value": "string"
        }
      ]
    }
  },
  "success": true
}
```

- `result` (`aig-config-get-policy-usage.response.200.result`; object, required) — The policy's usage.
  - `end` (`aig-config-get-policy-usage.response.200.result.end`; string, required) — The end of the range used.
    - format: `date-time`
  - `start` (`aig-config-get-policy-usage.response.200.result.start`; string, required) — The start of the range used.
    - format: `date-time`
  - `total_cost` (`aig-config-get-policy-usage.response.200.result.total_cost`; number, required) — The total spend in USD.
  - `total_requests` (`aig-config-get-policy-usage.response.200.result.total_requests`; integer, required) — The total requests matched.
  - `usage_by_dimension` (`aig-config-get-policy-usage.response.200.result.usage_by_dimension`; map of array\<object\>, required) — Usage per value, keyed by each dimension in the policy's actor.
- `success` (`aig-config-get-policy-usage.response.200.success`; boolean, required) — Whether the request succeeded.
  - one of `true`

### 400

Input Validation Error

#### Example

```json
{
  "errors": [
    {
      "code": 7001,
      "message": "Input Validation Error",
      "path": [
        "body"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-get-policy-usage.response.400.errors`; array of object, required)
  - `code` (`aig-config-get-policy-usage.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-get-policy-usage.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-get-policy-usage.response.400.errors.path`; array of string, required)
- `success` (`aig-config-get-policy-usage.response.400.success`; boolean, required)

### 403

Policy usage is not available in this environment.

#### Example

```json
{
  "errors": [
    {
      "code": 7026,
      "message": "Policy usage is not available in this environment."
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-get-policy-usage.response.403.errors`; array of object, required)
  - `code` (`aig-config-get-policy-usage.response.403.errors.code`; number, required)
    - example: `7026`
  - `message` (`aig-config-get-policy-usage.response.403.errors.message`; string, required)
    - example: `"Policy usage is not available in this environment."`
- `success` (`aig-config-get-policy-usage.response.403.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-get-policy-usage.response.404.errors`; array of object, required)
  - `code` (`aig-config-get-policy-usage.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-get-policy-usage.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-get-policy-usage.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/policies/usage/methods/get/index.md
