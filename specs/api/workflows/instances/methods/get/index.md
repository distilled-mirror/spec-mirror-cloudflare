---
title: "Get logs and status from instance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get logs and status from instance

Path: API Reference › Workflows › Instances

`GET /accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}`

Retrieves logs and execution status for a specific workflow instance.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-describe-workflow-instance.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `instance_id` (`wor-describe-workflow-instance.path.instance_id`; string, required) — Instance identifier. User-created instances match `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$` (max 100 characters); cron-triggered instances can use a longer, system-generated id derived from the cron expression.
  - maxLength: `271` · minLength: `1`
- `account_id` (`wor-describe-workflow-instance.path.account_id`; string, required)

## Query parameters

- `simple` (`wor-describe-workflow-instance.query.simple`; string, optional) — When true, omits step details and returns only metadata with step_count.
  - one of `"true"`, `"false"` · default: `"false"`
- `order` (`wor-describe-workflow-instance.query.order`; string, optional) — Step ordering: "asc" (default, oldest first) or "desc" (newest first).
  - one of `"asc"`, `"desc"` · default: `"asc"`

## Code samples

### cf CLI

```cf
cf workflows instances get <instance-id> \
    --workflow-name <workflow-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/$INSTANCE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const instance = await client.workflows.instances.get('x', {
  account_id: 'account_id',
  workflow_name: 'x',
});

console.log(instance.end);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
instance = client.workflows.instances.get(
    instance_id="x",
    account_id="account_id",
    workflow_name="x",
)
print(instance.end)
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
  instance, err := client.Workflows.Instances.Get(
    context.TODO(),
    "x",
    "x",
    workflows.InstanceGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", instance.End)
}

```

## Responses

### 200

Get all logs and status from the instance.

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
    "end": "2019-08-24T14:15:22Z",
    "error": {
      "message": "string",
      "name": "string"
    },
    "output": "string",
    "params": {},
    "queued": "2019-08-24T14:15:22Z",
    "rollback": {
      "error": {
        "message": "string",
        "name": "string"
      },
      "outcome": "complete"
    },
    "schedule": {
      "cron": "string",
      "scheduledTime": 0
    },
    "start": "2019-08-24T14:15:22Z",
    "status": "queued",
    "step_count": -9007199254740991,
    "steps": [
      {
        "attempts": [
          {
            "end": "2019-08-24T14:15:22Z",
            "error": {
              "message": "string",
              "name": "string"
            },
            "start": "2019-08-24T14:15:22Z",
            "success": true
          }
        ],
        "config": {
          "retries": {
            "backoff": "constant",
            "delay": "string",
            "limit": 0
          },
          "sensitive": "output",
          "timeout": "string"
        },
        "end": "2019-08-24T14:15:22Z",
        "name": "string",
        "output": "string",
        "start": "2019-08-24T14:15:22Z",
        "success": true,
        "type": "step"
      }
    ],
    "success": true,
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
    "versionId": "14707576-2549-4848-82ed-f68f8a1b47c7"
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

- `errors` (`wor-describe-workflow-instance.response.200.errors`; array of object, required)
  - `code` (`wor-describe-workflow-instance.response.200.errors.code`; number, required)
  - `message` (`wor-describe-workflow-instance.response.200.errors.message`; string, required)
- `messages` (`wor-describe-workflow-instance.response.200.messages`; array of object, required)
  - `code` (`wor-describe-workflow-instance.response.200.messages.code`; number, required)
  - `message` (`wor-describe-workflow-instance.response.200.messages.message`; string, required)
