---
title: "List concurrency keys"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List concurrency keys

Path: API Reference › Workflows › Concurrency

`GET /accounts/{account_id}/workflows/concurrency`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/concurrency`

Lists the account-scoped concurrency keys.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`wor-list-concurrency-keys.path.account_id`; string, required)

## Query parameters

- `per_page` (`wor-list-concurrency-keys.query.per_page`; number, optional)
  - maximum: `100` · minimum: `1` · default: `10`
- `page` (`wor-list-concurrency-keys.query.page`; number, optional)
  - minimum: `1` · default: `1`

## Code samples

### cf CLI

```cf
cf workflows concurrency list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/concurrency \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of concurrency keys.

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
  "result": [
    {
      "created_on": "2019-08-24T14:15:22Z",
      "grouped": true,
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "limit": 0,
      "name": "string"
    }
  ],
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

- `errors` (`wor-list-concurrency-keys.response.200.errors`; array of object, required)
  - `code` (`wor-list-concurrency-keys.response.200.errors.code`; number, required)
  - `message` (`wor-list-concurrency-keys.response.200.errors.message`; string, required)
- `messages` (`wor-list-concurrency-keys.response.200.messages`; array of object, required)
  - `code` (`wor-list-concurrency-keys.response.200.messages.code`; number, required)
  - `message` (`wor-list-concurrency-keys.response.200.messages.message`; string, required)
- `result` (`wor-list-concurrency-keys.response.200.result`; array of object, required)
  - `created_on` (`wor-list-concurrency-keys.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `grouped` (`wor-list-concurrency-keys.response.200.result.grouped`; boolean, required) — Whether the limit applies to each group value separately. A step names a grouped key as `{ key, group }`. Set on creation and never changes.
  - `id` (`wor-list-concurrency-keys.response.200.result.id`; string, required) — Stable identifier of the concurrency key.
    - format: `uuid`
  - `limit` (`wor-list-concurrency-keys.response.200.result.limit`; integer, required) — Maximum number of steps that may concurrently hold this key. On a grouped key this applies to each group value separately.
    - maximum: `9007199254740991` · minimum: `0`
  - `name` (`wor-list-concurrency-keys.response.200.result.name`; string, required) — Unique (per account) name of the concurrency key. Referenced by workflow steps via step config.
    - maxLength: `255` · minLength: `1`
- `success` (`wor-list-concurrency-keys.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-list-concurrency-keys.response.200.result_info`; object, optional)
  - `count` (`wor-list-concurrency-keys.response.200.result_info.count`; number, required)
  - `per_page` (`wor-list-concurrency-keys.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-list-concurrency-keys.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-list-concurrency-keys.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-list-concurrency-keys.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-list-concurrency-keys.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-list-concurrency-keys.response.400.errors`; array of object, required)
  - `code` (`wor-list-concurrency-keys.response.400.errors.code`; number, required)
  - `message` (`wor-list-concurrency-keys.response.400.errors.message`; string, required)
- `messages` (`wor-list-concurrency-keys.response.400.messages`; array of string, required)
- `result` (`wor-list-concurrency-keys.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-list-concurrency-keys.response.400.success`; boolean, required)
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

- `errors` (`wor-list-concurrency-keys.response.403.errors`; array of object, required)
  - `code` (`wor-list-concurrency-keys.response.403.errors.code`; number, required)
  - `message` (`wor-list-concurrency-keys.response.403.errors.message`; string, required)
- `messages` (`wor-list-concurrency-keys.response.403.messages`; array of string, required)
- `result` (`wor-list-concurrency-keys.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-list-concurrency-keys.response.403.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/concurrency/methods/list/index.md
