---
title: "List model aliases"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List model aliases

Path: API Reference › AI Gateway › Model Aliases

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases`

Lists the model aliases configured on a gateway, sorted by name.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-model-aliases.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-list-model-aliases.path.gateway_id`; string, required)
  - example: `"my-gateway"`

## Query parameters

- `page` (`aig-config-list-model-aliases.query.page`; integer, optional)
  - minimum: `1` · default: `1`
- `per_page` (`aig-config-list-model-aliases.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf ai-gateway model-aliases list \
    --gateway-id <gateway-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/model_aliases \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of model aliases

#### Example

```json
{
  "result": [
    {
      "created_at": 0,
      "gateway_id": "string",
      "id": "string",
      "models": [
        {
          "model": "string",
          "providers": [
            "string"
          ]
        }
      ],
      "name": "string",
      "routing": {
        "algorithm": "preferred",
        "mode": "cost"
      },
      "updated_at": 0
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`aig-config-list-model-aliases.response.200.result`; array of object, required)
  - `created_at` (`aig-config-list-model-aliases.response.200.result.created_at`; integer, required)
  - `gateway_id` (`aig-config-list-model-aliases.response.200.result.gateway_id`; string, required)
  - `id` (`aig-config-list-model-aliases.response.200.result.id`; string, required)
  - `models` (`aig-config-list-model-aliases.response.200.result.models`; array of object, required)
    - `model` (`aig-config-list-model-aliases.response.200.result.models.model`; string, required)
      - maxLength: `256` · minLength: `1`
    - `providers` (`aig-config-list-model-aliases.response.200.result.models.providers`; array of string, optional)
      - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9-]+$`
  - `name` (`aig-config-list-model-aliases.response.200.result.name`; string, required)
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9]+(?:[._-][a-z0-9]+)*$`
  - `updated_at` (`aig-config-list-model-aliases.response.200.result.updated_at`; integer, required)
  - `routing` (`aig-config-list-model-aliases.response.200.result.routing`; object, optional, nullable)
    - `algorithm` (`aig-config-list-model-aliases.response.200.result.routing.algorithm`; string, optional)
      - one of `"preferred"`, `"smart"`
    - `mode` (`aig-config-list-model-aliases.response.200.result.routing.mode`; string, optional)
      - one of `"cost"`, `"best"`
- `result_info` (`aig-config-list-model-aliases.response.200.result_info`; object, required)
  - `count` (`aig-config-list-model-aliases.response.200.result_info.count`; integer, required)
  - `page` (`aig-config-list-model-aliases.response.200.result_info.page`; integer, required)
  - `per_page` (`aig-config-list-model-aliases.response.200.result_info.per_page`; integer, required)
  - `total_count` (`aig-config-list-model-aliases.response.200.result_info.total_count`; integer, required)
- `success` (`aig-config-list-model-aliases.response.200.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-config-list-model-aliases.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-model-aliases.response.400.errors.message`; string, required)
- `result` (`aig-config-list-model-aliases.response.400.result`; object, required)
- `success` (`aig-config-list-model-aliases.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/model-aliases/methods/list/index.md
