---
title: "Batch terminate instances of a workflow"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch terminate instances of a workflow

Path: API Reference › Workflows › Instances › Batch

`POST /accounts/{account_id}/workflows/{workflow_name}/instances/batch/terminate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/batch/terminate`

Performs a batch termination of multiple workflow instances.

Accepted token permissions (at least one required): `Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-batch-terminate-workflow-instances.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-batch-terminate-workflow-instances.path.account_id`; string, required)

## Request body

_Required._

Type: `array<string>`

- maxLength: `100` · minLength: `1` · pattern: `^(-[0-9a-f]{64}|[a-zA-Z0-9_][a-zA-Z0-9-_]*)$`

## Example request

```json
[
  "string"
]
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/batch/terminate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '["<value>"]'
```

## Responses

### 200

Batch terminate instances of a workflow, via a async job. Body is a JSON list that contain the ids of the instances to terminate.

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
    "instancesTerminated": 0,
    "status": "ok"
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

- `errors` (`wor-batch-terminate-workflow-instances.response.200.errors`; array of object, required)
  - `code` (`wor-batch-terminate-workflow-instances.response.200.errors.code`; number, required)
  - `message` (`wor-batch-terminate-workflow-instances.response.200.errors.message`; string, required)
- `messages` (`wor-batch-terminate-workflow-instances.response.200.messages`; array of object, required)
  - `code` (`wor-batch-terminate-workflow-instances.response.200.messages.code`; number, required)
  - `message` (`wor-batch-terminate-workflow-instances.response.200.messages.message`; string, required)
- `result` (`wor-batch-terminate-workflow-instances.response.200.result`; object, required)
  - `instancesTerminated` (`wor-batch-terminate-workflow-instances.response.200.result.instancesTerminated`; number, required)
  - `status` (`wor-batch-terminate-workflow-instances.response.200.result.status`; string, required)
    - one of `"ok"`, `"already_running"`
- `success` (`wor-batch-terminate-workflow-instances.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-batch-terminate-workflow-instances.response.200.result_info`; object, optional)
  - `count` (`wor-batch-terminate-workflow-instances.response.200.result_info.count`; number, required)
  - `per_page` (`wor-batch-terminate-workflow-instances.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-batch-terminate-workflow-instances.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-batch-terminate-workflow-instances.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-batch-terminate-workflow-instances.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-batch-terminate-workflow-instances.response.200.result_info.total_pages`; number, optional)

### 400

Provided Workflow ID is not valid.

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

- `errors` (`wor-batch-terminate-workflow-instances.response.400.errors`; array of object, required)
  - `code` (`wor-batch-terminate-workflow-instances.response.400.errors.code`; number, required)
  - `message` (`wor-batch-terminate-workflow-instances.response.400.errors.message`; string, required)
- `messages` (`wor-batch-terminate-workflow-instances.response.400.messages`; array of string, required)
- `result` (`wor-batch-terminate-workflow-instances.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-batch-terminate-workflow-instances.response.400.success`; boolean, required)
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

- `errors` (`wor-batch-terminate-workflow-instances.response.404.errors`; array of object, required)
  - `code` (`wor-batch-terminate-workflow-instances.response.404.errors.code`; number, required)
  - `message` (`wor-batch-terminate-workflow-instances.response.404.errors.message`; string, required)
- `messages` (`wor-batch-terminate-workflow-instances.response.404.messages`; array of string, required)
- `result` (`wor-batch-terminate-workflow-instances.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-batch-terminate-workflow-instances.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/batch/methods/terminate/index.md
