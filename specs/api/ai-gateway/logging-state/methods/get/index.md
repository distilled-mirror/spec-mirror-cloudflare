---
title: "Get AI Gateway logging state"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get AI Gateway logging state

Path: API Reference › AI Gateway › Logging State

`GET /accounts/{account_id}/ai-gateway/logging-state`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/logging-state`

Returns the canonical logging platform and migration availability for an account.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-get-logging-state.path.account_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/logging-state \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the account logging state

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

- `result` (`aig-config-get-logging-state.response.200.result`; object, required)
  - `migrated_at` (`aig-config-get-logging-state.response.200.result.migrated_at`; integer, required, nullable)
    - minimum: `0`
  - `migration_available` (`aig-config-get-logging-state.response.200.result.migration_available`; boolean, required)
  - `platform` (`aig-config-get-logging-state.response.200.result.platform`; string, required)
    - one of `"legacy"`, `"workers_observability"`
- `success` (`aig-config-get-logging-state.response.200.success`; boolean, required)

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

- `errors` (`aig-config-get-logging-state.response.400.errors`; array of object, required)
  - `message` (`aig-config-get-logging-state.response.400.errors.message`; string, required)
- `result` (`aig-config-get-logging-state.response.400.result`; object, required)
- `success` (`aig-config-get-logging-state.response.400.success`; boolean, required)
  - example: `false`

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

- `errors` (`aig-config-get-logging-state.response.503.errors`; array of object, required)
  - `code` (`aig-config-get-logging-state.response.503.errors.code`; number, required)
  - `message` (`aig-config-get-logging-state.response.503.errors.message`; string, required)
- `result` (`aig-config-get-logging-state.response.503.result`; object, required)
- `success` (`aig-config-get-logging-state.response.503.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/logging-state/methods/get/index.md
