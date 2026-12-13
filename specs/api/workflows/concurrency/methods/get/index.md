---
title: "Get concurrency key details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get concurrency key details

Path: API Reference › Workflows › Concurrency

`GET /accounts/{account_id}/workflows/concurrency/{key_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/concurrency/{key_id}`

Retrieves a concurrency key and the workflows whose latest version references it.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `key_id` (`wor-get-concurrency-key.path.key_id`; string, required) — Identifier of the concurrency key.
  - format: `uuid`
- `account_id` (`wor-get-concurrency-key.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf workflows concurrency get <key-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/concurrency/$KEY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Concurrency key details.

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
    "name": "string",
    "referencing_workflows": [
      {
        "version_id": "9e94c502-ca41-4342-a7f7-af96b444512c",
        "workflow_name": "string"
      }
    ]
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

- `errors` (`wor-get-concurrency-key.response.200.errors`; array of object, required)
  - `code` (`wor-get-concurrency-key.response.200.errors.code`; number, required)
  - `message` (`wor-get-concurrency-key.response.200.errors.message`; string, required)
- `messages` (`wor-get-concurrency-key.response.200.messages`; array of object, required)
  - `code` (`wor-get-concurrency-key.response.200.messages.code`; number, required)
  - `message` (`wor-get-concurrency-key.response.200.messages.message`; string, required)
- `result` (`wor-get-concurrency-key.response.200.result`; object, required)
  - `created_on` (`wor-get-concurrency-key.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `grouped` (`wor-get-concurrency-key.response.200.result.grouped`; boolean, required) — Whether the limit applies to each group value separately. A step names a grouped key as `{ key, group }`. Set on creation and never changes.
  - `id` (`wor-get-concurrency-key.response.200.result.id`; string, required) — Stable identifier of the concurrency key.
    - format: `uuid`
  - `limit` (`wor-get-concurrency-key.response.200.result.limit`; integer, required) — Maximum number of steps that may concurrently hold this key. On a grouped key this applies to each group value separately.
    - maximum: `9007199254740991` · minimum: `0`
  - `name` (`wor-get-concurrency-key.response.200.result.name`; string, required) — Unique (per account) name of the concurrency key. Referenced by workflow steps via step config.
    - maxLength: `255` · minLength: `1`
  - `referencing_workflows` (`wor-get-concurrency-key.response.200.result.referencing_workflows`; array of object, required) — Workflows whose latest deployed version references this key. Blocks deletion while non-empty.
    - `version_id` (`wor-get-concurrency-key.response.200.result.referencing_workflows.version_id`; string, required)
      - format: `uuid`
    - `workflow_name` (`wor-get-concurrency-key.response.200.result.referencing_workflows.workflow_name`; string, required)
- `success` (`wor-get-concurrency-key.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-get-concurrency-key.response.200.result_info`; object, optional)
  - `count` (`wor-get-concurrency-key.response.200.result_info.count`; number, required)
  - `per_page` (`wor-get-concurrency-key.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-get-concurrency-key.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-get-concurrency-key.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-get-concurrency-key.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-get-concurrency-key.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-get-concurrency-key.response.400.errors`; array of object, required)
  - `code` (`wor-get-concurrency-key.response.400.errors.code`; number, required)
  - `message` (`wor-get-concurrency-key.response.400.errors.message`; string, required)
- `messages` (`wor-get-concurrency-key.response.400.messages`; array of string, required)
- `result` (`wor-get-concurrency-key.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-concurrency-key.response.400.success`; boolean, required)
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

- `errors` (`wor-get-concurrency-key.response.403.errors`; array of object, required)
  - `code` (`wor-get-concurrency-key.response.403.errors.code`; number, required)
  - `message` (`wor-get-concurrency-key.response.403.errors.message`; string, required)
- `messages` (`wor-get-concurrency-key.response.403.messages`; array of string, required)
- `result` (`wor-get-concurrency-key.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-concurrency-key.response.403.success`; boolean, required)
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

- `errors` (`wor-get-concurrency-key.response.404.errors`; array of object, required)
  - `code` (`wor-get-concurrency-key.response.404.errors.code`; number, required)
  - `message` (`wor-get-concurrency-key.response.404.errors.message`; string, required)
- `messages` (`wor-get-concurrency-key.response.404.messages`; array of string, required)
- `result` (`wor-get-concurrency-key.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-concurrency-key.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/concurrency/methods/get/index.md
