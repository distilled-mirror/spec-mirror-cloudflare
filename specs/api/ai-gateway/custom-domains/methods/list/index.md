---
title: "List custom domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List custom domains

Path: API Reference › AI Gateway › Custom Domains

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/custom-domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/custom-domains`

Lists the custom domains attached to an AI Gateway, including the certificate and validation status of each domain.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-custom-domain.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-list-custom-domain.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`

## Query parameters

- `page` (`aig-config-list-custom-domain.query.page`; integer, optional)
  - maximum: `9007199254740991` · minimum: `1` · default: `1`
- `per_page` (`aig-config-list-custom-domain.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `20`
- `status` (`aig-config-list-custom-domain.query.status`; string, optional)
  - one of `"initializing"`, `"pending_dcv"`, `"active"`, `"blocked"`, `"error"`
- `search` (`aig-config-list-custom-domain.query.search`; string, optional) — Search by hostname

## Code samples

### cf CLI

```cf
cf ai-gateway custom-domains list \
    --gateway-id <gateway-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/custom-domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List objects

#### Example

```json
{
  "result": [
    {
      "created_at": 1717459200000,
      "gateway_id": "my-gateway",
      "hostname": "ai.acme.com",
      "modified_at": 1717459200000,
      "ssl_hostname_id": "string",
      "status": "initializing"
    }
  ],
  "success": true
}
```

- `result` (`aig-config-list-custom-domain.response.200.result`; array of object, required)
  - `created_at` (`aig-config-list-custom-domain.response.200.result.created_at`; integer, required) — epoch milliseconds
    - example: `1717459200000`
  - `gateway_id` (`aig-config-list-custom-domain.response.200.result.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `hostname` (`aig-config-list-custom-domain.response.200.result.hostname`; string, required) — Custom hostname that you own, such as `ai.example.com`.
    - maxLength: `253` · minLength: `1` · pattern: `^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?)+$` · example: `"ai.acme.com"`
  - `modified_at` (`aig-config-list-custom-domain.response.200.result.modified_at`; integer, required) — epoch milliseconds
    - example: `1717459200000`
  - `ssl_hostname_id` (`aig-config-list-custom-domain.response.200.result.ssl_hostname_id`; string, required, nullable)
  - `status` (`aig-config-list-custom-domain.response.200.result.status`; string, required)
    - one of `"initializing"`, `"pending_dcv"`, `"active"`, `"blocked"`, `"error"`
- `success` (`aig-config-list-custom-domain.response.200.success`; boolean, required)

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

- `errors` (`aig-config-list-custom-domain.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-custom-domain.response.400.errors.message`; string, required)
- `result` (`aig-config-list-custom-domain.response.400.result`; object, required)
- `success` (`aig-config-list-custom-domain.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/custom-domains/methods/list/index.md
