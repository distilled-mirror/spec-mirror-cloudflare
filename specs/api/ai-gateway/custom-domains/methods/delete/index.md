---
title: "Delete a custom domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a custom domain

Path: API Reference › AI Gateway › Custom Domains

`DELETE /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/custom-domains/{hostname}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/custom-domains/{hostname}`

Deletes a custom domain from an AI Gateway and removes its Cloudflare for SaaS custom hostname.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-delete-custom-domain.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-delete-custom-domain.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `hostname` (`aig-config-delete-custom-domain.path.hostname`; string, required) — Custom hostname that you own, such as `ai.example.com`.
  - maxLength: `253` · minLength: `1` · pattern: `^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?)+$` · example: `"ai.acme.com"`

## Code samples

### cf CLI

```cf
cf ai-gateway custom-domains delete <hostname> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/custom-domains/$HOSTNAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the Object if it was successfully deleted

#### Example

```json
{
  "result": {
    "created_at": 1717459200000,
    "gateway_id": "my-gateway",
    "hostname": "ai.acme.com",
    "modified_at": 1717459200000,
    "ssl_hostname_id": "string",
    "status": "initializing"
  },
  "success": true
}
```

- `result` (`aig-config-delete-custom-domain.response.200.result`; object, required)
  - `created_at` (`aig-config-delete-custom-domain.response.200.result.created_at`; integer, required) — epoch milliseconds
    - example: `1717459200000`
  - `gateway_id` (`aig-config-delete-custom-domain.response.200.result.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `hostname` (`aig-config-delete-custom-domain.response.200.result.hostname`; string, required) — Custom hostname that you own, such as `ai.example.com`.
    - maxLength: `253` · minLength: `1` · pattern: `^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?)+$` · example: `"ai.acme.com"`
  - `modified_at` (`aig-config-delete-custom-domain.response.200.result.modified_at`; integer, required) — epoch milliseconds
    - example: `1717459200000`
  - `ssl_hostname_id` (`aig-config-delete-custom-domain.response.200.result.ssl_hostname_id`; string, required, nullable)
  - `status` (`aig-config-delete-custom-domain.response.200.result.status`; string, required)
    - one of `"initializing"`, `"pending_dcv"`, `"active"`, `"blocked"`, `"error"`
- `success` (`aig-config-delete-custom-domain.response.200.success`; boolean, required)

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

- `errors` (`aig-config-delete-custom-domain.response.404.errors`; array of object, required)
  - `code` (`aig-config-delete-custom-domain.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-delete-custom-domain.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-delete-custom-domain.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-domains/methods/delete/index.md
