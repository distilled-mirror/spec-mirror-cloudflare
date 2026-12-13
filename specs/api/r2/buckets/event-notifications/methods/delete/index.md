---
title: "Delete Event Notification Rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Event Notification Rules

Path: API Reference › R2 › Buckets › Event Notifications

`DELETE /accounts/{account_id}/event_notifications/r2/{bucket_name}/configuration/queues/{queue_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/event_notifications/r2/{bucket_name}/configuration/queues/{queue_id}`

Deletes the specified event notification rules for an R2 bucket and Cloudflare Queue. Provide ruleIds in the request body to select rules. If no body is provided, all rules for that bucket and queue are deleted.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`r2-event-notification-delete-config.path.queue_id`; string, required) — ID of the Cloudflare Queue that receives notifications for matching R2 object events.
  - maxLength: `32` · example: `"11111aa1-11aa-111a-a1a1-a1a111a11a11"`
- `bucket_name` (`r2-event-notification-delete-config.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-event-notification-delete-config.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-event-notification-delete-config.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

- `ruleIds` (`r2-event-notification-delete-config.ruleIds`; array of string, optional) — Array of rule ids to delete.

## Example request

```json
{
  "ruleIds": [
    "string"
  ]
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets event-notifications delete <queue-id> \
    --bucket-name <bucket-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/event_notifications/r2/$BUCKET_NAME/configuration/queues/$QUEUE_ID \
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

const eventNotification = await client.r2.buckets.eventNotifications.delete('queue_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  bucket_name: 'example-bucket',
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
event_notification = client.r2.buckets.event_notifications.delete(
    queue_id="queue_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    bucket_name="example-bucket",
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
  eventNotification, err := client.R2.Buckets.EventNotifications.Delete(
    context.TODO(),
    "example-bucket",
    "queue_id",
    r2.BucketEventNotificationDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Delete Configuration response.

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

- `errors` (`r2-event-notification-delete-config.response.200.errors`; array of object, required)
  - `code` (`r2-event-notification-delete-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-event-notification-delete-config.response.200.errors.message`; string, required)
- `messages` (`r2-event-notification-delete-config.response.200.messages`; array of string, required)
- `result` (`r2-event-notification-delete-config.response.200.result`; object, required)
- `success` (`r2-event-notification-delete-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Delete Configuration failure.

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

- `errors` (`r2-event-notification-delete-config.response.4XX.errors`; array of object, required)
  - `code` (`r2-event-notification-delete-config.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-event-notification-delete-config.response.4XX.errors.message`; string, required)
- `messages` (`r2-event-notification-delete-config.response.4XX.messages`; array of string, required)
- `result` (`r2-event-notification-delete-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-event-notification-delete-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/event-notifications/methods/delete/index.md
