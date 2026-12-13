---
title: "Delete a policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a policy

Path: API Reference › AI Gateway › Policies

`DELETE /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/{id}`

Deletes a policy from a gateway. It also discards the policy's draft, if any.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-delete-policy.path.account_id`; string, required) — The account ID.
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-delete-policy.path.gateway_id`; string, required) — The gateway ID.
  - example: `"my-gateway"`
- `id` (`aig-config-delete-policy.path.id`; string, required) — The policy ID.
  - example: `"c8c1b6f0-2f4a-4a3e-9f1a-3d6f1e2b7c90"`

## Code samples

### cf CLI

```cf
cf ai-gateway policies delete <id> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/policies/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the id of the deleted policy

#### Example

```json
{
  "result": {
    "id": "string"
  },
  "success": true
}
```

- `result` (`aig-config-delete-policy.response.200.result`; object, required) — The deleted policy.
  - `id` (`aig-config-delete-policy.response.200.result.id`; string, required) — The ID of the deleted policy.
- `success` (`aig-config-delete-policy.response.200.success`; boolean, required) — Whether the request succeeded.
  - one of `true`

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

- `errors` (`aig-config-delete-policy.response.404.errors`; array of object, required)
  - `code` (`aig-config-delete-policy.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-delete-policy.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-delete-policy.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/policies/methods/delete/index.md
