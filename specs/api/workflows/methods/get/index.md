---
title: "Get Workflow details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Workflow details

Path: API Reference › Workflows

`GET /accounts/{account_id}/workflows/{workflow_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}`

Retrieves configuration and metadata for a specific workflow.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-get-workflow-details.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-get-workflow-details.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf workflows get <workflow-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const workflow = await client.workflows.get('x', { account_id: 'account_id' });

console.log(workflow.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
workflow = client.workflows.get(
    workflow_name="x",
    account_id="account_id",
)
print(workflow.id)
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
  workflow, err := client.Workflows.Get(
    context.TODO(),
    "x",
    workflows.WorkflowGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", workflow.ID)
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

data "cloudflare_workflow" "example_workflow" {
  account_id = "account_id"
  workflow_name = "x"
}
```

## Responses

### 200

Get Workflow details.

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
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "instances": {
      "property1": 0,
      "property2": 0
    },
    "jurisdiction": "eu",
    "modified_on": "2019-08-24T14:15:22Z",
    "name": "string",
    "schedules": [
      {
        "cron": "string",
        "next_instance": "string"
      }
    ],
    "script_deleted": true,
    "script_name": "string",
    "triggered_on": "2019-08-24T14:15:22Z"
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

- `errors` (`wor-get-workflow-details.response.200.errors`; array of object, required)
  - `code` (`wor-get-workflow-details.response.200.errors.code`; number, required)
  - `message` (`wor-get-workflow-details.response.200.errors.message`; string, required)
- `messages` (`wor-get-workflow-details.response.200.messages`; array of object, required)
  - `code` (`wor-get-workflow-details.response.200.messages.code`; number, required)
  - `message` (`wor-get-workflow-details.response.200.messages.message`; string, required)
- `result` (`wor-get-workflow-details.response.200.result`; object, required)
  - `class_name` (`wor-get-workflow-details.response.200.result.class_name`; string, required)
  - `created_on` (`wor-get-workflow-details.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `id` (`wor-get-workflow-details.response.200.result.id`; string, required)
    - format: `uuid`
  - `instances` (`wor-get-workflow-details.response.200.result.instances`; map of number, required)
  - `modified_on` (`wor-get-workflow-details.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `name` (`wor-get-workflow-details.response.200.result.name`; string, required)
    - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
  - `script_name` (`wor-get-workflow-details.response.200.result.script_name`; string, required)
  - `triggered_on` (`wor-get-workflow-details.response.200.result.triggered_on`; string, required, nullable)
    - format: `date-time`
  - `jurisdiction` (`wor-get-workflow-details.response.200.result.jurisdiction`; string, optional, nullable) — Jurisdiction where instances of this workflow run and store data. Set when the workflow is created and cannot be changed.
    - one of `"eu"`, `"fedramp"`, `"us"`
  - `schedules` (`wor-get-workflow-details.response.200.result.schedules`; array of object, optional)
    - `cron` (`wor-get-workflow-details.response.200.result.schedules.cron`; string, required)
    - `next_instance` (`wor-get-workflow-details.response.200.result.schedules.next_instance`; string, required)
  - `script_deleted` (`wor-get-workflow-details.response.200.result.script_deleted`; boolean, optional) — Whether the bound Worker was deleted, leaving this Workflow inactive.
- `success` (`wor-get-workflow-details.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-get-workflow-details.response.200.result_info`; object, optional)
  - `count` (`wor-get-workflow-details.response.200.result_info.count`; number, required)
  - `per_page` (`wor-get-workflow-details.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-get-workflow-details.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-get-workflow-details.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-get-workflow-details.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-get-workflow-details.response.200.result_info.total_pages`; number, optional)

### 400

Workflow has no deployed versions.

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

- `errors` (`wor-get-workflow-details.response.400.errors`; array of object, required)
  - `code` (`wor-get-workflow-details.response.400.errors.code`; number, required)
  - `message` (`wor-get-workflow-details.response.400.errors.message`; string, required)
- `messages` (`wor-get-workflow-details.response.400.messages`; array of string, required)
- `result` (`wor-get-workflow-details.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-workflow-details.response.400.success`; boolean, required)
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

- `errors` (`wor-get-workflow-details.response.404.errors`; array of object, required)
  - `code` (`wor-get-workflow-details.response.404.errors.code`; number, required)
  - `message` (`wor-get-workflow-details.response.404.errors.message`; string, required)
- `messages` (`wor-get-workflow-details.response.404.messages`; array of string, required)
- `result` (`wor-get-workflow-details.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-workflow-details.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/methods/get/index.md
