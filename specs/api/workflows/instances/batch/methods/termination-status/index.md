---
title: "Get status of the job responsible for terminate all instances of a workflow"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get status of the job responsible for terminate all instances of a workflow

Path: API Reference › Workflows › Instances › Batch

`GET /accounts/{account_id}/workflows/{workflow_name}/instances/terminate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/terminate`

Gets the status of a bulk workflow instance termination job.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-status-terminate-workflow-instances.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-status-terminate-workflow-instances.path.account_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/terminate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get status of the job responsible for terminate all instances of a workflow.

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
    "status": "running"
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

- `errors` (`wor-status-terminate-workflow-instances.response.200.errors`; array of object, required)
  - `code` (`wor-status-terminate-workflow-instances.response.200.errors.code`; number, required)
  - `message` (`wor-status-terminate-workflow-instances.response.200.errors.message`; string, required)
- `messages` (`wor-status-terminate-workflow-instances.response.200.messages`; array of object, required)
  - `code` (`wor-status-terminate-workflow-instances.response.200.messages.code`; number, required)
  - `message` (`wor-status-terminate-workflow-instances.response.200.messages.message`; string, required)
- `result` (`wor-status-terminate-workflow-instances.response.200.result`; object, required)
  - `status` (`wor-status-terminate-workflow-instances.response.200.result.status`; string, required)
    - one of `"running"`, `"not_running"`
- `success` (`wor-status-terminate-workflow-instances.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-status-terminate-workflow-instances.response.200.result_info`; object, optional)
  - `count` (`wor-status-terminate-workflow-instances.response.200.result_info.count`; number, required)
  - `per_page` (`wor-status-terminate-workflow-instances.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-status-terminate-workflow-instances.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-status-terminate-workflow-instances.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-status-terminate-workflow-instances.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-status-terminate-workflow-instances.response.200.result_info.total_pages`; number, optional)

### 400

Input Validation Error.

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

- `errors` (`wor-status-terminate-workflow-instances.response.400.errors`; array of object, required)
  - `code` (`wor-status-terminate-workflow-instances.response.400.errors.code`; number, required)
  - `message` (`wor-status-terminate-workflow-instances.response.400.errors.message`; string, required)
- `messages` (`wor-status-terminate-workflow-instances.response.400.messages`; array of string, required)
- `result` (`wor-status-terminate-workflow-instances.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-status-terminate-workflow-instances.response.400.success`; boolean, required)
  - one of `false`

### 404

Workflow Name not found.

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

- `errors` (`wor-status-terminate-workflow-instances.response.404.errors`; array of object, required)
  - `code` (`wor-status-terminate-workflow-instances.response.404.errors.code`; number, required)
  - `message` (`wor-status-terminate-workflow-instances.response.404.errors.message`; string, required)
- `messages` (`wor-status-terminate-workflow-instances.response.404.messages`; array of string, required)
- `result` (`wor-status-terminate-workflow-instances.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-status-terminate-workflow-instances.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/batch/methods/termination-status/index.md
