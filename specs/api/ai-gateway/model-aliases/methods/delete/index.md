---
title: "Delete a model alias"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a model alias

Path: API Reference › AI Gateway › Model Aliases

`DELETE /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases/{id}`

Deletes a model alias from a gateway.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-delete-model-alias.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-delete-model-alias.path.gateway_id`; string, required)
  - example: `"my-gateway"`
- `id` (`aig-config-delete-model-alias.path.id`; string, required)
  - example: `"c8c1b6f0-2f4a-4a3e-9f1a-3d6f1e2b7c90"`

## Code samples

### cf CLI

```cf
cf ai-gateway model-aliases delete <id> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/model_aliases/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the deleted model alias

#### Example

```json
{
  "result": {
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
  },
  "success": true
}
```

- `result` (`aig-config-delete-model-alias.response.200.result`; object, required)
  - `created_at` (`aig-config-delete-model-alias.response.200.result.created_at`; integer, required)
  - `gateway_id` (`aig-config-delete-model-alias.response.200.result.gateway_id`; string, required)
  - `id` (`aig-config-delete-model-alias.response.200.result.id`; string, required)
  - `models` (`aig-config-delete-model-alias.response.200.result.models`; array of object, required)
    - `model` (`aig-config-delete-model-alias.response.200.result.models.model`; string, required)
      - maxLength: `256` · minLength: `1`
    - `providers` (`aig-config-delete-model-alias.response.200.result.models.providers`; array of string, optional)
      - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9-]+$`
  - `name` (`aig-config-delete-model-alias.response.200.result.name`; string, required)
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9]+(?:[._-][a-z0-9]+)*$`
  - `updated_at` (`aig-config-delete-model-alias.response.200.result.updated_at`; integer, required)
  - `routing` (`aig-config-delete-model-alias.response.200.result.routing`; object, optional, nullable)
    - `algorithm` (`aig-config-delete-model-alias.response.200.result.routing.algorithm`; string, optional)
      - one of `"preferred"`, `"smart"`
    - `mode` (`aig-config-delete-model-alias.response.200.result.routing.mode`; string, optional)
      - one of `"cost"`, `"best"`
- `success` (`aig-config-delete-model-alias.response.200.success`; boolean, required)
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

- `errors` (`aig-config-delete-model-alias.response.400.errors`; array of object, required)
  - `message` (`aig-config-delete-model-alias.response.400.errors.message`; string, required)
- `result` (`aig-config-delete-model-alias.response.400.result`; object, required)
- `success` (`aig-config-delete-model-alias.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/model-aliases/methods/delete/index.md
