---
title: "Create Event Notification Rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Event Notification Rules

Path: API Reference › R2 › Buckets › Event Notifications

`PUT /accounts/{account_id}/event_notifications/r2/{bucket_name}/configuration/queues/{queue_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/event_notifications/r2/{bucket_name}/configuration/queues/{queue_id}`

Creates rules that send notifications for matching R2 object events to the specified Cloudflare Queue. Rules can filter objects by key prefix and suffix. New rules are added to any existing rules for the queue; a rule that overlaps an existing rule is rejected.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`r2-put-event-notification-config.path.queue_id`; string, required) — ID of the Cloudflare Queue that receives notifications for matching R2 object events.
  - maxLength: `32` · example: `"11111aa1-11aa-111a-a1a1-a1a111a11a11"`
- `bucket_name` (`r2-put-event-notification-config.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-put-event-notification-config.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-put-event-notification-config.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

_Required._

- `rules` (`r2-put-event-notification-config.rules`; array of object, required) — Array of rules to drive notifications.
  - `actions` (`r2-put-event-notification-config.rules.actions`; array of string, required) — Array of R2 object actions that will trigger notifications.
    - one of `"PutObject"`, `"CopyObject"`, `"DeleteObject"`, `"CompleteMultipartUpload"`, `"LifecycleDeletion"` · example: `["PutObject","CopyObject"]`
  - `description` (`r2-put-event-notification-config.rules.description`; string, optional) — A description that can be used to identify the event notification rule after creation.
    - example: `"Notifications from source bucket to queue"`
  - `prefix` (`r2-put-event-notification-config.rules.prefix`; string, optional) — Notifications will be sent only for objects with this prefix.
    - example: `"img/"`
  - `suffix` (`r2-put-event-notification-config.rules.suffix`; string, optional) — Notifications will be sent only for objects with this suffix.
    - example: `".jpeg"`

## Example request

```json
{
  "rules": [
    {
      "actions": [
        "PutObject",
        "CopyObject"
      ],
      "description": "Notifications from source bucket to queue",
      "prefix": "img/",
      "suffix": ".jpeg"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets event-notifications create <queue-id> \
    --bucket-name <bucket-name> \
    --rules <rules>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/event_notifications/r2/$BUCKET_NAME/configuration/queues/$QUEUE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"rules":[{"actions":["PutObject","CopyObject"]}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const eventNotification = await client.r2.buckets.eventNotifications.update('queue_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  bucket_name: 'example-bucket',
  rules: [{ actions: ['PutObject', 'CopyObject'] }],
});

console.log(eventNotification);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
event_notification = client.r2.buckets.event_notifications.update(
    queue_id="queue_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    bucket_name="example-bucket",
    rules=[{
        "actions": ["PutObject", "CopyObject"]
    }],
)
print(event_notification)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/r2"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  eventNotification, err := client.R2.Buckets.EventNotifications.Update(
    context.TODO(),
    "example-bucket",
    "queue_id",
    r2.BucketEventNotificationUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Rules: cloudflare.F([]r2.BucketEventNotificationUpdateParamsRule{r2.BucketEventNotificationUpdateParamsRule{
        Actions: cloudflare.F([]r2.BucketEventNotificationUpdateParamsRulesAction{r2.BucketEventNotificationUpdateParamsRulesActionPutObject, r2.BucketEventNotificationUpdateParamsRulesActionCopyObject}),
      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", eventNotification)
}

```

### Terraform

```terraform
resource "cloudflare_r2_bucket_event_notification" "example_r2_bucket_event_notification" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
  queue_id = "queue_id"
  rules = [{
    actions = ["PutObject", "CopyObject"]
    description = "Notifications from source bucket to queue"
    prefix = "img/"
    suffix = ".jpeg"
  }]
}
```

## Responses

### 200

Create Configuration response.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "success": true
}
```

- `errors` (`r2-put-event-notification-config.response.200.errors`; array of object, required)
  - `code` (`r2-put-event-notification-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-event-notification-config.response.200.errors.message`; string, required)
- `messages` (`r2-put-event-notification-config.response.200.messages`; array of string, required)
- `result` (`r2-put-event-notification-config.response.200.result`; object, required)
- `success` (`r2-put-event-notification-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Create Configuration failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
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

- `errors` (`r2-put-event-notification-config.response.4XX.errors`; array of object, required)
  - `code` (`r2-put-event-notification-config.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-event-notification-config.response.4XX.errors.message`; string, required)
- `messages` (`r2-put-event-notification-config.response.4XX.messages`; array of string, required)
- `result` (`r2-put-event-notification-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-put-event-notification-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/event-notifications/methods/create/index.md
