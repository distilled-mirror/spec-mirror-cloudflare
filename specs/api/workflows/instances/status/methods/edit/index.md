---
title: "Change status of instance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change status of instance

Path: API Reference › Workflows › Instances › Status

`PATCH /accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}/status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}/status`

Changes the execution status of a workflow instance (e.g., pause, resume, terminate).

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Individual Workers Editor`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-change-status-workflow-instance.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `instance_id` (`wor-change-status-workflow-instance.path.instance_id`; string, required) — Instance identifier. User-created instances match `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$` (max 100 characters); cron-triggered instances can use a longer, system-generated id derived from the cron expression.
  - maxLength: `271` · minLength: `1`
- `account_id` (`wor-change-status-workflow-instance.path.account_id`; string, required)

## Request body

_Required._

One of the following:

- `object`
  - `status` (`wor-change-status-workflow-instance.1.status`; string, required)
    - one of `"pause"`
- `object`
  - `status` (`wor-change-status-workflow-instance.2.status`; string, required)
    - one of `"resume"`
- `object`
  - `status` (`wor-change-status-workflow-instance.3.status`; string, required)
    - one of `"terminate"`
  - `rollback` (`wor-change-status-workflow-instance.3.rollback`; boolean, optional) — Run rollback before terminating.
- `object`
  - `status` (`wor-change-status-workflow-instance.4.status`; string, required)
    - one of `"restart"`
  - `from` (`wor-change-status-workflow-instance.4.from`; object, optional) — Step to restart from.
    - `name` (`wor-change-status-workflow-instance.4.from.name`; string, required)
      - maxLength: `256` · minLength: `1`
    - `count` (`wor-change-status-workflow-instance.4.from.count`; integer, optional)
      - maximum: `9007199254740991` · minimum: `0`
    - `type` (`wor-change-status-workflow-instance.4.from.type`; string, optional)
      - one of `"do"`, `"sleep"`, `"waitForEvent"`

## Example request

```json
{
  "status": "pause"
}
```

## Code samples

### cf CLI

```cf
cf workflows instances pause <instance-id> \
    --workflow-name <workflow-name> \
    --status <status>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/$INSTANCE_ID/status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"status":"pause"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.workflows.instances.status.edit('x', {
  account_id: 'account_id',
  workflow_name: 'x',
  status: 'pause',
});

console.log(response.status);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.workflows.instances.status.edit(
    instance_id="x",
    account_id="account_id",
    workflow_name="x",
    status="pause",
)
print(response.status)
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
  response, err := client.Workflows.Instances.Status.Edit(
    context.TODO(),
    "x",
    "x",
    workflows.InstanceStatusEditParams{
      AccountID: cloudflare.F("account_id"),
      Body: workflows.InstanceStatusEditParamsBodyStatus{
        Status: cloudflare.F(workflows.InstanceStatusEditParamsBodyStatusStatusPause),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Status)
}

```

## Responses

### 200

Change status of instance - it can be paused, resumed or terminated.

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
    "status": "queued",
    "timestamp": "2019-08-24T14:15:22Z"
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

- `errors` (`wor-change-status-workflow-instance.response.200.errors`; array of object, required)
  - `code` (`wor-change-status-workflow-instance.response.200.errors.code`; number, required)
  - `message` (`wor-change-status-workflow-instance.response.200.errors.message`; string, required)
- `messages` (`wor-change-status-workflow-instance.response.200.messages`; array of object, required)
  - `code` (`wor-change-status-workflow-instance.response.200.messages.code`; number, required)
  - `message` (`wor-change-status-workflow-instance.response.200.messages.message`; string, required)
- `result` (`wor-change-status-workflow-instance.response.200.result`; object, required)
  - `status` (`wor-change-status-workflow-instance.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"paused"`, `"errored"`, `"terminated"`, `"complete"`, `"waitingForPause"`, `"waiting"`, `"rollingBack"`
  - `timestamp` (`wor-change-status-workflow-instance.response.200.result.timestamp`; string, required) — Accepts ISO 8601 with no timezone offsets and in UTC.
    - format: `date-time`
- `success` (`wor-change-status-workflow-instance.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-change-status-workflow-instance.response.200.result_info`; object, optional)
  - `count` (`wor-change-status-workflow-instance.response.200.result_info.count`; number, required)
  - `per_page` (`wor-change-status-workflow-instance.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-change-status-workflow-instance.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-change-status-workflow-instance.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-change-status-workflow-instance.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-change-status-workflow-instance.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-change-status-workflow-instance.response.400.errors`; array of object, required)
  - `code` (`wor-change-status-workflow-instance.response.400.errors.code`; number, required)
  - `message` (`wor-change-status-workflow-instance.response.400.errors.message`; string, required)
- `messages` (`wor-change-status-workflow-instance.response.400.messages`; array of string, required)
- `result` (`wor-change-status-workflow-instance.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-change-status-workflow-instance.response.400.success`; boolean, required)
  - one of `false`

### 404

Instance not found.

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

- `errors` (`wor-change-status-workflow-instance.response.404.errors`; array of object, required)
  - `code` (`wor-change-status-workflow-instance.response.404.errors.code`; number, required)
  - `message` (`wor-change-status-workflow-instance.response.404.errors.message`; string, required)
- `messages` (`wor-change-status-workflow-instance.response.404.messages`; array of string, required)
- `result` (`wor-change-status-workflow-instance.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-change-status-workflow-instance.response.404.success`; boolean, required)
  - one of `false`

### 409

Instance not in a restartable state.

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

- `errors` (`wor-change-status-workflow-instance.response.409.errors`; array of object, required)
  - `code` (`wor-change-status-workflow-instance.response.409.errors.code`; number, required)
  - `message` (`wor-change-status-workflow-instance.response.409.errors.message`; string, required)
- `messages` (`wor-change-status-workflow-instance.response.409.messages`; array of string, required)
- `result` (`wor-change-status-workflow-instance.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-change-status-workflow-instance.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/status/methods/edit/index.md
