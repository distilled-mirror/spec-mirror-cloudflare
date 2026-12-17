---
title: "Discard all policy drafts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Discard all policy drafts

Path: API Reference › AI Gateway › Policy Drafts

`DELETE /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policy_drafts`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policy_drafts`

Discards every draft on a gateway, including drafts saved in the dashboard. Live policies are unchanged.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-delete-policy-drafts.path.account_id`; string, required) — The account ID.
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-delete-policy-drafts.path.gateway_id`; string, required) — The gateway ID.
  - example: `"my-gateway"`

## Code samples

### cf CLI

```cf
cf ai-gateway policy-drafts delete-all <gateway-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/policy_drafts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns how many drafts were discarded

#### Example

```json
{
  "result": {
    "count": 0
  },
  "success": true
}
```

- `result` (`aig-config-delete-policy-drafts.response.200.result`; object, required)
  - `count` (`aig-config-delete-policy-drafts.response.200.result.count`; integer, required) — How many drafts were discarded.
- `success` (`aig-config-delete-policy-drafts.response.200.success`; boolean, required) — Whether the request succeeded.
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

- `errors` (`aig-config-delete-policy-drafts.response.404.errors`; array of object, required)
  - `code` (`aig-config-delete-policy-drafts.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-delete-policy-drafts.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-delete-policy-drafts.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/policy-drafts/methods/delete-all/index.md
