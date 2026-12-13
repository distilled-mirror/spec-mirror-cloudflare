---
title: "Get Workflow version details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Workflow version details

Path: API Reference › Workflows › Versions

`GET /accounts/{account_id}/workflows/{workflow_name}/versions/{version_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/versions/{version_id}`

Retrieves details for a specific deployed workflow version.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-describe-workflow-versions.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `version_id` (`wor-describe-workflow-versions.path.version_id`; string, required)
  - format: `uuid`
- `account_id` (`wor-describe-workflow-versions.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf workflows versions get <version-id> \
    --workflow-name <workflow-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/versions/$VERSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const version = await client.workflows.versions.get('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
  workflow_name: 'x',
});

console.log(version.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
version = client.workflows.versions.get(
    version_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    workflow_name="x",
)
print(version.id)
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
  version, err := client.Workflows.Versions.Get(
    context.TODO(),
    "x",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    workflows.VersionGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", version.ID)
}

```

## Responses

### 200

Get specific version details.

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

- `errors` (`wor-describe-workflow-versions.response.200.errors`; array of object, required)
  - `code` (`wor-describe-workflow-versions.response.200.errors.code`; number, required)
  - `message` (`wor-describe-workflow-versions.response.200.errors.message`; string, required)
- `messages` (`wor-describe-workflow-versions.response.200.messages`; array of object, required)
  - `code` (`wor-describe-workflow-versions.response.200.messages.code`; number, required)
  - `message` (`wor-describe-workflow-versions.response.200.messages.message`; string, required)
- `result` (`wor-describe-workflow-versions.response.200.result`; object, required)
  - `class_name` (`wor-describe-workflow-versions.response.200.result.class_name`; string, required)
  - `created_on` (`wor-describe-workflow-versions.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `has_dag` (`wor-describe-workflow-versions.response.200.result.has_dag`; boolean, required)
  - `id` (`wor-describe-workflow-versions.response.200.result.id`; string, required)
    - format: `uuid`
  - `language` (`wor-describe-workflow-versions.response.200.result.language`; string, required) — The programming language of the workflow implementation.
    - one of `"javascript"`, `"python"`
  - `modified_on` (`wor-describe-workflow-versions.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `workflow_id` (`wor-describe-workflow-versions.response.200.result.workflow_id`; string, required)
    - format: `uuid`
  - `concurrency` (`wor-describe-workflow-versions.response.200.result.concurrency`; object, optional)
    - `limit` (`wor-describe-workflow-versions.response.200.result.concurrency.limit`; integer, optional) — Maximum number of instances of this workflow that can run concurrently. Additional instances are queued and started as running instances complete. Must not exceed the account concurrency limit.
      - maximum: `9007199254740991` · minimum: `1`
  - `default_retention` (`wor-describe-workflow-versions.response.200.result.default_retention`; object, optional)
    - `error_retention` (`wor-describe-workflow-versions.response.200.result.default_retention.error_retention`; integer, optional) — Default error retention in milliseconds.
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
    - `success_retention` (`wor-describe-workflow-versions.response.200.result.default_retention.success_retention`; integer, optional) — Default success retention in milliseconds.
      - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `limits` (`wor-describe-workflow-versions.response.200.result.limits`; object, optional)
    - `steps` (`wor-describe-workflow-versions.response.200.result.limits.steps`; integer, optional)
      - maximum: `9007199254740991` · minimum: `1`
- `success` (`wor-describe-workflow-versions.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-describe-workflow-versions.response.200.result_info`; object, optional)
  - `count` (`wor-describe-workflow-versions.response.200.result_info.count`; number, required)
  - `per_page` (`wor-describe-workflow-versions.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-describe-workflow-versions.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-describe-workflow-versions.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-describe-workflow-versions.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-describe-workflow-versions.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-describe-workflow-versions.response.400.errors`; array of object, required)
  - `code` (`wor-describe-workflow-versions.response.400.errors.code`; number, required)
  - `message` (`wor-describe-workflow-versions.response.400.errors.message`; string, required)
- `messages` (`wor-describe-workflow-versions.response.400.messages`; array of string, required)
- `result` (`wor-describe-workflow-versions.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-describe-workflow-versions.response.400.success`; boolean, required)
  - one of `false`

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

- `errors` (`wor-describe-workflow-versions.response.404.errors`; array of object, required)
  - `code` (`wor-describe-workflow-versions.response.404.errors.code`; number, required)
  - `message` (`wor-describe-workflow-versions.response.404.errors.message`; string, required)
- `messages` (`wor-describe-workflow-versions.response.404.messages`; array of string, required)
- `result` (`wor-describe-workflow-versions.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-describe-workflow-versions.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/versions/methods/get/index.md
