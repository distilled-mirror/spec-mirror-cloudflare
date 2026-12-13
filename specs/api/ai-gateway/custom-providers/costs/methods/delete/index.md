---
title: "Delete a custom provider pricing rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a custom provider pricing rule

Path: API Reference › AI Gateway › Custom Providers › Costs

`DELETE /accounts/{account_id}/ai-gateway/custom-providers/costs/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/custom-providers/costs/{id}`

Deletes a custom provider pricing rule. Requests to the matched model stop using its prices.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-delete-account-provider-cost.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `id` (`aig-config-delete-account-provider-cost.path.id`; string, required)
  - format: `uuid`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/custom-providers/costs/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the Object if it was successfully deleted

#### Example

```json
{
  "result": {
    "account_provider_id": "74261171-29bc-4819-86e4-4bb0e37cd1e0",
    "changed_by": "manual",
    "cost_in": 0,
    "cost_out": 0,
    "cost_type": "tokens",
    "created_at": "2019-08-24T14:15:22Z",
    "enable": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "model": "string",
    "model_rule": "equals",
    "modified_at": "2019-08-24T14:15:22Z",
    "token_pricing": "string",
    "weight": 0
  },
  "success": true
}
```

- `result` (`aig-config-delete-account-provider-cost.response.200.result`; object, required)
  - `account_provider_id` (`aig-config-delete-account-provider-cost.response.200.result.account_provider_id`; string, required)
    - format: `uuid`
  - `created_at` (`aig-config-delete-account-provider-cost.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`aig-config-delete-account-provider-cost.response.200.result.id`; string, required)
    - format: `uuid`
  - `model` (`aig-config-delete-account-provider-cost.response.200.result.model`; string, required)
  - `modified_at` (`aig-config-delete-account-provider-cost.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `changed_by` (`aig-config-delete-account-provider-cost.response.200.result.changed_by`; string, optional)
    - default: `"manual"`
  - `cost_in` (`aig-config-delete-account-provider-cost.response.200.result.cost_in`; number, optional)
  - `cost_out` (`aig-config-delete-account-provider-cost.response.200.result.cost_out`; number, optional)
  - `cost_type` (`aig-config-delete-account-provider-cost.response.200.result.cost_type`; string, optional)
    - default: `"tokens"`
  - `enable` (`aig-config-delete-account-provider-cost.response.200.result.enable`; boolean, optional)
  - `model_rule` (`aig-config-delete-account-provider-cost.response.200.result.model_rule`; string, optional)
    - one of `"equals"`, `"starts-with"`, `"contains"` · default: `"equals"`
  - `token_pricing` (`aig-config-delete-account-provider-cost.response.200.result.token_pricing`; string, optional)
  - `weight` (`aig-config-delete-account-provider-cost.response.200.result.weight`; integer, optional)
- `success` (`aig-config-delete-account-provider-cost.response.200.success`; boolean, required)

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

- `errors` (`aig-config-delete-account-provider-cost.response.404.errors`; array of object, required)
  - `code` (`aig-config-delete-account-provider-cost.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-delete-account-provider-cost.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-delete-account-provider-cost.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-providers/costs/methods/delete/index.md
