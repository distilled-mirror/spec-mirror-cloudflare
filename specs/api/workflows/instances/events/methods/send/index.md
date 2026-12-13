---
title: "Send event to instance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Send event to instance

Path: API Reference › Workflows › Instances › Events

`POST /accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}/events/{event_type}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workflows/{workflow_name}/instances/{instance_id}/events/{event_type}`

Sends an event to a running workflow instance to trigger state transitions.

Accepted token permissions (at least one required): `Workers Admin`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `workflow_name` (`wor-send-event-workflow-instance.path.workflow_name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `instance_id` (`wor-send-event-workflow-instance.path.instance_id`; string, required) — Instance identifier. User-created instances match `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$` (max 100 characters); cron-triggered instances can use a longer, system-generated id derived from the cron expression.
  - maxLength: `271` · minLength: `1`
- `event_type` (`wor-send-event-workflow-instance.path.event_type`; string, required)
  - maxLength: `100` · minLength: `1` · pattern: `^[a-zA-Z0-9_][a-zA-Z0-9-_]*$`
- `account_id` (`wor-send-event-workflow-instance.path.account_id`; string, required)

## Request body

_Required._

## Example request

```json
{}
```

## Code samples

### cf CLI

```cf
cf workflows instances events send <event-type> \
    --workflow-name <workflow-name> \
    --instance-id <instance-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workflows/$WORKFLOW_NAME/instances/$INSTANCE_ID/events/$EVENT_TYPE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const event = await client.workflows.instances.events.create('x', {
  account_id: 'account_id',
  workflow_name: 'x',
  instance_id: 'x',
  body: {},
});

console.log(event.instanceId);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
event = client.workflows.instances.events.create(
    event_type="x",
    account_id="account_id",
    workflow_name="x",
    instance_id="x",
    body={},
)
print(event.instance_id)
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
  event, err := client.Workflows.Instances.Events.New(
    context.TODO(),
    "x",
    "x",
    "x",
    workflows.InstanceEventNewParams{
      AccountID: cloudflare.F("account_id"),
      Body: map[string]interface{}{
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", event.InstanceID)
}

```

## Responses

### 200

Send an event to an instance.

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
    "instanceId": "string",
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

- `errors` (`wor-send-event-workflow-instance.response.200.errors`; array of object, required)
  - `code` (`wor-send-event-workflow-instance.response.200.errors.code`; number, required)
  - `message` (`wor-send-event-workflow-instance.response.200.errors.message`; string, required)
- `messages` (`wor-send-event-workflow-instance.response.200.messages`; array of object, required)
  - `code` (`wor-send-event-workflow-instance.response.200.messages.code`; number, required)
  - `message` (`wor-send-event-workflow-instance.response.200.messages.message`; string, required)
- `result` (`wor-send-event-workflow-instance.response.200.result`; object, required)
  - `instanceId` (`wor-send-event-workflow-instance.response.200.result.instanceId`; string, required)
  - `timestamp` (`wor-send-event-workflow-instance.response.200.result.timestamp`; string, required) — Accepts ISO 8601 with no timezone offsets and in UTC.
    - format: `date-time`
- `success` (`wor-send-event-workflow-instance.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`wor-send-event-workflow-instance.response.200.result_info`; object, optional)
  - `count` (`wor-send-event-workflow-instance.response.200.result_info.count`; number, required)
  - `per_page` (`wor-send-event-workflow-instance.response.200.result_info.per_page`; number, required)
  - `total_count` (`wor-send-event-workflow-instance.response.200.result_info.total_count`; number, required)
  - `cursor` (`wor-send-event-workflow-instance.response.200.result_info.cursor`; string, optional)
  - `page` (`wor-send-event-workflow-instance.response.200.result_info.page`; number, optional)
  - `total_pages` (`wor-send-event-workflow-instance.response.200.result_info.total_pages`; number, optional)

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

- `errors` (`wor-send-event-workflow-instance.response.400.errors`; array of object, required)
  - `code` (`wor-send-event-workflow-instance.response.400.errors.code`; number, required)
  - `message` (`wor-send-event-workflow-instance.response.400.errors.message`; string, required)
- `messages` (`wor-send-event-workflow-instance.response.400.messages`; array of string, required)
- `result` (`wor-send-event-workflow-instance.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-send-event-workflow-instance.response.400.success`; boolean, required)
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

- `errors` (`wor-send-event-workflow-instance.response.404.errors`; array of object, required)
  - `code` (`wor-send-event-workflow-instance.response.404.errors.code`; number, required)
  - `message` (`wor-send-event-workflow-instance.response.404.errors.message`; string, required)
- `messages` (`wor-send-event-workflow-instance.response.404.messages`; array of string, required)
- `result` (`wor-send-event-workflow-instance.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`wor-send-event-workflow-instance.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/workflows/instances/events/methods/send/index.md
