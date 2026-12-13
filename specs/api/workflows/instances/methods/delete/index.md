---
title: "Delete a workflow instance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a workflow instance

Path: API Reference › Workflows › Instances

`DELETE /accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}`

Deletes a workflow instance and its stored state.

Accepted token permissions (at least one required): `Workers Admin`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-delete-workflow-instance.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `instance_id` (`wor-delete-workflow-instance.path.instance_id`; string, required) — Instance identifier. User-created instances match `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$` (max 100 characters); cron-triggered instances can use a longer, system-generated id derived from the cron expression.
  - maxLength: `271` · minLength: `1`
- `account_id` (`wor-delete-workflow-instance.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf workflows instances delete <instance-id> \
    --workflow-name <workflow-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/$INSTANCE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Instance deleted.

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
    "instanceId": "string",
    "timestamp": "2019-08-24T14:15:22Z"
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

- `errors` (`wor-delete-workflow-instance.response.200.errors`; array of object, required)
  - `code` (`wor-delete-workflow-instance.response.200.errors.code`; number, required)
  - `message` (`wor-delete-workflow-instance.response.200.errors.message`; string, required)
- `messages` (`wor-delete-workflow-instance.response.200.messages`; array of object, required)
  - `code` (`wor-delete-workflow-instance.response.200.messages.code`; number, required)
  - `message` (`wor-delete-workflow-instance.response.200.messages.message`; string, required)
- `result` (`wor-delete-workflow-instance.response.200.result`; object, required)
  - `instanceId` (`wor-delete-workflow-instance.response.200.result.instanceId`; string, required)
  - `timestamp` (`wor-delete-workflow-instance.response.200.result.timestamp`; string, required) — Accepts ISO 8601 with no timezone offsets and in UTC.
    - format: `date-time`
- `success` (`wor-delete-workflow-instance.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-delete-workflow-instance.response.200.result_info`; object, optional)
  - `count` (`wor-delete-workflow-instance.response.200.result_info.count`; number, required)
  - `per_page` (`wor-delete-workflow-instance.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-delete-workflow-instance.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-delete-workflow-instance.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-delete-workflow-instance.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-delete-workflow-instance.response.200.result_info.total_pages`; number, optional)

### 404

Workflow not found.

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

- `errors` (`wor-delete-workflow-instance.response.404.errors`; array of object, required)
  - `code` (`wor-delete-workflow-instance.response.404.errors.code`; number, required)
  - `message` (`wor-delete-workflow-instance.response.404.errors.message`; string, required)
- `messages` (`wor-delete-workflow-instance.response.404.messages`; array of string, required)
- `result` (`wor-delete-workflow-instance.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-workflow-instance.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/methods/delete/index.md
