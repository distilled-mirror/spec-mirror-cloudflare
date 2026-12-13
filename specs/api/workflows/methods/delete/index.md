---
title: "Deletes a Workflow"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Deletes a Workflow

Path: API Reference › Workflows

`DELETE /accounts/{account_id}/workflows/{workflow_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}`

Deletes a Workflow. This only deletes the Workflow and does not delete or modify any Worker associated to this Workflow or bounded to it.

Accepted token permissions (at least one required): `Workers Admin`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-delete-workflow.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-delete-workflow.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf workflows delete <workflow-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const workflow = await client.workflows.delete('x', { account_id: 'account_id' });

console.log(workflow.status);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
workflow = client.workflows.delete(
    workflow_name="x",
    account_id="account_id",
)
print(workflow.status)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workflows"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  workflow, err := client.Workflows.Delete(
    context.TODO(),
    "x",
    workflows.WorkflowDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", workflow.Status)
}

```

### Terraform

```terraform
resource "cloudflare_workflow" "example_workflow" {
  account_id = "account_id"
  workflow_name = "x"
  class_name = "x"
  script_name = "x"
  concurrency = {
    limit = 1
  }
  default_retention = {
    error_retention = "5 minutes"
    success_retention = "5 minutes"
  }
  jurisdiction = "eu"
  limits = {
    steps = 1
  }
  schedules = [{
    cron = "x"
  }]
}

# Import an existing cloudflare_workflow:
# terraform import cloudflare_workflow.example '<account_id>/<workflow_name>'
```

## Responses

### 200

Deletes a Workflow.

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
    "status": "ok",
    "success": true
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

- `errors` (`wor-delete-workflow.response.200.errors`; array of object, required)
  - `code` (`wor-delete-workflow.response.200.errors.code`; number, required)
  - `message` (`wor-delete-workflow.response.200.errors.message`; string, required)
- `messages` (`wor-delete-workflow.response.200.messages`; array of object, required)
  - `code` (`wor-delete-workflow.response.200.messages.code`; number, required)
  - `message` (`wor-delete-workflow.response.200.messages.message`; string, required)
- `result` (`wor-delete-workflow.response.200.result`; object, required)
  - `status` (`wor-delete-workflow.response.200.result.status`; string, required)
    - one of `"ok"`
  - `success` (`wor-delete-workflow.response.200.result.success`; boolean, required, nullable)
- `success` (`wor-delete-workflow.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-delete-workflow.response.200.result_info`; object, optional)
  - `count` (`wor-delete-workflow.response.200.result_info.count`; number, required)
  - `per_page` (`wor-delete-workflow.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-delete-workflow.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-delete-workflow.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-delete-workflow.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-delete-workflow.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-delete-workflow.response.400.errors`; array of object, required)
  - `code` (`wor-delete-workflow.response.400.errors.code`; number, required)
  - `message` (`wor-delete-workflow.response.400.errors.message`; string, required)
- `messages` (`wor-delete-workflow.response.400.messages`; array of string, required)
- `result` (`wor-delete-workflow.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-workflow.response.400.success`; boolean, required)
  - one of `false`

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

- `errors` (`wor-delete-workflow.response.404.errors`; array of object, required)
  - `code` (`wor-delete-workflow.response.404.errors.code`; number, required)
  - `message` (`wor-delete-workflow.response.404.errors.message`; string, required)
- `messages` (`wor-delete-workflow.response.404.messages`; array of string, required)
- `result` (`wor-delete-workflow.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-delete-workflow.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/methods/delete/index.md
