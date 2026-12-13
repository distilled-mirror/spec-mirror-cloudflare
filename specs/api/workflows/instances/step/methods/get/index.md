---
title: "Get full step output from instance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get full step output from instance

Path: API Reference › Workflows › Instances › Step

`GET /accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}/step`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}/step`

Retrieves the full, untruncated output for a specific step on a workflow instance. Returns a flat status-shaped JSON body with step `status` ('running' | 'waiting' | 'complete' | 'errored'), `error` (nullable), and `output` (the step value, or null while running/waiting/errored). When the step returned a ReadableStream from step.do, the response is served as 'application/octet-stream' with the raw bytes as the body instead of JSON. A `status='running'` response with non-null `error` indicates the step is currently retrying after a prior attempt failed.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-get-workflow-instance-step.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `instance_id` (`wor-get-workflow-instance-step.path.instance_id`; string, required) — Instance identifier. User-created instances match `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$` (max 100 characters); cron-triggered instances can use a longer, system-generated id derived from the cron expression.
  - maxLength: `271` · minLength: `1`
- `account_id` (`wor-get-workflow-instance-step.path.account_id`; string, required)

## Query parameters

- `name` (`wor-get-workflow-instance-step.query.name`; string, required) — Exact step name from the instance logs response, including the generated counter suffix.
  - minLength: `1`
- `type` (`wor-get-workflow-instance-step.query.type`; string, required) — Step type to disambiguate step.do and waitForEvent entries that share the same name.
  - one of `"step"`, `"waitForEvent"`
- `attempt` (`wor-get-workflow-instance-step.query.attempt`; integer, optional) — Specific attempt number to retrieve output or error for.
  - maximum: `9007199254740991` · minimum: `0`

## Code samples

### cf CLI

```cf
cf workflows instances step get <instance-id> \
    --workflow-name <workflow-name> \
    --name <name> \
    --type <type>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/$INSTANCE_ID/step \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "name=$NAME" \
    --url-query "type=$TYPE"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.workflows.instances.step('x', {
  account_id: 'account_id',
  workflow_name: 'x',
  name: 'x',
  type: 'step',
});

console.log(response.error);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.workflows.instances.step(
    instance_id="x",
    account_id="account_id",
    workflow_name="x",
    name="x",
    type="step",
)
print(response.error)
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
  response, err := client.Workflows.Instances.Step(
    context.TODO(),
    "x",
    "x",
    workflows.InstanceStepParams{
      AccountID: cloudflare.F("account_id"),
      Name: cloudflare.F("x"),
      Type: cloudflare.F(workflows.InstanceStepParamsTypeStep),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Error)
}

```

## Responses

### 200

Get the full output from a specific instance step.

#### Body (application/json)

- `errors` (`wor-get-workflow-instance-step.response.200.errors`; array of object, required)
  - `code` (`wor-get-workflow-instance-step.response.200.errors.code`; number, required)
  - `message` (`wor-get-workflow-instance-step.response.200.errors.message`; string, required)
- `messages` (`wor-get-workflow-instance-step.response.200.messages`; array of object, required)
  - `code` (`wor-get-workflow-instance-step.response.200.messages.code`; number, required)
  - `message` (`wor-get-workflow-instance-step.response.200.messages.message`; string, required)
- `result` (`wor-get-workflow-instance-step.response.200.result`; object, required)
  - `error` (`wor-get-workflow-instance-step.response.200.result.error`; object, required, nullable) — Error details when status='errored'; null otherwise.
    - `message` (`wor-get-workflow-instance-step.response.200.result.error.message`; string, required)
    - `name` (`wor-get-workflow-instance-step.response.200.result.error.name`; string, required)
  - `status` (`wor-get-workflow-instance-step.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"paused"`, `"errored"`, `"terminated"`, `"complete"`, `"waitingForPause"`, `"waiting"`, `"rollingBack"`
  - `event_type` (`wor-get-workflow-instance-step.response.200.result.event_type`; string, optional) — The event type the step is waiting on, as supplied to step.waitForEvent. Only present when type='waitForEvent'.
  - `output` (`wor-get-workflow-instance-step.response.200.result.output`; object, optional) — Contains the full step output or waitForEvent payload without truncation. Uses '[REDACTED]' for sensitive outputs. Contains a value when status='complete'. May contain a ReadableStream when step.do returns one; the response serves stream outputs as application/octet-stream rather than JSON.
- `success` (`wor-get-workflow-instance-step.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-get-workflow-instance-step.response.200.result_info`; object, optional)
  - `count` (`wor-get-workflow-instance-step.response.200.result_info.count`; number, required)
  - `per_page` (`wor-get-workflow-instance-step.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-get-workflow-instance-step.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-get-workflow-instance-step.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-get-workflow-instance-step.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-get-workflow-instance-step.response.200.result_info.total_pages`; number, optional)

##### Example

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
    "error": {
      "message": "string",
      "name": "string"
    },
    "event_type": "string",
    "output": {},
    "status": "queued"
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

#### Body (application/octet-stream)

Type: `string`

- format: `binary`

##### Example

```text
string
```

### 400

Bad Request (e.g. 'attempt' parameter supplied with type='waitForEvent').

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

- `errors` (`wor-get-workflow-instance-step.response.400.errors`; array of object, required)
  - `code` (`wor-get-workflow-instance-step.response.400.errors.code`; number, required)
  - `message` (`wor-get-workflow-instance-step.response.400.errors.message`; string, required)
- `messages` (`wor-get-workflow-instance-step.response.400.messages`; array of string, required)
- `result` (`wor-get-workflow-instance-step.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-workflow-instance-step.response.400.success`; boolean, required)
  - one of `false`

### 404

Step not found on this instance, or requested attempt is out of range.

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

- `errors` (`wor-get-workflow-instance-step.response.404.errors`; array of object, required)
  - `code` (`wor-get-workflow-instance-step.response.404.errors.code`; number, required)
  - `message` (`wor-get-workflow-instance-step.response.404.errors.message`; string, required)
- `messages` (`wor-get-workflow-instance-step.response.404.messages`; array of string, required)
- `result` (`wor-get-workflow-instance-step.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-workflow-instance-step.response.404.success`; boolean, required)
  - one of `false`

### 429

Step output requests are rate limited.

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

- `errors` (`wor-get-workflow-instance-step.response.429.errors`; array of object, required)
  - `code` (`wor-get-workflow-instance-step.response.429.errors.code`; number, required)
  - `message` (`wor-get-workflow-instance-step.response.429.errors.message`; string, required)
- `messages` (`wor-get-workflow-instance-step.response.429.messages`; array of string, required)
- `result` (`wor-get-workflow-instance-step.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-workflow-instance-step.response.429.success`; boolean, required)
  - one of `false`

### 500

Step completed but its stored output is corrupt or missing (server-side data-integrity failure).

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

- `errors` (`wor-get-workflow-instance-step.response.500.errors`; array of object, required)
  - `code` (`wor-get-workflow-instance-step.response.500.errors.code`; number, required)
  - `message` (`wor-get-workflow-instance-step.response.500.errors.message`; string, required)
- `messages` (`wor-get-workflow-instance-step.response.500.messages`; array of string, required)
- `result` (`wor-get-workflow-instance-step.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-get-workflow-instance-step.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/step/methods/get/index.md
