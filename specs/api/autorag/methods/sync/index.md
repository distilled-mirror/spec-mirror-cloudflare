---
title: "Sync"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Sync

Path: API Reference › Autorag

`PATCH /accounts/{account_id}/autorag/rags/{id}/sync`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/autorag/rags/{id}/sync`

Starts synchronization for an AutoRAG.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`autorag-config-sync.path.id`; string, required) — rag id
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-rag"`
- `account_id` (`autorag-config-sync.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/autorag/rags/$ID/sync \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the autorag sync status

#### Example

```json
{
  "result": {
    "job_id": "string"
  },
  "success": true
}
```

- `result` (`autorag-config-sync.response.200.result`; object, required)
  - `job_id` (`autorag-config-sync.response.200.result.job_id`; string, required)
- `success` (`autorag-config-sync.response.200.success`; boolean, required)

### 400

autorag_is_paused

#### Example

```json
{
  "errors": [
    {
      "code": 7032,
      "message": "autorag_is_paused"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-sync.response.400.errors`; array of object, required)
  - `code` (`autorag-config-sync.response.400.errors.code`; number, required)
    - example: `7032`
  - `message` (`autorag-config-sync.response.400.errors.message`; string, required)
    - example: `"autorag_is_paused"`
- `success` (`autorag-config-sync.response.400.success`; boolean, required)
  - one of `false`

### 404

autorag_not_found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "autorag_not_found"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-sync.response.404.errors`; array of object, required)
  - `code` (`autorag-config-sync.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`autorag-config-sync.response.404.errors.message`; string, required)
    - example: `"autorag_not_found"`
- `success` (`autorag-config-sync.response.404.success`; boolean, required)
  - one of `false`

### 429

sync_in_cooldown

#### Example

```json
{
  "errors": [
    {
      "code": 7020,
      "message": "sync_in_cooldown"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-sync.response.429.errors`; array of object, required)
  - `code` (`autorag-config-sync.response.429.errors.code`; number, required)
    - example: `7020`
  - `message` (`autorag-config-sync.response.429.errors.message`; string, required)
    - example: `"sync_in_cooldown"`
- `success` (`autorag-config-sync.response.429.success`; boolean, required)
  - one of `false`

### 503

unable_to_connect_to_autorag

#### Example

```json
{
  "errors": [
    {
      "code": 7017,
      "message": "unable_to_connect_to_autorag"
    }
  ],
  "success": false
}
```

- `errors` (`autorag-config-sync.response.503.errors`; array of object, required)
  - `code` (`autorag-config-sync.response.503.errors.code`; number, required)
    - example: `7017`
  - `message` (`autorag-config-sync.response.503.errors.message`; string, required)
    - example: `"unable_to_connect_to_autorag"`
- `success` (`autorag-config-sync.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/autorag/methods/sync/index.md
