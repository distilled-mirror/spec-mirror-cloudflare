---
title: "Get script triggers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get script triggers

Path: API Reference › Workflows › Triggers

`GET /accounts/{account_id}/triggers/{script_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/triggers/{script_name}`

Returns the event trigger declarations owned by a Worker script.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `script_name` (`wor-get-script-triggers.path.script_name`; string, required)
  - maxLength: `255` · minLength: `1`
- `account_id` (`wor-get-script-triggers.path.account_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/triggers/$SCRIPT_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Script trigger declarations.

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
    "script_name": "string",
    "triggers": [
      {
        "filter": {},
        "targets": [
          {
            "script_name": "string",
            "type": "workflow",
            "workflow_name": "string"
          }
        ],
        "type": "string"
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

- `errors` (`wor-get-script-triggers.response.200.errors`; array of object, required)
  - `code` (`wor-get-script-triggers.response.200.errors.code`; number, required)
  - `message` (`wor-get-script-triggers.response.200.errors.message`; string, required)
- `messages` (`wor-get-script-triggers.response.200.messages`; array of object, required)
  - `code` (`wor-get-script-triggers.response.200.messages.code`; number, required)
  - `message` (`wor-get-script-triggers.response.200.messages.message`; string, required)
- `result` (`wor-get-script-triggers.response.200.result`; object, required)
  - `script_name` (`wor-get-script-triggers.response.200.result.script_name`; string, required)
  - `triggers` (`wor-get-script-triggers.response.200.result.triggers`; array of object, required)
    - `targets` (`wor-get-script-triggers.response.200.result.triggers.targets`; array of object, required)
      - `script_name` (`wor-get-script-triggers.response.200.result.triggers.targets.script_name`; string, required)
        - maxLength: `255` · minLength: `1`
      - `type` (`wor-get-script-triggers.response.200.result.triggers.targets.type`; string, required)
        - one of `"workflow"`
      - `workflow_name` (`wor-get-script-triggers.response.200.result.triggers.targets.workflow_name`; string, required)
        - maxLength: `255` · minLength: `1`
    - `type` (`wor-get-script-triggers.response.200.result.triggers.type`; string, required)
      - minLength: `1`
    - `filter` (`wor-get-script-triggers.response.200.result.triggers.filter`; map of any of, optional)
      - default: `{}`
- `success` (`wor-get-script-triggers.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-get-script-triggers.response.200.result_info`; object, optional)
  - `count` (`wor-get-script-triggers.response.200.result_info.count`; number, required)
  - `per_page` (`wor-get-script-triggers.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-get-script-triggers.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-get-script-triggers.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-get-script-triggers.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-get-script-triggers.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-get-script-triggers.response.400.errors`; array of object, required)
  - `code` (`wor-get-script-triggers.response.400.errors.code`; number, required)
  - `message` (`wor-get-script-triggers.response.400.errors.message`; string, required)
- `messages` (`wor-get-script-triggers.response.400.messages`; array of string, required)
- `result` (`wor-get-script-triggers.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-script-triggers.response.400.success`; boolean, required)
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

- `errors` (`wor-get-script-triggers.response.404.errors`; array of object, required)
  - `code` (`wor-get-script-triggers.response.404.errors.code`; number, required)
  - `message` (`wor-get-script-triggers.response.404.errors.message`; string, required)
- `messages` (`wor-get-script-triggers.response.404.messages`; array of string, required)
- `result` (`wor-get-script-triggers.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-script-triggers.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/triggers/methods/get/index.md
