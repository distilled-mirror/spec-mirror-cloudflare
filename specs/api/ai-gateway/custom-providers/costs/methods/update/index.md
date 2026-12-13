---
title: "Update a custom provider pricing rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a custom provider pricing rule

Path: API Reference › AI Gateway › Custom Providers › Costs

`PATCH /accounts/{account_id}/ai-gateway/custom-providers/costs/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/custom-providers/costs/{id}`

Updates the specified fields of a custom provider pricing rule. Changes clear cached costs for the matched model.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-update-account-provider-cost.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `id` (`aig-config-update-account-provider-cost.path.id`; string, required)
  - format: `uuid`

## Request body

- `cost_in` (`aig-config-update-account-provider-cost.cost_in`; number, optional)
- `cost_out` (`aig-config-update-account-provider-cost.cost_out`; number, optional)
- `cost_type` (`aig-config-update-account-provider-cost.cost_type`; string, optional)
  - default: `"tokens"`
- `enable` (`aig-config-update-account-provider-cost.enable`; boolean, optional)
- `model` (`aig-config-update-account-provider-cost.model`; string, optional)
- `model_rule` (`aig-config-update-account-provider-cost.model_rule`; string, optional)
  - one of `"equals"`, `"starts-with"`, `"contains"` · default: `"equals"`
- `token_pricing` (`aig-config-update-account-provider-cost.token_pricing`; object, optional)
  - `input_audio_tokens` (`aig-config-update-account-provider-cost.token_pricing.input_audio_tokens`; number, optional)
  - `input_cache_creation_tokens` (`aig-config-update-account-provider-cost.token_pricing.input_cache_creation_tokens`; number, optional)
  - `input_cached_tokens` (`aig-config-update-account-provider-cost.token_pricing.input_cached_tokens`; number, optional)
  - `input_image_count` (`aig-config-update-account-provider-cost.token_pricing.input_image_count`; number, optional)
  - `input_image_tokens` (`aig-config-update-account-provider-cost.token_pricing.input_image_tokens`; number, optional)
  - `input_text_tokens` (`aig-config-update-account-provider-cost.token_pricing.input_text_tokens`; number, optional)
  - `input_tokens` (`aig-config-update-account-provider-cost.token_pricing.input_tokens`; number, optional)
  - `input_video_tokens` (`aig-config-update-account-provider-cost.token_pricing.input_video_tokens`; number, optional)
  - `output_image_count` (`aig-config-update-account-provider-cost.token_pricing.output_image_count`; number, optional)
  - `output_reasoning_tokens` (`aig-config-update-account-provider-cost.token_pricing.output_reasoning_tokens`; number, optional)
  - `output_tokens` (`aig-config-update-account-provider-cost.token_pricing.output_tokens`; number, optional)
  - `total_tokens` (`aig-config-update-account-provider-cost.token_pricing.total_tokens`; number, optional)

## Example request

```json
{
  "cost_in": 0,
  "cost_out": 0,
  "cost_type": "tokens",
  "enable": true,
  "model": "string",
  "model_rule": "equals",
  "token_pricing": {
    "input_audio_tokens": 0,
    "input_cache_creation_tokens": 0,
    "input_cached_tokens": 0,
    "input_image_count": 0,
    "input_image_tokens": 0,
    "input_text_tokens": 0,
    "input_tokens": 0,
    "input_video_tokens": 0,
    "output_image_count": 0,
    "output_reasoning_tokens": 0,
    "output_tokens": 0,
    "total_tokens": 0
  }
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/custom-providers/costs/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Returns the updated Object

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

- `result` (`aig-config-update-account-provider-cost.response.200.result`; object, required)
  - `account_provider_id` (`aig-config-update-account-provider-cost.response.200.result.account_provider_id`; string, required)
    - format: `uuid`
  - `created_at` (`aig-config-update-account-provider-cost.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`aig-config-update-account-provider-cost.response.200.result.id`; string, required)
    - format: `uuid`
  - `model` (`aig-config-update-account-provider-cost.response.200.result.model`; string, required)
  - `modified_at` (`aig-config-update-account-provider-cost.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `changed_by` (`aig-config-update-account-provider-cost.response.200.result.changed_by`; string, optional)
    - default: `"manual"`
  - `cost_in` (`aig-config-update-account-provider-cost.response.200.result.cost_in`; number, optional)
  - `cost_out` (`aig-config-update-account-provider-cost.response.200.result.cost_out`; number, optional)
  - `cost_type` (`aig-config-update-account-provider-cost.response.200.result.cost_type`; string, optional)
    - default: `"tokens"`
  - `enable` (`aig-config-update-account-provider-cost.response.200.result.enable`; boolean, optional)
  - `model_rule` (`aig-config-update-account-provider-cost.response.200.result.model_rule`; string, optional)
    - one of `"equals"`, `"starts-with"`, `"contains"` · default: `"equals"`
  - `token_pricing` (`aig-config-update-account-provider-cost.response.200.result.token_pricing`; string, optional)
  - `weight` (`aig-config-update-account-provider-cost.response.200.result.weight`; integer, optional)
- `success` (`aig-config-update-account-provider-cost.response.200.success`; boolean, required)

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

- `errors` (`aig-config-update-account-provider-cost.response.400.errors`; array of object, required)
  - `code` (`aig-config-update-account-provider-cost.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-update-account-provider-cost.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-update-account-provider-cost.response.400.errors.path`; array of string, required)
- `success` (`aig-config-update-account-provider-cost.response.400.success`; boolean, required)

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

- `errors` (`aig-config-update-account-provider-cost.response.404.errors`; array of object, required)
  - `code` (`aig-config-update-account-provider-cost.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-update-account-provider-cost.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-update-account-provider-cost.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-providers/costs/methods/update/index.md