- `result` (`wor-describe-workflow-instance.response.200.result`; object, required)
  - `end` (`wor-describe-workflow-instance.response.200.result.end`; string, required, nullable)
    - format: `date-time`
  - `error` (`wor-describe-workflow-instance.response.200.result.error`; object, required, nullable)
    - `message` (`wor-describe-workflow-instance.response.200.result.error.message`; string, required)
    - `name` (`wor-describe-workflow-instance.response.200.result.error.name`; string, required)
  - `output` (`wor-describe-workflow-instance.response.200.result.output`; any of, required)
    - any of the following: `string`, `number`
  - `params` (`wor-describe-workflow-instance.response.200.result.params`; object, required)
  - `queued` (`wor-describe-workflow-instance.response.200.result.queued`; string, required)
    - format: `date-time`
  - `rollback` (`wor-describe-workflow-instance.response.200.result.rollback`; object, required, nullable)
    - `error` (`wor-describe-workflow-instance.response.200.result.rollback.error`; object, required, nullable)
      - `message` (`wor-describe-workflow-instance.response.200.result.rollback.error.message`; string, required)
      - `name` (`wor-describe-workflow-instance.response.200.result.rollback.error.name`; string, required)
    - `outcome` (`wor-describe-workflow-instance.response.200.result.rollback.outcome`; string, required)
      - one of `"complete"`, `"failed"`
  - `start` (`wor-describe-workflow-instance.response.200.result.start`; string, required, nullable)
    - format: `date-time`
  - `status` (`wor-describe-workflow-instance.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"paused"`, `"errored"`, `"terminated"`, `"complete"`, `"waitingForPause"`, `"waiting"`, `"rollingBack"`
  - `step_count` (`wor-describe-workflow-instance.response.200.result.step_count`; integer, required)
    - maximum: `9007199254740991` · minimum: `-9007199254740991`
  - `steps` (`wor-describe-workflow-instance.response.200.result.steps`; array\<any of\>, required)
    - any of the following:
      - `object`
        - `attempts` (`wor-describe-workflow-instance.response.200.result.steps.1.attempts`; array of object, required)
          - `end` (`wor-describe-workflow-instance.response.200.result.steps.1.attempts.end`; string, required, nullable)
            - format: `date-time`
          - `error` (`wor-describe-workflow-instance.response.200.result.steps.1.attempts.error`; object, required, nullable)
            - `message` (`wor-describe-workflow-instance.response.200.result.steps.1.attempts.error.message`; string, required)
            - `name` (`wor-describe-workflow-instance.response.200.result.steps.1.attempts.error.name`; string, required)
          - `start` (`wor-describe-workflow-instance.response.200.result.steps.1.attempts.start`; string, required)
            - format: `date-time`
          - `success` (`wor-describe-workflow-instance.response.200.result.steps.1.attempts.success`; boolean, required, nullable)
        - `config` (`wor-describe-workflow-instance.response.200.result.steps.1.config`; object, required)
          - `retries` (`wor-describe-workflow-instance.response.200.result.steps.1.config.retries`; object, required)
            - `delay` (`wor-describe-workflow-instance.response.200.result.steps.1.config.retries.delay`; any of, required) — Specifies the delay duration. The value '[dynamic]' means that a user-supplied function computes the delay.
              - any of the following: `string`, `number`
            - `limit` (`wor-describe-workflow-instance.response.200.result.steps.1.config.retries.limit`; number, required)
            - `backoff` (`wor-describe-workflow-instance.response.200.result.steps.1.config.retries.backoff`; string, optional)
              - one of `"constant"`, `"linear"`, `"exponential"`
          - `timeout` (`wor-describe-workflow-instance.response.200.result.steps.1.config.timeout`; any of, required) — Specifies the timeout duration.
            - any of the following: `string`, `number`
          - `sensitive` (`wor-describe-workflow-instance.response.200.result.steps.1.config.sensitive`; string, optional) — When set to 'output', step output is redacted from log and step output responses.
            - one of `"output"`
        - `end` (`wor-describe-workflow-instance.response.200.result.steps.1.end`; string, required, nullable)
          - format: `date-time`
        - `name` (`wor-describe-workflow-instance.response.200.result.steps.1.name`; string, required)
        - `output` (`wor-describe-workflow-instance.response.200.result.steps.1.output`; string, required, nullable)
        - `start` (`wor-describe-workflow-instance.response.200.result.steps.1.start`; string, required)
          - format: `date-time`
        - `success` (`wor-describe-workflow-instance.response.200.result.steps.1.success`; boolean, required, nullable)
        - `type` (`wor-describe-workflow-instance.response.200.result.steps.1.type`; string, required)
          - one of `"step"`, `"rollback"`
      - `object`
        - `end` (`wor-describe-workflow-instance.response.200.result.steps.2.end`; string, required)
          - format: `date-time`
        - `error` (`wor-describe-workflow-instance.response.200.result.steps.2.error`; object, required, nullable)
          - `message` (`wor-describe-workflow-instance.response.200.result.steps.2.error.message`; string, required)
          - `name` (`wor-describe-workflow-instance.response.200.result.steps.2.error.name`; string, required)
        - `finished` (`wor-describe-workflow-instance.response.200.result.steps.2.finished`; boolean, required)
        - `name` (`wor-describe-workflow-instance.response.200.result.steps.2.name`; string, required)
        - `start` (`wor-describe-workflow-instance.response.200.result.steps.2.start`; string, required)
          - format: `date-time`
        - `type` (`wor-describe-workflow-instance.response.200.result.steps.2.type`; string, required)
          - one of `"sleep"`
      - `object`
        - `trigger` (`wor-describe-workflow-instance.response.200.result.steps.3.trigger`; object, required)
          - `source` (`wor-describe-workflow-instance.response.200.result.steps.3.trigger.source`; string, required)
        - `type` (`wor-describe-workflow-instance.response.200.result.steps.3.type`; string, required)
          - one of `"termination"`
      - `object`
        - `error` (`wor-describe-workflow-instance.response.200.result.steps.4.error`; object, required, nullable)
          - `message` (`wor-describe-workflow-instance.response.200.result.steps.4.error.message`; string, required)
          - `name` (`wor-describe-workflow-instance.response.200.result.steps.4.error.name`; string, required)
        - `finished` (`wor-describe-workflow-instance.response.200.result.steps.4.finished`; boolean, required)
        - `name` (`wor-describe-workflow-instance.response.200.result.steps.4.name`; string, required)
        - `start` (`wor-describe-workflow-instance.response.200.result.steps.4.start`; string, required)
          - format: `date-time`
        - `type` (`wor-describe-workflow-instance.response.200.result.steps.4.type`; string, required)
          - one of `"waitForEvent"`
        - `end` (`wor-describe-workflow-instance.response.200.result.steps.4.end`; string, optional)
          - format: `date-time`
        - `event_type` (`wor-describe-workflow-instance.response.200.result.steps.4.event_type`; string, optional)
        - `output` (`wor-describe-workflow-instance.response.200.result.steps.4.output`; string, optional)
  - `success` (`wor-describe-workflow-instance.response.200.result.success`; boolean, required, nullable)
  - `trigger` (`wor-describe-workflow-instance.response.200.result.trigger`; object, required)
    - `source` (`wor-describe-workflow-instance.response.200.result.trigger.source`; string, required)
      - one of `"unknown"`, `"api"`, `"binding"`, `"event"`, `"cron"`
    - `event` (`wor-describe-workflow-instance.response.200.result.trigger.event`; object, optional) — Describes the event that created the instance, for an event trigger.
      - `source` (`wor-describe-workflow-instance.response.200.result.trigger.event.source`; map of any of, required) — Lists the fields of the event source that trigger filters match on, named as in trigger filters.
        - example: `{"namespace":"default","repo_name":"my-repo"}`
      - `type` (`wor-describe-workflow-instance.response.200.result.trigger.event.type`; string, required) — Specifies the type of the event that created the instance.
        - maxLength: `128` · example: `"cf.artifacts.repo.pushed"`
  - `versionId` (`wor-describe-workflow-instance.response.200.result.versionId`; string, required)
    - format: `uuid`
  - `schedule` (`wor-describe-workflow-instance.response.200.result.schedule`; object, optional)
    - `cron` (`wor-describe-workflow-instance.response.200.result.schedule.cron`; string, required)
    - `scheduledTime` (`wor-describe-workflow-instance.response.200.result.schedule.scheduledTime`; number, required)
- `success` (`wor-describe-workflow-instance.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-describe-workflow-instance.response.200.result_info`; object, optional)
  - `count` (`wor-describe-workflow-instance.response.200.result_info.count`; number, required)
  - `per_page` (`wor-describe-workflow-instance.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-describe-workflow-instance.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-describe-workflow-instance.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-describe-workflow-instance.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-describe-workflow-instance.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-describe-workflow-instance.response.400.errors`; array of object, required)
  - `code` (`wor-describe-workflow-instance.response.400.errors.code`; number, required)
  - `message` (`wor-describe-workflow-instance.response.400.errors.message`; string, required)
- `messages` (`wor-describe-workflow-instance.response.400.messages`; array of string, required)
- `result` (`wor-describe-workflow-instance.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-describe-workflow-instance.response.400.success`; boolean, required)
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

- `errors` (`wor-describe-workflow-instance.response.404.errors`; array of object, required)
  - `code` (`wor-describe-workflow-instance.response.404.errors.code`; number, required)
  - `message` (`wor-describe-workflow-instance.response.404.errors.message`; string, required)
- `messages` (`wor-describe-workflow-instance.response.404.messages`; array of string, required)
- `result` (`wor-describe-workflow-instance.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-describe-workflow-instance.response.404.success`; boolean, required)
  - one of `false`

### 429

Too many lookups for instances that do not exist. Retry after the number of seconds in the Retry-After header.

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

- `errors` (`wor-describe-workflow-instance.response.429.errors`; array of object, required)
  - `code` (`wor-describe-workflow-instance.response.429.errors.code`; number, required)
  - `message` (`wor-describe-workflow-instance.response.429.errors.message`; string, required)
- `messages` (`wor-describe-workflow-instance.response.429.messages`; array of string, required)
- `result` (`wor-describe-workflow-instance.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-describe-workflow-instance.response.429.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/methods/get/index.md
