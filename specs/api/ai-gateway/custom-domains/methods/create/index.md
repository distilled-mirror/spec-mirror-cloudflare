---
title: "Create a custom domain for a gateway"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a custom domain for a gateway

Path: API Reference › AI Gateway › Custom Domains

`POST /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/custom-domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/custom-domains`

Provisions a Cloudflare-for-SaaS custom hostname and returns the CNAME target to point DNS at.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-create-custom-domain.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-create-custom-domain.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`

## Request body

- `domain` (`aig-config-create-custom-domain.domain`; string, required) — Custom hostname that you own, such as `ai.example.com`.
  - maxLength: `253` · minLength: `1` · pattern: `^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?)+$` · example: `"ai.acme.com"`
- `zone_id` (`aig-config-create-custom-domain.zone_id`; string, required) — ID of the Cloudflare zone that contains the custom hostname.
  - pattern: `^[0-9a-f]{32}$` · example: `"395566f4c8a5b9d2a5fc0d457b007c44"`
- `minTLS` (`aig-config-create-custom-domain.minTLS`; string, optional)
  - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"`

## Example request

```json
{
  "domain": "ai.acme.com",
  "minTLS": "1.0",
  "zone_id": "395566f4c8a5b9d2a5fc0d457b007c44"
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway custom-domains create <gateway-id> \
    --domain <domain> \
    --zone-id <zone-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/custom-domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domain":"ai.acme.com","zone_id":"395566f4c8a5b9d2a5fc0d457b007c44"}'
```

## Responses

### 200

The created custom domain and the CNAME target to configure.

#### Example

```json
{
  "result": {
    "cname_target": "string",
    "created_at": 1717459200000,
    "gateway_id": "string",
    "hostname": "string",
    "modified_at": 1717459200000,
    "status": "initializing"
  },
  "success": true
}
```

- `result` (`aig-config-create-custom-domain.response.200.result`; object, required)
  - `cname_target` (`aig-config-create-custom-domain.response.200.result.cname_target`; string, required)
  - `created_at` (`aig-config-create-custom-domain.response.200.result.created_at`; integer, required) — epoch milliseconds
    - example: `1717459200000`
  - `gateway_id` (`aig-config-create-custom-domain.response.200.result.gateway_id`; string, required)
  - `hostname` (`aig-config-create-custom-domain.response.200.result.hostname`; string, required)
  - `modified_at` (`aig-config-create-custom-domain.response.200.result.modified_at`; integer, required) — epoch milliseconds
    - example: `1717459200000`
  - `status` (`aig-config-create-custom-domain.response.200.result.status`; string, required)
    - one of `"initializing"`, `"pending_dcv"`, `"active"`, `"blocked"`, `"error"`
- `success` (`aig-config-create-custom-domain.response.200.success`; boolean, required)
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

- `errors` (`aig-config-create-custom-domain.response.400.errors`; array of object, required)
  - `message` (`aig-config-create-custom-domain.response.400.errors.message`; string, required)
- `result` (`aig-config-create-custom-domain.response.400.result`; object, required)
- `success` (`aig-config-create-custom-domain.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-domains/methods/create/index.md
