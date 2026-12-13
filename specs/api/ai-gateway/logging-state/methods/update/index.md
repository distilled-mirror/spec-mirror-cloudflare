---
title: "Migrate AI Gateway logging to Workers Observability"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Migrate AI Gateway logging to Workers Observability

Path: API Reference › AI Gateway › Logging State

`PATCH /accounts/{account_id}/ai-gateway/logging-state`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/logging-state`

Irreversibly migrates an eligible account to Workers Observability logging.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-patch-logging-state.path.account_id`; string, required)

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/logging-state \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the migrated account logging state

#### Example

```json
{
  "result": {
    "migrated_at": 0,
    "migration_available": true,
    "platform": "legacy"
  },
  "success": true
}
```

- `result` (`aig-config-patch-logging-state.response.200.result`; object, required)
  - `migrated_at` (`aig-config-patch-logging-state.response.200.result.migrated_at`; integer, required, nullable)
    - minimum: `0`
  - `migration_available` (`aig-config-patch-logging-state.response.200.result.migration_available`; boolean, required)
  - `platform` (`aig-config-patch-logging-state.response.200.result.platform`; string, required)
    - one of `"legacy"`, `"workers_observability"`
- `success` (`aig-config-patch-logging-state.response.200.success`; boolean, required)

### 409

Migration is not available for this account

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`aig-config-patch-logging-state.response.409.errors`; array of object, required)
  - `code` (`aig-config-patch-logging-state.response.409.errors.code`; number, required)
  - `message` (`aig-config-patch-logging-state.response.409.errors.message`; string, required)
- `result` (`aig-config-patch-logging-state.response.409.result`; object, required)
- `success` (`aig-config-patch-logging-state.response.409.success`; boolean, required)

### 503

Logging state is temporarily unavailable

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`aig-config-patch-logging-state.response.503.errors`; array of object, required)
  - `code` (`aig-config-patch-logging-state.response.503.errors.code`; number, required)
  - `message` (`aig-config-patch-logging-state.response.503.errors.message`; string, required)
- `result` (`aig-config-patch-logging-state.response.503.result`; object, required)
- `success` (`aig-config-patch-logging-state.response.503.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/logging-state/methods/update/index.md
