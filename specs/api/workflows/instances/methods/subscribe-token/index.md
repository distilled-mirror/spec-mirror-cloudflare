---
title: "Create a workflow instance event subscription token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a workflow instance event subscription token

Path: API Reference › Workflows › Instances

`GET /accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}/subscribe/token`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}/subscribe/token`

Creates a short-lived token for connecting to the workflow instance event WebSocket.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-create-workflow-instance-subscription-token.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `instance_id` (`wor-create-workflow-instance-subscription-token.path.instance_id`; string, required) — Instance identifier. User-created instances match `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$` (max 100 characters); cron-triggered instances can use a longer, system-generated id derived from the cron expression.
  - maxLength: `271` · minLength: `1`
- `account_id` (`wor-create-workflow-instance-subscription-token.path.account_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/$INSTANCE_ID/subscribe/token \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

A five-minute subscription token.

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
    "token": "string",
    "websocketUrl": "string"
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

- `errors` (`wor-create-workflow-instance-subscription-token.response.200.errors`; array of object, required)
  - `code` (`wor-create-workflow-instance-subscription-token.response.200.errors.code`; number, required)
  - `message` (`wor-create-workflow-instance-subscription-token.response.200.errors.message`; string, required)
- `messages` (`wor-create-workflow-instance-subscription-token.response.200.messages`; array of object, required)
  - `code` (`wor-create-workflow-instance-subscription-token.response.200.messages.code`; number, required)
  - `message` (`wor-create-workflow-instance-subscription-token.response.200.messages.message`; string, required)
- `result` (`wor-create-workflow-instance-subscription-token.response.200.result`; object, required)
  - `token` (`wor-create-workflow-instance-subscription-token.response.200.result.token`; string, required)
  - `websocketUrl` (`wor-create-workflow-instance-subscription-token.response.200.result.websocketUrl`; string, required)
- `success` (`wor-create-workflow-instance-subscription-token.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-create-workflow-instance-subscription-token.response.200.result_info`; object, optional)
  - `count` (`wor-create-workflow-instance-subscription-token.response.200.result_info.count`; number, required)
  - `per_page` (`wor-create-workflow-instance-subscription-token.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-create-workflow-instance-subscription-token.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-create-workflow-instance-subscription-token.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-create-workflow-instance-subscription-token.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-create-workflow-instance-subscription-token.response.200.result_info.total_pages`; number, optional)

### 400

Workflow event subscriptions require control plane v2.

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

- `errors` (`wor-create-workflow-instance-subscription-token.response.400.errors`; array of object, required)
  - `code` (`wor-create-workflow-instance-subscription-token.response.400.errors.code`; number, required)
  - `message` (`wor-create-workflow-instance-subscription-token.response.400.errors.message`; string, required)
- `messages` (`wor-create-workflow-instance-subscription-token.response.400.messages`; array of string, required)
- `result` (`wor-create-workflow-instance-subscription-token.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-create-workflow-instance-subscription-token.response.400.success`; boolean, required)
  - one of `false`

### 404

Instance not found.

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

- `errors` (`wor-create-workflow-instance-subscription-token.response.404.errors`; array of object, required)
  - `code` (`wor-create-workflow-instance-subscription-token.response.404.errors.code`; number, required)
  - `message` (`wor-create-workflow-instance-subscription-token.response.404.errors.message`; string, required)
- `messages` (`wor-create-workflow-instance-subscription-token.response.404.messages`; array of string, required)
- `result` (`wor-create-workflow-instance-subscription-token.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-create-workflow-instance-subscription-token.response.404.success`; boolean, required)
  - one of `false`

### 429

Too many lookups for instances that do not exist. Retry after the number of seconds in the Retry-After header.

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

- `errors` (`wor-create-workflow-instance-subscription-token.response.429.errors`; array of object, required)
  - `code` (`wor-create-workflow-instance-subscription-token.response.429.errors.code`; number, required)
  - `message` (`wor-create-workflow-instance-subscription-token.response.429.errors.message`; string, required)
- `messages` (`wor-create-workflow-instance-subscription-token.response.429.messages`; array of string, required)
- `result` (`wor-create-workflow-instance-subscription-token.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-create-workflow-instance-subscription-token.response.429.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/methods/subscribe-token/index.md
