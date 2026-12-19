---
title: "List of workflow instances"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List of workflow instances

Path: API Reference › Workflows › Instances

`GET /accounts/{account_id}/workflows/{workflow_name}/instances`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances`

Lists all instances of a workflow with their execution status.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-list-workflow-instances.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-list-workflow-instances.path.account_id`; string, required)

## Query parameters

- `page` (`wor-list-workflow-instances.query.page`; number, optional, deprecated) — Deprecated: use `cursor` for pagination instead.
  - minimum: `1`
- `per_page` (`wor-list-workflow-instances.query.per_page`; number, optional)
  - maximum: `100` · minimum: `1` · default: `50`
- `cursor` (`wor-list-workflow-instances.query.cursor`; string, optional) — Opaque token for cursor-based pagination. Mutually exclusive with `page`.
- `direction` (`wor-list-workflow-instances.query.direction`; string, optional) — Defines the direction for cursor-based pagination.
  - one of `"asc"`, `"desc"`
- `status` (`wor-list-workflow-instances.query.status`; string, optional)
  - one of `"queued"`, `"running"`, `"paused"`, `"errored"`, `"terminated"`, `"complete"`, `"waitingForPause"`, `"waiting"`, `"rollingBack"`
- `date_start` (`wor-list-workflow-instances.query.date_start`; string, optional) — Accepts ISO 8601 with no timezone offsets and in UTC.
  - format: `date-time`
- `date_end` (`wor-list-workflow-instances.query.date_end`; string, optional) — Accepts ISO 8601 with no timezone offsets and in UTC.
  - format: `date-time`

## Code samples

### cf CLI

```cf
cf workflows instances list \
    --workflow-name <workflow-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const instanceListResponse of client.workflows.instances.list('x', {
  account_id: 'account_id',
})) {
  console.log(instanceListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workflows.instances.list(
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
  page, err := client.Workflows.Instances.List(
    context.TODO(),
    "x",
    workflows.InstanceListParams{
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

List of workflow instances.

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
      "created_on": "2019-08-24T14:15:22Z",
      "ended_on": "2019-08-24T14:15:22Z",
      "id": "string",
      "modified_on": "2019-08-24T14:15:22Z",
      "started_on": "2019-08-24T14:15:22Z",
      "status": "queued",
      "trigger": {
        "event": {
          "source": {
            "namespace": "default",
            "repo_name": "my-repo"
          },
          "type": "cf.artifacts.repo.pushed"
        },
        "source": "unknown"
      },
      "trigger_source": "unknown",
      "version_id": "9e94c502-ca41-4342-a7f7-af96b444512c",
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

- `errors` (`wor-list-workflow-instances.response.200.errors`; array of object, required)
  - `code` (`wor-list-workflow-instances.response.200.errors.code`; number, required)
  - `message` (`wor-list-workflow-instances.response.200.errors.message`; string, required)
- `messages` (`wor-list-workflow-instances.response.200.messages`; array of object, required)
  - `code` (`wor-list-workflow-instances.response.200.messages.code`; number, required)
  - `message` (`wor-list-workflow-instances.response.200.messages.message`; string, required)
- `result` (`wor-list-workflow-instances.response.200.result`; array of object, required)
  - `created_on` (`wor-list-workflow-instances.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `ended_on` (`wor-list-workflow-instances.response.200.result.ended_on`; string, required, nullable)
    - format: `date-time`
  - `id` (`wor-list-workflow-instances.response.200.result.id`; string, required)
    - maxLength: `100` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
  - `modified_on` (`wor-list-workflow-instances.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `started_on` (`wor-list-workflow-instances.response.200.result.started_on`; string, required, nullable)
    - format: `date-time`
  - `status` (`wor-list-workflow-instances.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"paused"`, `"errored"`, `"terminated"`, `"complete"`, `"waitingForPause"`, `"waiting"`, `"rollingBack"`
  - `version_id` (`wor-list-workflow-instances.response.200.result.version_id`; string, required)
    - format: `uuid`
  - `workflow_id` (`wor-list-workflow-instances.response.200.result.workflow_id`; string, required)
    - format: `uuid`
  - `trigger` (`wor-list-workflow-instances.response.200.result.trigger`; object, optional)
    - `source` (`wor-list-workflow-instances.response.200.result.trigger.source`; string, required)
      - one of `"unknown"`, `"api"`, `"binding"`, `"event"`, `"cron"`
    - `event` (`wor-list-workflow-instances.response.200.result.trigger.event`; object, optional) — Describes the event that created the instance, for an event trigger.
      - `source` (`wor-list-workflow-instances.response.200.result.trigger.event.source`; map of any of, required) — Lists the fields of the event source that trigger filters match on, named as in trigger filters.
        - example: `{"namespace":"default","repo_name":"my-repo"}`
      - `type` (`wor-list-workflow-instances.response.200.result.trigger.event.type`; string, required) — Specifies the type of the event that created the instance.
        - maxLength: `128` · example: `"cf.artifacts.repo.pushed"`
  - `trigger_source` (`wor-list-workflow-instances.response.200.result.trigger_source`; string, optional)
    - one of `"unknown"`, `"api"`, `"binding"`, `"event"`, `"cron"`
- `success` (`wor-list-workflow-instances.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-list-workflow-instances.response.200.result_info`; object, optional)
  - `count` (`wor-list-workflow-instances.response.200.result_info.count`; number, required)
  - `per_page` (`wor-list-workflow-instances.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-list-workflow-instances.response.200.result_info.total_count`; number, required, deprecated) — Deprecated: cursor-based pagination can produce an inaccurate total count.
  - `cursor` (`wor-list-workflow-instances.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-list-workflow-instances.response.200.result_info.page`; number, optional, deprecated) — Deprecated: use cursor-based pagination instead.
  - `total_pages` (`wor-list-workflow-instances.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-list-workflow-instances.response.400.errors`; array of object, required)
  - `code` (`wor-list-workflow-instances.response.400.errors.code`; number, required)
  - `message` (`wor-list-workflow-instances.response.400.errors.message`; string, required)
- `messages` (`wor-list-workflow-instances.response.400.messages`; array of string, required)
- `result` (`wor-list-workflow-instances.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-list-workflow-instances.response.400.success`; boolean, required)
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

- `errors` (`wor-list-workflow-instances.response.404.errors`; array of object, required)
  - `code` (`wor-list-workflow-instances.response.404.errors.code`; number, required)
  - `message` (`wor-list-workflow-instances.response.404.errors.message`; string, required)
- `messages` (`wor-list-workflow-instances.response.404.messages`; array of string, required)
- `result` (`wor-list-workflow-instances.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-list-workflow-instances.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/methods/list/index.md
