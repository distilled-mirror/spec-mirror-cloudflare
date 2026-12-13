---
title: "List deployed Workflow versions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List deployed Workflow versions

Path: API Reference › Workflows › Versions

`GET /accounts/{account_id}/workflows/{workflow_name}/versions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/versions`

Lists all deployed versions of a workflow.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-list-workflow-versions.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-list-workflow-versions.path.account_id`; string, required)

## Query parameters

- `per_page` (`wor-list-workflow-versions.query.per_page`; number, optional)
  - maximum: `100` · minimum: `1` · default: `50`
- `page` (`wor-list-workflow-versions.query.page`; number, optional)
  - minimum: `1` · default: `1`

## Code samples

### cf CLI

```cf
cf workflows versions list \
    --workflow-name <workflow-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/versions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const versionListResponse of client.workflows.versions.list('x', {
  account_id: 'account_id',
})) {
  console.log(versionListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workflows.versions.list(
    workflow_name="x",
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
  page, err := client.Workflows.Versions.List(
    context.TODO(),
    "x",
    workflows.VersionListParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List deployed workflow versions.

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
      "concurrency": {
        "limit": 1
      },
      "created_on": "2019-08-24T14:15:22Z",
      "default_retention": {
        "error_retention": -9007199254740991,
        "success_retention": -9007199254740991
      },
      "has_dag": true,
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "language": "javascript",
      "limits": {
        "steps": 1
      },
      "modified_on": "2019-08-24T14:15:22Z",
      "workflow_id": "03e70e31-d7a4-4401-a629-6a4b6096cdfe"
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

- `errors` (`wor-list-workflow-versions.response.200.errors`; array of object, required)
  - `code` (`wor-list-workflow-versions.response.200.errors.code`; number, required)
  - `message` (`wor-list-workflow-versions.response.200.errors.message`; string, required)
- `messages` (`wor-list-workflow-versions.response.200.messages`; array of object, required)
  - `code` (`wor-list-workflow-versions.response.200.messages.code`; number, required)
  - `message` (`wor-list-workflow-versions.response.200.messages.message`; string, required)
- `result` (`wor-list-workflow-versions.response.200.result`; array of object, required)
  - `class_name` (`wor-list-workflow-versions.response.200.result.class_name`; string, required)
  - `created_on` (`wor-list-workflow-versions.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `has_dag` (`wor-list-workflow-versions.response.200.result.has_dag`; boolean, required)
  - `id` (`wor-list-workflow-versions.response.200.result.id`; string, required)
    - format: `uuid`
  - `language` (`wor-list-workflow-versions.response.200.result.language`; string, required) — The programming language of the workflow implementation.
    - one of `"javascript"`, `"python"`
  - `modified_on` (`wor-list-workflow-versions.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `workflow_id` (`wor-list-workflow-versions.response.200.result.workflow_id`; string, required)
    - format: `uuid`
  - `concurrency` (`wor-list-workflow-versions.response.200.result.concurrency`; object, optional)
    - `limit` (`wor-list-workflow-versions.response.200.result.concurrency.limit`; integer, optional) — Maximum number of instances of this workflow that can run concurrently. Additional instances are queued and started as running instances complete. Must not exceed the account concurrency limit.
      - maximum: `9007199254740991` · minimum: `1`
  - `default_retention` (`wor-list-workflow-versions.response.200.result.default_retention`; object, optional)
    - `error_retention` (`wor-list-workflow-versions.response.200.result.default_retention.error_retention`; integer, optional) — Default error retention in milliseconds.
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `success_retention` (`wor-list-workflow-versions.response.200.result.default_retention.success_retention`; integer, optional) — Default success retention in milliseconds.
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `limits` (`wor-list-workflow-versions.response.200.result.limits`; object, optional)
    - `steps` (`wor-list-workflow-versions.response.200.result.limits.steps`; integer, optional)
      - maximum: `9007199254740991` · minimum: `1`
- `success` (`wor-list-workflow-versions.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-list-workflow-versions.response.200.result_info`; object, optional)
  - `count` (`wor-list-workflow-versions.response.200.result_info.count`; number, required)
  - `per_page` (`wor-list-workflow-versions.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-list-workflow-versions.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-list-workflow-versions.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-list-workflow-versions.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-list-workflow-versions.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-list-workflow-versions.response.400.errors`; array of object, required)
  - `code` (`wor-list-workflow-versions.response.400.errors.code`; number, required)
  - `message` (`wor-list-workflow-versions.response.400.errors.message`; string, required)
- `messages` (`wor-list-workflow-versions.response.400.messages`; array of string, required)
- `result` (`wor-list-workflow-versions.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-list-workflow-versions.response.400.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/versions/methods/list/index.md
