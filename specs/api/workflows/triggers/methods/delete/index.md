---
title: "Delete script triggers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete script triggers

Path: API Reference › Workflows › Triggers

`DELETE /accounts/{account_id}/triggers/{script_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/triggers/{script_name}`

Deletes all event trigger declarations owned by a Worker script.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `script_name` (`wor-delete-script-triggers.path.script_name`; string, required)
  - maxLength: `255` · minLength: `1`
- `account_id` (`wor-delete-script-triggers.path.account_id`; string, required)

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/triggers/$SCRIPT_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Number of deleted trigger declarations.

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
    "deleted": 9007199254740991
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

- `errors` (`wor-delete-script-triggers.response.200.errors`; array of object, required)
  - `code` (`wor-delete-script-triggers.response.200.errors.code`; number, required)
  - `message` (`wor-delete-script-triggers.response.200.errors.message`; string, required)
- `messages` (`wor-delete-script-triggers.response.200.messages`; array of object, required)
  - `code` (`wor-delete-script-triggers.response.200.messages.code`; number, required)
  - `message` (`wor-delete-script-triggers.response.200.messages.message`; string, required)
- `result` (`wor-delete-script-triggers.response.200.result`; object, required)
  - `deleted` (`wor-delete-script-triggers.response.200.result.deleted`; integer, required)
    - maximum: `9007199254740991` · minimum: `0`
- `success` (`wor-delete-script-triggers.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-delete-script-triggers.response.200.result_info`; object, optional)
  - `count` (`wor-delete-script-triggers.response.200.result_info.count`; number, required)
  - `per_page` (`wor-delete-script-triggers.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-delete-script-triggers.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-delete-script-triggers.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-delete-script-triggers.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-delete-script-triggers.response.200.result_info.total_pages`; number, optional)

### 400

Invalid trigger configuration.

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

- `errors` (`wor-delete-script-triggers.response.400.errors`; array of object, required)
  - `code` (`wor-delete-script-triggers.response.400.errors.code`; number, required)
  - `message` (`wor-delete-script-triggers.response.400.errors.message`; string, required)
- `messages` (`wor-delete-script-triggers.response.400.messages`; array of string, required)
- `result` (`wor-delete-script-triggers.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-script-triggers.response.400.success`; boolean, required)
  - one of `false`

### 404

Target workflow not found.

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

- `errors` (`wor-delete-script-triggers.response.404.errors`; array of object, required)
  - `code` (`wor-delete-script-triggers.response.404.errors.code`; number, required)
  - `message` (`wor-delete-script-triggers.response.404.errors.message`; string, required)
- `messages` (`wor-delete-script-triggers.response.404.messages`; array of string, required)
- `result` (`wor-delete-script-triggers.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-script-triggers.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/triggers/methods/delete/index.md
