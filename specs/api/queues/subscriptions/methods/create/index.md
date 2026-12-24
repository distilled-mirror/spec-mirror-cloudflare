---
title: "Create Event Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Event Subscription

Path: API Reference › Queues › Subscriptions

`POST /accounts/{account_id}/event_subscriptions/subscriptions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/event_subscriptions/subscriptions`

Creates an event subscription for a Queue.

Accepted token permissions (at least one required): `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`subscriptions-create.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `destination` (`subscriptions-create.destination`; mq\_event-destination, optional) — Destination configuration for the subscription
  - one of the following:
    - `mq_event-destination-queue`
      - `queue_id` (`mq_event-destination-queue.queue_id`; string, required) — ID of the target queue
      - `type` (`mq_event-destination-queue.type`; string, required) — Type of destination
        - one of `"queues.queue"`
- `enabled` (`subscriptions-create.enabled`; boolean, optional) — Whether the subscription is active
- `events` (`subscriptions-create.events`; array of string, optional) — List of event types this subscription handles
- `name` (`subscriptions-create.name`; string, optional) — Name of the subscription
- `source` (`subscriptions-create.source`; mq\_event-source, optional) — Source configuration for the subscription
  - one of the following:
    - `mq_event-source-browser-run`
      - `type` (`mq_event-source-browser-run.type`; string, required)
        - one of `"browserRun"`
    - `mq_event-source-images`
      - `type` (`mq_event-source-images.type`; string, optional) — Type of source
        - one of `"images"`
    - `mq_event-source-kv`
      - `type` (`mq_event-source-kv.type`; string, optional) — Type of source
        - one of `"kv"`
    - `mq_event-source-r2`
      - `type` (`mq_event-source-r2.type`; string, optional) — Type of source
        - one of `"r2"`
    - `mq_event-source-super-slurper`
      - `type` (`mq_event-source-super-slurper.type`; string, optional) — Type of source
        - one of `"superSlurper"`
    - `mq_event-source-vectorize`
      - `type` (`mq_event-source-vectorize.type`; string, optional) — Type of source
        - one of `"vectorize"`
    - `mq_event-source-workers-ai-model`
      - `model_name` (`mq_event-source-workers-ai-model.model_name`; string, optional) — Name of the Workers AI model
      - `type` (`mq_event-source-workers-ai-model.type`; string, optional) — Type of source
        - one of `"workersAi.model"`
    - `mq_event-source-workers-builds-worker`
      - `type` (`mq_event-source-workers-builds-worker.type`; string, optional) — Type of source
        - one of `"workersBuilds.worker"`
      - `worker_name` (`mq_event-source-workers-builds-worker.worker_name`; string, optional) — Name of the worker
    - `mq_event-source-workers-script`
      - `script_tag` (`mq_event-source-workers-script.script_tag`; string, optional) — Tag of the Worker script
      - `type` (`mq_event-source-workers-script.type`; string, optional) — Type of source
        - one of `"workers.script"`
    - `mq_event-source-workflows-workflow`
      - `type` (`mq_event-source-workflows-workflow.type`; string, optional) — Type of source
        - one of `"workflows.workflow"`
      - `workflow_name` (`mq_event-source-workflows-workflow.workflow_name`; string, optional) — Name of the workflow

## Example request

```json
{
  "destination": {
    "queue_id": "string",
    "type": "queues.queue"
  },
  "enabled": true,
  "events": [
    "string"
  ],
  "name": "string",
  "source": {
    "type": "browserRun"
  }
}
```

## Code samples

### cf CLI

```cf
cf queues subscriptions create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/event_subscriptions/subscriptions \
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

const subscription = await client.queues.subscriptions.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(subscription.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subscription = client.queues.subscriptions.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(subscription.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/queues"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  subscription, err := client.Queues.Subscriptions.New(context.TODO(), queues.SubscriptionNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subscription.ID)
}

```

## Responses

### 200

