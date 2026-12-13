---
title: "Update a concurrency key"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a concurrency key

Path: API Reference › Workflows › Concurrency

`PATCH /accounts/{account_id}/workflows/concurrency/{key_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/concurrency/{key_id}`

Updates the limit of a concurrency key. Applies to instances that start after the change.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Individual Workers Editor`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `key_id` (`wor-update-concurrency-key.path.key_id`; string, required) — Identifier of the concurrency key.
  - format: `uuid`
- `account_id` (`wor-update-concurrency-key.path.account_id`; string, required)

## Request body

_Required._

- `limit` (`wor-update-concurrency-key.limit`; integer, required) — Maximum number of steps that may concurrently hold this key. On a grouped key this applies to each group value separately.
  - maximum: `9007199254740991` · minimum: `0`

## Example request

```json
{
  "limit": 0
}
```

## Code samples

### cf CLI

```cf
cf workflows concurrency edit <key-id> \
    --limit <limit>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/concurrency/$KEY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"limit":0}'
```

## Responses

### 200

The updated concurrency key.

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
    "created_on": "2019-08-24T14:15:22Z",
    "grouped": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "limit": 0,
    "name": "string"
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

- `errors` (`wor-update-concurrency-key.response.200.errors`; array of object, required)
  - `code` (`wor-update-concurrency-key.response.200.errors.code`; number, required)
  - `message` (`wor-update-concurrency-key.response.200.errors.message`; string, required)
- `messages` (`wor-update-concurrency-key.response.200.messages`; array of object, required)
  - `code` (`wor-update-concurrency-key.response.200.messages.code`; number, required)
  - `message` (`wor-update-concurrency-key.response.200.messages.message`; string, required)
- `result` (`wor-update-concurrency-key.response.200.result`; object, required)
  - `created_on` (`wor-update-concurrency-key.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `grouped` (`wor-update-concurrency-key.response.200.result.grouped`; boolean, required) — Whether the limit applies to each group value separately. A step names a grouped key as `{ key, group }`. Set on creation and never changes.
  - `id` (`wor-update-concurrency-key.response.200.result.id`; string, required) — Stable identifier of the concurrency key.
    - format: `uuid`
  - `limit` (`wor-update-concurrency-key.response.200.result.limit`; integer, required) — Maximum number of steps that may concurrently hold this key. On a grouped key this applies to each group value separately.
    - maximum: `9007199254740991` · minimum: `0`
  - `name` (`wor-update-concurrency-key.response.200.result.name`; string, required) — Unique (per account) name of the concurrency key. Referenced by workflow steps via step config.
    - maxLength: `255` · minLength: `1`
- `success` (`wor-update-concurrency-key.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-update-concurrency-key.response.200.result_info`; object, optional)
  - `count` (`wor-update-concurrency-key.response.200.result_info.count`; number, required)
  - `per_page` (`wor-update-concurrency-key.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-update-concurrency-key.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-update-concurrency-key.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-update-concurrency-key.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-update-concurrency-key.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-update-concurrency-key.response.400.errors`; array of object, required)
  - `code` (`wor-update-concurrency-key.response.400.errors.code`; number, required)
  - `message` (`wor-update-concurrency-key.response.400.errors.message`; string, required)
- `messages` (`wor-update-concurrency-key.response.400.messages`; array of string, required)
- `result` (`wor-update-concurrency-key.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-update-concurrency-key.response.400.success`; boolean, required)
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

- `errors` (`wor-update-concurrency-key.response.403.errors`; array of object, required)
  - `code` (`wor-update-concurrency-key.response.403.errors.code`; number, required)
  - `message` (`wor-update-concurrency-key.response.403.errors.message`; string, required)
- `messages` (`wor-update-concurrency-key.response.403.messages`; array of string, required)
- `result` (`wor-update-concurrency-key.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-update-concurrency-key.response.403.success`; boolean, required)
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

- `errors` (`wor-update-concurrency-key.response.404.errors`; array of object, required)
  - `code` (`wor-update-concurrency-key.response.404.errors.code`; number, required)
  - `message` (`wor-update-concurrency-key.response.404.errors.message`; string, required)
- `messages` (`wor-update-concurrency-key.response.404.messages`; array of string, required)
- `result` (`wor-update-concurrency-key.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-update-concurrency-key.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/concurrency/methods/edit/index.md
