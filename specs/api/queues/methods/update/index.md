---
title: "Update Queue"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Queue

Path: API Reference › Queues

`PUT /accounts/{account_id}/queues/{queue_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}`

Replaces a Queue's configuration with the supplied configuration. This endpoint does not support partial updates.

Accepted token permissions (at least one required): `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-update.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-update.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `jurisdiction` (`queues-update.jurisdiction`; string, optional)
  - one of `"eu"`, `"us"`, `"fedramp"` · example: `"eu"`
- `queue_name` (`queues-update.queue_name`; string, optional)
  - example: `"example-queue"`
- `settings` (`queues-update.settings`; object, optional) — Delivery and message retention settings for the queue.
  - `delivery_delay` (`queues-update.settings.delivery_delay`; integer, optional) — Number of seconds to delay delivery of all messages to consumers.
    - maximum: `86400` · minimum: `0` · example: `5`
  - `delivery_paused` (`queues-update.settings.delivery_paused`; boolean, optional) — Indicates if this queue will attempt delivery of messages to any attached consumers.
    - example: `false`
  - `message_retention_period` (`queues-update.settings.message_retention_period`; integer, optional) — Number of seconds to retain unconsumed messages before they expire. The maximum is 86400 seconds (24 hours) on the Workers Free plan.
    - maximum: `1209600` · minimum: `60` · example: `345600`

## Example request

```json
{
  "jurisdiction": "eu",
  "queue_name": "example-queue",
  "settings": {
    "delivery_delay": 5,
    "delivery_paused": false,
    "message_retention_period": 345600
  }
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"jurisdiction":"eu","queue_name":"example-queue"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const queue = await client.queues.update('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(queue.queue_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
queue = client.queues.update(
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(queue.queue_id)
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
  queue, err := client.Queues.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.QueueUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", queue.QueueID)
}

```

### Terraform

```terraform
resource "cloudflare_queue" "example_queue" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  queue_name = "example-queue"
  jurisdiction = "eu"
}

# Import an existing cloudflare_queue:
# terraform import cloudflare_queue.example '<account_id>/<queue_id>'
```

## Responses

### 200

Updated Queue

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
    "consumers": [
      {
        "consumer_id": "023e105f4ecef8ad9ca31a8372d0c353",
        "created_on": "2019-08-24T14:15:22Z",
        "dead_letter_queue": "string",
        "queue_name": "example-queue",
        "script_name": "my-consumer-worker",
        "settings": {
          "batch_size": 50,
          "max_concurrency": 10,
          "max_retries": 3,
          "max_wait_time_ms": 5000,
          "retry_delay": 10
        },
        "type": "worker"
      }
    ],
    "consumers_total_count": 0,
    "created_on": "string",
    "jurisdiction": "eu",
    "modified_on": "string",
    "producers": [
      {
        "script": "string",
        "type": "worker"
      }
    ],
    "producers_total_count": 0,
    "queue_id": "string",
    "queue_name": "example-queue",
    "settings": {
      "delivery_delay": 5,
      "delivery_paused": false,
      "message_retention_period": 345600
    }
  }
}
```

- `errors` (`queues-update.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-update.response.200.errors.message`; string, required)
- `messages` (`queues-update.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-update.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-update.response.200.result`; object, optional)
  - `consumers` (`queues-update.response.200.result.consumers`; array of mq\_consumer-response, optional)
    - every option has:
      - `consumer_id` (`<option>.consumer_id`; string, optional) — A Resource identifier.
        - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `created_on` (`<option>.created_on`; string, optional)
        - format: `date-time`
      - `dead_letter_queue` (`<option>.dead_letter_queue`; string, optional) — Name of the dead letter queue, or empty string if not configured
      - `queue_name` (`<option>.queue_name`; string, optional)
        - example: `"example-queue"`
    - one of the following, each adding:
      - `mq_http-consumer-response` (`http_pull`)
        - `settings` (`mq_http-consumer-response.settings`; object, optional)
          - `batch_size` (`mq_http-consumer-response.settings.batch_size`; number, optional) — The maximum number of messages to include in a batch.
            - example: `50`
          - `max_retries` (`mq_http-consumer-response.settings.max_retries`; number, optional) — The maximum number of retries
            - example: `3`
          - `retry_delay` (`mq_http-consumer-response.settings.retry_delay`; number, optional) — The number of seconds to delay before making the message available for another attempt.
            - example: `10`
          - `visibility_timeout_ms` (`mq_http-consumer-response.settings.visibility_timeout_ms`; number, optional) — The number of milliseconds that a message is exclusively leased. After the timeout, the message becomes available for another attempt.
            - example: `6000`
        - `type` (`mq_http-consumer-response.type`; string, optional)
          - one of `"http_pull"`
      - `mq_worker-consumer-response` (`worker`)
        - `script_name` (`mq_worker-consumer-response.script_name`; string, optional) — Name of a Worker
          - example: `"my-consumer-worker"`
        - `settings` (`mq_worker-consumer-response.settings`; object, optional)
          - `batch_size` (`mq_worker-consumer-response.settings.batch_size`; number, optional) — The maximum number of messages to include in a batch.
            - example: `50`
          - `max_concurrency` (`mq_worker-consumer-response.settings.max_concurrency`; number, optional) — Maximum number of concurrent consumers that may consume from this Queue. Set to `null` to automatically opt in to the platform's maximum (recommended).
            - example: `10`
          - `max_retries` (`mq_worker-consumer-response.settings.max_retries`; number, optional) — The maximum number of retries
            - example: `3`
          - `max_wait_time_ms` (`mq_worker-consumer-response.settings.max_wait_time_ms`; number, optional) — The number of milliseconds to wait for a batch to fill up before attempting to deliver it
            - example: `5000`
          - `retry_delay` (`mq_worker-consumer-response.settings.retry_delay`; number, optional) — The number of seconds to delay before making the message available for another attempt.
            - example: `10`
        - `type` (`mq_worker-consumer-response.type`; string, optional)
          - one of `"worker"`
    - discriminator: `type`
  - `consumers_total_count` (`queues-update.response.200.result.consumers_total_count`; number, optional)
  - `created_on` (`queues-update.response.200.result.created_on`; string, optional)
  - `jurisdiction` (`queues-update.response.200.result.jurisdiction`; string, optional)
    - one of `"eu"`, `"us"`, `"fedramp"` · example: `"eu"`
  - `modified_on` (`queues-update.response.200.result.modified_on`; string, optional)
  - `producers` (`queues-update.response.200.result.producers`; array of mq\_producer, optional)
    - one of the following:
      - `mq_worker-producer`
        - `script` (`mq_worker-producer.script`; string, optional)
        - `type` (`mq_worker-producer.type`; string, optional)
          - one of `"worker"`
      - `mq_r2-producer`
        - `bucket_name` (`mq_r2-producer.bucket_name`; string, optional)
        - `type` (`mq_r2-producer.type`; string, optional)
          - one of `"r2_bucket"`
  - `producers_total_count` (`queues-update.response.200.result.producers_total_count`; number, optional)
  - `queue_id` (`queues-update.response.200.result.queue_id`; string, optional)
  - `queue_name` (`queues-update.response.200.result.queue_name`; string, optional)
    - example: `"example-queue"`
  - `settings` (`queues-update.response.200.result.settings`; object, optional) — Delivery and message retention settings for the queue.
    - `delivery_delay` (`queues-update.response.200.result.settings.delivery_delay`; integer, optional) — Number of seconds to delay delivery of all messages to consumers.
      - maximum: `86400` · minimum: `0` · example: `5`
    - `delivery_paused` (`queues-update.response.200.result.settings.delivery_paused`; boolean, optional) — Indicates if this queue will attempt delivery of messages to any attached consumers.
      - example: `false`
    - `message_retention_period` (`queues-update.response.200.result.settings.message_retention_period`; integer, optional) — Number of seconds to retain unconsumed messages before they expire. The maximum is 86400 seconds (24 hours) on the Workers Free plan.
      - maximum: `1209600` · minimum: `60` · example: `345600`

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

- `errors` (`queues-update.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-update.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-update.response.4XX.errors.message`; string, required)
- `messages` (`queues-update.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-update.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/methods/update/index.md
