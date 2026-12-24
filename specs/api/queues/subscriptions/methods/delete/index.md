---
title: "Delete Event Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Event Subscription

Path: API Reference › Queues › Subscriptions

`DELETE /accounts/{account_id}/event_subscriptions/subscriptions/{subscription_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/event_subscriptions/subscriptions/{subscription_id}`

Deletes an existing Queue event subscription.

Accepted token permissions (at least one required): `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`subscriptions-delete.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `subscription_id` (`subscriptions-delete.path.subscription_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf queues subscriptions delete <subscription-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/event_subscriptions/subscriptions/$SUBSCRIPTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subscription = await client.queues.subscriptions.delete('023e105f4ecef8ad9ca31a8372d0c353', {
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
subscription = client.queues.subscriptions.delete(
    subscription_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  subscription, err := client.Queues.Subscriptions.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.SubscriptionDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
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

- `errors` (`subscriptions-delete.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`subscriptions-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`subscriptions-delete.response.200.errors.message`; string, required)
- `messages` (`subscriptions-delete.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`subscriptions-delete.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`subscriptions-delete.response.200.result`; object, optional)
  - `created_at` (`subscriptions-delete.response.200.result.created_at`; string, required) — When the subscription was created
    - format: `date-time`
  - `destination` (`subscriptions-delete.response.200.result.destination`; mq\_event-destination, required) — Destination configuration for the subscription
    - one of the following:
      - `mq_event-destination-queue`
        - `queue_id` (`mq_event-destination-queue.queue_id`; string, required) — ID of the target queue
        - `type` (`mq_event-destination-queue.type`; string, required) — Type of destination
          - one of `"queues.queue"`
  - `enabled` (`subscriptions-delete.response.200.result.enabled`; boolean, required) — Whether the subscription is active
  - `events` (`subscriptions-delete.response.200.result.events`; array of string, required) — List of event types this subscription handles
  - `id` (`subscriptions-delete.response.200.result.id`; string, required) — Unique identifier for the subscription
  - `modified_at` (`subscriptions-delete.response.200.result.modified_at`; string, required) — When the subscription was last modified
    - format: `date-time`
  - `name` (`subscriptions-delete.response.200.result.name`; string, required) — Name of the subscription
  - `source` (`subscriptions-delete.response.200.result.source`; mq\_event-source, required) — Source configuration for the subscription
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

### 4XX

Failure response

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

- `errors` (`subscriptions-delete.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`subscriptions-delete.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`subscriptions-delete.response.4XX.errors.message`; string, required)
- `messages` (`subscriptions-delete.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`subscriptions-delete.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/subscriptions/methods/delete/index.md
