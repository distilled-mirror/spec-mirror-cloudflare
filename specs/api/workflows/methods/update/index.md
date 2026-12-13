---
title: "Create/modify Workflow"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create/modify Workflow

Path: API Reference › Workflows

`PUT /accounts/{account_id}/workflows/{workflow_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}`

Creates a new workflow or updates an existing workflow definition.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Individual Workers Editor`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-create-or-modify-workflow.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-create-or-modify-workflow.path.account_id`; string, required)

## Request body

_Required._

- `class_name` (`wor-create-or-modify-workflow.class_name`; string, required)
  - maxLength: `255` · minLength: `1`
- `script_name` (`wor-create-or-modify-workflow.script_name`; string, required)
  - maxLength: `255` · minLength: `1`
- `concurrency` (`wor-create-or-modify-workflow.concurrency`; object, optional)
  - `limit` (`wor-create-or-modify-workflow.concurrency.limit`; integer, optional) — Maximum number of instances of this workflow that can run concurrently. Additional instances are queued and started as running instances complete. Must not exceed the account concurrency limit.
    - maximum: `9007199254740991` · minimum: `1`
- `default_retention` (`wor-create-or-modify-workflow.default_retention`; object, optional) — Default retention applied to instances of this version when they do not set their own retention.
  - `error_retention` (`wor-create-or-modify-workflow.default_retention.error_retention`; any of, optional) — Specifies the duration in milliseconds or as a string like '5 minutes'.
    - any of the following:
      - `integer` — Specifies the duration in milliseconds.
      - `string`
  - `success_retention` (`wor-create-or-modify-workflow.default_retention.success_retention`; any of, optional) — Specifies the duration in milliseconds or as a string like '5 minutes'.
    - any of the following:
      - `integer` — Specifies the duration in milliseconds.
      - `string`
- `jurisdiction` (`wor-create-or-modify-workflow.jurisdiction`; string, optional) — Jurisdiction where instances of this workflow run and store data. Can only be set when the workflow is created and cannot be changed afterwards; omit it to keep the existing jurisdiction.
  - one of `"eu"`, `"fedramp"`, `"us"`
- `limits` (`wor-create-or-modify-workflow.limits`; object, optional)
  - `steps` (`wor-create-or-modify-workflow.limits.steps`; integer, optional)
    - maximum: `9007199254740991` · minimum: `1`
- `schedules` (`wor-create-or-modify-workflow.schedules`; array of object, optional)
  - `cron` (`wor-create-or-modify-workflow.schedules.cron`; string, required)
    - maxLength: `256` · minLength: `1`

## Example request

```json
{
  "class_name": "string",
  "concurrency": {
    "limit": 1
  },
  "default_retention": {
    "error_retention": 0,
    "success_retention": 0
  },
  "jurisdiction": "eu",
  "limits": {
    "steps": 1
  },
  "schedules": [
    {
      "cron": "string"
    }
  ],
  "script_name": "string"
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"class_name":"<class_name>","script_name":"<script_name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const workflow = await client.workflows.update('x', {
  account_id: 'account_id',
  class_name: 'x',
  script_name: 'x',
});

console.log(workflow.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
workflow = client.workflows.update(
    workflow_name="x",
    account_id="account_id",
    class_name="x",
    script_name="x",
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
  workflow, err := client.Workflows.Update(
    context.TODO(),
    "x",
    workflows.WorkflowUpdateParams{
      AccountID: cloudflare.F("account_id"),
      ClassName: cloudflare.F("x"),
      ScriptName: cloudflare.F("x"),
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
```

## Responses

### 200

Create/modify a Workflow based on a deployed script with an existing `WorkflowEntrypoint` class. Must be done after deploying the corresponding script.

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
    "is_deleted": 0,
    "jurisdiction": "eu",
    "modified_on": "2019-08-24T14:15:22Z",
    "name": "string",
    "script_name": "string",
    "terminator_running": 0,
    "triggered_on": "2019-08-24T14:15:22Z",
    "version_id": "9e94c502-ca41-4342-a7f7-af96b444512c"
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

- `errors` (`wor-create-or-modify-workflow.response.200.errors`; array of object, required)
  - `code` (`wor-create-or-modify-workflow.response.200.errors.code`; number, required)
  - `message` (`wor-create-or-modify-workflow.response.200.errors.message`; string, required)
- `messages` (`wor-create-or-modify-workflow.response.200.messages`; array of object, required)
  - `code` (`wor-create-or-modify-workflow.response.200.messages.code`; number, required)
  - `message` (`wor-create-or-modify-workflow.response.200.messages.message`; string, required)
- `result` (`wor-create-or-modify-workflow.response.200.result`; object, required)
  - `class_name` (`wor-create-or-modify-workflow.response.200.result.class_name`; string, required)
  - `created_on` (`wor-create-or-modify-workflow.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `id` (`wor-create-or-modify-workflow.response.200.result.id`; string, required)
    - format: `uuid`
  - `is_deleted` (`wor-create-or-modify-workflow.response.200.result.is_deleted`; number, required)
  - `modified_on` (`wor-create-or-modify-workflow.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `name` (`wor-create-or-modify-workflow.response.200.result.name`; string, required)
    - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
  - `script_name` (`wor-create-or-modify-workflow.response.200.result.script_name`; string, required)
  - `terminator_running` (`wor-create-or-modify-workflow.response.200.result.terminator_running`; number, required)
  - `triggered_on` (`wor-create-or-modify-workflow.response.200.result.triggered_on`; string, required, nullable)
    - format: `date-time`
  - `version_id` (`wor-create-or-modify-workflow.response.200.result.version_id`; string, required)
    - format: `uuid`
  - `jurisdiction` (`wor-create-or-modify-workflow.response.200.result.jurisdiction`; string, optional, nullable) — Jurisdiction where instances of this workflow run and store data. Set when the workflow is created and cannot be changed.
    - one of `"eu"`, `"fedramp"`, `"us"`
- `success` (`wor-create-or-modify-workflow.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-create-or-modify-workflow.response.200.result_info`; object, optional)
  - `count` (`wor-create-or-modify-workflow.response.200.result_info.count`; number, required)
  - `per_page` (`wor-create-or-modify-workflow.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-create-or-modify-workflow.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-create-or-modify-workflow.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-create-or-modify-workflow.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-create-or-modify-workflow.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-create-or-modify-workflow.response.400.errors`; array of object, required)
  - `code` (`wor-create-or-modify-workflow.response.400.errors.code`; number, required)
  - `message` (`wor-create-or-modify-workflow.response.400.errors.message`; string, required)
- `messages` (`wor-create-or-modify-workflow.response.400.messages`; array of string, required)
- `result` (`wor-create-or-modify-workflow.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-create-or-modify-workflow.response.400.success`; boolean, required)
  - one of `false`

### 409

Workflow jurisdiction cannot be changed.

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

- `errors` (`wor-create-or-modify-workflow.response.409.errors`; array of object, required)
  - `code` (`wor-create-or-modify-workflow.response.409.errors.code`; number, required)
  - `message` (`wor-create-or-modify-workflow.response.409.errors.message`; string, required)
- `messages` (`wor-create-or-modify-workflow.response.409.messages`; array of string, required)
- `result` (`wor-create-or-modify-workflow.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-create-or-modify-workflow.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/methods/update/index.md