Successfully created event subscription

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "destination": {
      "queue_id": "string",
      "type": "queues.queue"
    },
    "enabled": true,
    "events": [
      "string"
    ],
    "id": "string",
    "modified_at": "2019-08-24T14:15:22Z",
    "name": "string",
    "source": {
      "type": "browserRun"
    }
  }
}
```

- `errors` (`subscriptions-create.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`subscriptions-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`subscriptions-create.response.200.errors.message`; string, required)
- `messages` (`subscriptions-create.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`subscriptions-create.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`subscriptions-create.response.200.result`; object, optional)
  - `created_at` (`subscriptions-create.response.200.result.created_at`; string, required) — When the subscription was created
    - format: `date-time`
  - `destination` (`subscriptions-create.response.200.result.destination`; mq\_event-destination, required) — Destination configuration for the subscription
    - one of the following:
      - `mq_event-destination-queue`
        - `queue_id` (`mq_event-destination-queue.queue_id`; string, required) — ID of the target queue
        - `type` (`mq_event-destination-queue.type`; string, required) — Type of destination
          - one of `"queues.queue"`
  - `enabled` (`subscriptions-create.response.200.result.enabled`; boolean, required) — Whether the subscription is active
  - `events` (`subscriptions-create.response.200.result.events`; array of string, required) — List of event types this subscription handles
  - `id` (`subscriptions-create.response.200.result.id`; string, required) — Unique identifier for the subscription
  - `modified_at` (`subscriptions-create.response.200.result.modified_at`; string, required) — When the subscription was last modified
    - format: `date-time`
  - `name` (`subscriptions-create.response.200.result.name`; string, required) — Name of the subscription
  - `source` (`subscriptions-create.response.200.result.source`; mq\_event-source, required) — Source configuration for the subscription
    - one of the following:
      - `mq_event-source-browser-run`
        - `type` (`mq_event-source-browser-run.type`; string, required)
          - one of `"browserRun"`
      - `mq_event-source-images`
        - `type` (`mq_event-source-images.type`; string, optional) — Type of source
          - one of `"images"`
      - `mq_event-source-kv`
        - `type` (`mq_event-source-kv.type`; string, optional) — Type of source
          - one of `"kv"`
      - `mq_event-source-r2`
        - `type` (`mq_event-source-r2.type`; string, optional) — Type of source
          - one of `"r2"`
      - `mq_event-source-super-slurper`
        - `type` (`mq_event-source-super-slurper.type`; string, optional) — Type of source
          - one of `"superSlurper"`
      - `mq_event-source-vectorize`
        - `type` (`mq_event-source-vectorize.type`; string, optional) — Type of source
          - one of `"vectorize"`
      - `mq_event-source-workers-ai-model`
        - `model_name` (`mq_event-source-workers-ai-model.model_name`; string, optional) — Name of the Workers AI model
        - `type` (`mq_event-source-workers-ai-model.type`; string, optional) — Type of source
          - one of `"workersAi.model"`
      - `mq_event-source-workers-builds-worker`
        - `type` (`mq_event-source-workers-builds-worker.type`; string, optional) — Type of source
          - one of `"workersBuilds.worker"`
        - `worker_name` (`mq_event-source-workers-builds-worker.worker_name`; string, optional) — Name of the worker
      - `mq_event-source-workers-script`
        - `script_tag` (`mq_event-source-workers-script.script_tag`; string, optional) — Tag of the Worker script
        - `type` (`mq_event-source-workers-script.type`; string, optional) — Type of source
          - one of `"workers.script"`
      - `mq_event-source-workflows-workflow`
        - `type` (`mq_event-source-workflows-workflow.type`; string, optional) — Type of source
          - one of `"workflows.workflow"`
        - `workflow_name` (`mq_event-source-workflows-workflow.workflow_name`; string, optional) — Name of the workflow

### 400

Invalid request body or validation errors

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`subscriptions-create.response.400.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`subscriptions-create.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`subscriptions-create.response.400.errors.message`; string, required)
- `messages` (`subscriptions-create.response.400.messages`; array of string, optional)
  - example: `[]`
- `success` (`subscriptions-create.response.400.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`

### 404

Queue does not exist or resource not found on source

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`subscriptions-create.response.404.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`subscriptions-create.response.404.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`subscriptions-create.response.404.errors.message`; string, required)
- `messages` (`subscriptions-create.response.404.messages`; array of string, optional)
  - example: `[]`
- `success` (`subscriptions-create.response.404.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`

### 405

Multiple subscriptions on same resource not supported

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`subscriptions-create.response.405.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`subscriptions-create.response.405.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`subscriptions-create.response.405.errors.message`; string, required)
- `messages` (`subscriptions-create.response.405.messages`; array of string, optional)
  - example: `[]`
- `success` (`subscriptions-create.response.405.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/subscriptions/methods/create/index.md
