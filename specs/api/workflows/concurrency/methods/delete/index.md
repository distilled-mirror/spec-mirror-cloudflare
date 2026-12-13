---
title: "Delete a concurrency key"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a concurrency key

Path: API Reference › Workflows › Concurrency

`DELETE /accounts/{account_id}/workflows/concurrency/{key_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/concurrency/{key_id}`

Deletes a concurrency key. Fails while any workflow’s latest version references the key. The key disappears immediately, but steps already holding it keep their slots until they finish and still count against a key re-created with the same name.

Accepted token permissions (at least one required): `Workers Admin`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `key_id` (`wor-delete-concurrency-key.path.key_id`; string, required) — Identifier of the concurrency key.
  - format: `uuid`
- `account_id` (`wor-delete-concurrency-key.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf workflows concurrency delete <key-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/concurrency/$KEY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Concurrency key deleted.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "status": "ok",
    "success": true
  },
  "result_info": {
    "count": 0,
    "cursor": "string",
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `errors` (`wor-delete-concurrency-key.response.200.errors`; array of object, required)
  - `code` (`wor-delete-concurrency-key.response.200.errors.code`; number, required)
  - `message` (`wor-delete-concurrency-key.response.200.errors.message`; string, required)
- `messages` (`wor-delete-concurrency-key.response.200.messages`; array of object, required)
  - `code` (`wor-delete-concurrency-key.response.200.messages.code`; number, required)
  - `message` (`wor-delete-concurrency-key.response.200.messages.message`; string, required)
- `result` (`wor-delete-concurrency-key.response.200.result`; object, required)
  - `status` (`wor-delete-concurrency-key.response.200.result.status`; string, required)
    - one of `"ok"`
  - `success` (`wor-delete-concurrency-key.response.200.result.success`; boolean, required, nullable)
- `success` (`wor-delete-concurrency-key.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-delete-concurrency-key.response.200.result_info`; object, optional)
  - `count` (`wor-delete-concurrency-key.response.200.result_info.count`; number, required)
  - `per_page` (`wor-delete-concurrency-key.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-delete-concurrency-key.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-delete-concurrency-key.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-delete-concurrency-key.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-delete-concurrency-key.response.200.result_info.total_pages`; number, optional)

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`wor-delete-concurrency-key.response.400.errors`; array of object, required)
  - `code` (`wor-delete-concurrency-key.response.400.errors.code`; number, required)
  - `message` (`wor-delete-concurrency-key.response.400.errors.message`; string, required)
- `messages` (`wor-delete-concurrency-key.response.400.messages`; array of string, required)
- `result` (`wor-delete-concurrency-key.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-concurrency-key.response.400.success`; boolean, required)
  - one of `false`

### 403

Concurrency keys are not enabled for this account.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`wor-delete-concurrency-key.response.403.errors`; array of object, required)
  - `code` (`wor-delete-concurrency-key.response.403.errors.code`; number, required)
  - `message` (`wor-delete-concurrency-key.response.403.errors.message`; string, required)
- `messages` (`wor-delete-concurrency-key.response.403.messages`; array of string, required)
- `result` (`wor-delete-concurrency-key.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-concurrency-key.response.403.success`; boolean, required)
  - one of `false`

### 404

Concurrency key not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`wor-delete-concurrency-key.response.404.errors`; array of object, required)
  - `code` (`wor-delete-concurrency-key.response.404.errors.code`; number, required)
  - `message` (`wor-delete-concurrency-key.response.404.errors.message`; string, required)
- `messages` (`wor-delete-concurrency-key.response.404.messages`; array of string, required)
- `result` (`wor-delete-concurrency-key.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-concurrency-key.response.404.success`; boolean, required)
  - one of `false`

### 409

Concurrency key is referenced by deployed workflow versions.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`wor-delete-concurrency-key.response.409.errors`; array of object, required)
  - `code` (`wor-delete-concurrency-key.response.409.errors.code`; number, required)
  - `message` (`wor-delete-concurrency-key.response.409.errors.message`; string, required)
- `messages` (`wor-delete-concurrency-key.response.409.messages`; array of string, required)
- `result` (`wor-delete-concurrency-key.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-concurrency-key.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/concurrency/methods/delete/index.md
