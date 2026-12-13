---
title: "Get Workflow version dag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Workflow version dag

Path: API Reference › Workflows › Versions

`GET /accounts/{account_id}/workflows/{workflow_name}/versions/{version_id}/dag`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/versions/{version_id}/dag`

Retrieves the directed acyclic graph (DAG) representation of a workflow version.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-describe-workflow-versions-dag.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `version_id` (`wor-describe-workflow-versions-dag.path.version_id`; string, required)
  - format: `uuid`
- `account_id` (`wor-describe-workflow-versions-dag.path.account_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/versions/$VERSION_ID/dag \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get the parsed DAG for a specific workflow version.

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
    "class_name": "string",
    "created_on": "2019-08-24T14:15:22Z",
    "dag": {},
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "modified_on": "2019-08-24T14:15:22Z",
    "workflow_id": "03e70e31-d7a4-4401-a629-6a4b6096cdfe"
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

- `errors` (`wor-describe-workflow-versions-dag.response.200.errors`; array of object, required)
  - `code` (`wor-describe-workflow-versions-dag.response.200.errors.code`; number, required)
  - `message` (`wor-describe-workflow-versions-dag.response.200.errors.message`; string, required)
- `messages` (`wor-describe-workflow-versions-dag.response.200.messages`; array of object, required)
  - `code` (`wor-describe-workflow-versions-dag.response.200.messages.code`; number, required)
  - `message` (`wor-describe-workflow-versions-dag.response.200.messages.message`; string, required)
- `result` (`wor-describe-workflow-versions-dag.response.200.result`; object, required)
  - `class_name` (`wor-describe-workflow-versions-dag.response.200.result.class_name`; string, required)
  - `created_on` (`wor-describe-workflow-versions-dag.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `dag` (`wor-describe-workflow-versions-dag.response.200.result.dag`; object, required, nullable)
  - `id` (`wor-describe-workflow-versions-dag.response.200.result.id`; string, required)
    - format: `uuid`
  - `modified_on` (`wor-describe-workflow-versions-dag.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `workflow_id` (`wor-describe-workflow-versions-dag.response.200.result.workflow_id`; string, required)
    - format: `uuid`
- `success` (`wor-describe-workflow-versions-dag.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-describe-workflow-versions-dag.response.200.result_info`; object, optional)
  - `count` (`wor-describe-workflow-versions-dag.response.200.result_info.count`; number, required)
  - `per_page` (`wor-describe-workflow-versions-dag.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-describe-workflow-versions-dag.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-describe-workflow-versions-dag.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-describe-workflow-versions-dag.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-describe-workflow-versions-dag.response.200.result_info.total_pages`; number, optional)

### 404

Version not found.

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

- `errors` (`wor-describe-workflow-versions-dag.response.404.errors`; array of object, required)
  - `code` (`wor-describe-workflow-versions-dag.response.404.errors.code`; number, required)
  - `message` (`wor-describe-workflow-versions-dag.response.404.errors.message`; string, required)
- `messages` (`wor-describe-workflow-versions-dag.response.404.messages`; array of string, required)
- `result` (`wor-describe-workflow-versions-dag.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-describe-workflow-versions-dag.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/versions/methods/dag/index.md
