---
title: "List all Workflows"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all Workflows

Path: API Reference › Workflows

`GET /accounts/{account_id}/workflows`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows`

Lists all workflows configured for the account.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`wor-list-workflows.path.account_id`; string, required)

## Query parameters

- `per_page` (`wor-list-workflows.query.per_page`; number, optional)
  - maximum: `100` · minimum: `1` · default: `10`
- `page` (`wor-list-workflows.query.page`; number, optional)
  - minimum: `1` · default: `1`
- `search` (`wor-list-workflows.query.search`; string, optional) — Allows filtering workflows` name.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`

## Code samples

### cf CLI

```cf
cf workflows list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const workflowListResponse of client.workflows.list({ account_id: 'account_id' })) {
  console.log(workflowListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workflows.list(
    account_id="account_id",
)
page = page.result[0]
print(page.id)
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
  page, err := client.Workflows.List(context.TODO(), workflows.WorkflowListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_workflow" "example_workflow" {
  account_id = "account_id"
  workflow_name = "x"
}

data "cloudflare_workflows" "example_workflows" {
  account_id = "account_id"
  search = "x"
}
```

## Responses

### 200

List of all Workflows belonging to a account.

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
  "result": [
    {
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
    }
  ],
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

- `errors` (`wor-list-workflows.response.200.errors`; array of object, required)
  - `code` (`wor-list-workflows.response.200.errors.code`; number, required)
  - `message` (`wor-list-workflows.response.200.errors.message`; string, required)
- `messages` (`wor-list-workflows.response.200.messages`; array of object, required)
  - `code` (`wor-list-workflows.response.200.messages.code`; number, required)
  - `message` (`wor-list-workflows.response.200.messages.message`; string, required)
- `result` (`wor-list-workflows.response.200.result`; array of object, required)
  - `class_name` (`wor-list-workflows.response.200.result.class_name`; string, required)
  - `created_on` (`wor-list-workflows.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `id` (`wor-list-workflows.response.200.result.id`; string, required)
    - format: `uuid`
  - `instances` (`wor-list-workflows.response.200.result.instances`; map of number, required)
  - `modified_on` (`wor-list-workflows.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `name` (`wor-list-workflows.response.200.result.name`; string, required)
    - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
  - `script_name` (`wor-list-workflows.response.200.result.script_name`; string, required)
  - `triggered_on` (`wor-list-workflows.response.200.result.triggered_on`; string, required, nullable)
    - format: `date-time`
  - `jurisdiction` (`wor-list-workflows.response.200.result.jurisdiction`; string, optional, nullable) — Jurisdiction where instances of this workflow run and store data. Set when the workflow is created and cannot be changed.
    - one of `"eu"`, `"fedramp"`, `"us"`
  - `schedules` (`wor-list-workflows.response.200.result.schedules`; array of object, optional)
    - `cron` (`wor-list-workflows.response.200.result.schedules.cron`; string, required)
    - `next_instance` (`wor-list-workflows.response.200.result.schedules.next_instance`; string, required)
  - `script_deleted` (`wor-list-workflows.response.200.result.script_deleted`; boolean, optional) — Whether the bound Worker was deleted, leaving this Workflow inactive.
- `success` (`wor-list-workflows.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-list-workflows.response.200.result_info`; object, optional)
  - `count` (`wor-list-workflows.response.200.result_info.count`; number, required)
  - `per_page` (`wor-list-workflows.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-list-workflows.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-list-workflows.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-list-workflows.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-list-workflows.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-list-workflows.response.400.errors`; array of object, required)
  - `code` (`wor-list-workflows.response.400.errors.code`; number, required)
  - `message` (`wor-list-workflows.response.400.errors.message`; string, required)
- `messages` (`wor-list-workflows.response.400.messages`; array of string, required)
- `result` (`wor-list-workflows.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-list-workflows.response.400.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/methods/list/index.md
