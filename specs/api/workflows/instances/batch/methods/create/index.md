---
title: "Batch create new Workflow instances"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch create new Workflow instances

Path: API Reference › Workflows › Instances › Batch

`POST /accounts/{account_id}/workflows/{workflow_name}/instances/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/batch`

Creates multiple workflow instances in a single batch operation.

Accepted token permissions (at least one required): `Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-batch-create-workflow-instance.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-batch-create-workflow-instance.path.account_id`; string, required)

## Request body

_Required._

- `instance_id` (`wor-batch-create-workflow-instance.instance_id`; string, optional) — The system reserves IDs that consist of the `cf_` prefix and exactly 64 lowercase hexadecimal characters.
  - maximum: `100` · minimum: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `instance_retention` (`wor-batch-create-workflow-instance.instance_retention`; object, optional)
  - `error_retention` (`wor-batch-create-workflow-instance.instance_retention.error_retention`; any of, optional) — Specifies the duration in milliseconds or as a string like '5 minutes'.
    - any of the following:
      - `integer` — Specifies the duration in milliseconds.
      - `string`
  - `success_retention` (`wor-batch-create-workflow-instance.instance_retention.success_retention`; any of, optional) — Specifies the duration in milliseconds or as a string like '5 minutes'.
    - any of the following:
      - `integer` — Specifies the duration in milliseconds.
      - `string`
- `location_hint` (`wor-batch-create-workflow-instance.location_hint`; string, optional)
  - one of `"wnam"`, `"weur"`, `"enam"`, `"eeur"`, `"apac"`, `"apac-ne"`, `"apac-se"`, `"oc"`, `"sam"`, `"afr"`, `"me"`
- `params` (`wor-batch-create-workflow-instance.params`; string, optional) — JSON-encoded event payload passed into the new instance.

## Example request

```json
[
  {
    "instance_id": "string",
    "instance_retention": {
      "error_retention": 0,
      "success_retention": 0
    },
    "location_hint": "wnam",
    "params": "string"
  }
]
```

## Code samples

### cf CLI

```cf
cf workflows instances batch create <workflow-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const instanceBulkResponse of client.workflows.instances.bulk('x', {
  account_id: 'account_id',
  body: [{}],
})) {
  console.log(instanceBulkResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workflows.instances.bulk(
    workflow_name="x",
    account_id="account_id",
    body=[{}],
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
  page, err := client.Workflows.Instances.Bulk(
    context.TODO(),
    "x",
    workflows.InstanceBulkParams{
      AccountID: cloudflare.F("account_id"),
      Body: []workflows.InstanceBulkParamsBody{workflows.InstanceBulkParamsBody{

      }},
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

Batch create workflow instances. Body is a JSON list that contain all payloads and ids that are passed into the new instance as the event payload.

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
      "id": "string",
      "status": "queued",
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

- `errors` (`wor-batch-create-workflow-instance.response.200.errors`; array of object, required)
  - `code` (`wor-batch-create-workflow-instance.response.200.errors.code`; number, required)
  - `message` (`wor-batch-create-workflow-instance.response.200.errors.message`; string, required)
- `messages` (`wor-batch-create-workflow-instance.response.200.messages`; array of object, required)
  - `code` (`wor-batch-create-workflow-instance.response.200.messages.code`; number, required)
  - `message` (`wor-batch-create-workflow-instance.response.200.messages.message`; string, required)
- `result` (`wor-batch-create-workflow-instance.response.200.result`; array of object, required)
  - `id` (`wor-batch-create-workflow-instance.response.200.result.id`; string, required)
    - maxLength: `100` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
  - `status` (`wor-batch-create-workflow-instance.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"paused"`, `"errored"`, `"terminated"`, `"complete"`, `"waitingForPause"`, `"waiting"`, `"rollingBack"`
  - `version_id` (`wor-batch-create-workflow-instance.response.200.result.version_id`; string, required)
    - format: `uuid`
  - `workflow_id` (`wor-batch-create-workflow-instance.response.200.result.workflow_id`; string, required)
    - format: `uuid`
  - `trigger_source` (`wor-batch-create-workflow-instance.response.200.result.trigger_source`; string, optional)
    - one of `"unknown"`, `"api"`, `"binding"`, `"event"`, `"cron"`
- `success` (`wor-batch-create-workflow-instance.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-batch-create-workflow-instance.response.200.result_info`; object, optional)
  - `count` (`wor-batch-create-workflow-instance.response.200.result_info.count`; number, required)
  - `per_page` (`wor-batch-create-workflow-instance.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-batch-create-workflow-instance.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-batch-create-workflow-instance.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-batch-create-workflow-instance.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-batch-create-workflow-instance.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-batch-create-workflow-instance.response.400.errors`; array of object, required)
  - `code` (`wor-batch-create-workflow-instance.response.400.errors.code`; number, required)
  - `message` (`wor-batch-create-workflow-instance.response.400.errors.message`; string, required)
- `messages` (`wor-batch-create-workflow-instance.response.400.messages`; array of string, required)
- `result` (`wor-batch-create-workflow-instance.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-batch-create-workflow-instance.response.400.success`; boolean, required)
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

- `errors` (`wor-batch-create-workflow-instance.response.404.errors`; array of object, required)
  - `code` (`wor-batch-create-workflow-instance.response.404.errors.code`; number, required)
  - `message` (`wor-batch-create-workflow-instance.response.404.errors.message`; string, required)
- `messages` (`wor-batch-create-workflow-instance.response.404.messages`; array of string, required)
- `result` (`wor-batch-create-workflow-instance.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-batch-create-workflow-instance.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/batch/methods/create/index.md
