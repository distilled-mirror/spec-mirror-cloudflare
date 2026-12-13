---
title: "Get Queue Consumer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Queue Consumer

Path: API Reference › Queues › Consumers

`GET /accounts/{account_id}/queues/{queue_id}/consumers/{consumer_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/consumers/{consumer_id}`

Returns a Queue consumer by identifier.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Queues Metadata Read`, `Queues Write`, `Queues Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `consumer_id` (`queues-get-consumer.path.consumer_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `queue_id` (`queues-get-consumer.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-get-consumer.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf queues consumers get <consumer-id> \
    --queue-id <queue-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/consumers/$CONSUMER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const consumer = await client.queues.consumers.get('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  queue_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(consumer);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
consumer = client.queues.consumers.get(
    consumer_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(consumer)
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
  consumer, err := client.Queues.Consumers.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.ConsumerGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", consumer)
}

```

### Terraform

```terraform
resource "cloudflare_queue_consumer" "example_queue_consumer" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  queue_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_name = "my-consumer-worker"
  type = "worker"
  dead_letter_queue = "example-queue"
  settings = {
    batch_size = 50
    max_concurrency = 10
    max_retries = 3
    max_wait_time_ms = 5000
    retry_delay = 10
  }
}

data "cloudflare_queue_consumer" "example_queue_consumer" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  queue_id = "023e105f4ecef8ad9ca31a8372d0c353"
  consumer_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Queue Consumer response.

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
}
```

- `errors` (`queues-get-consumer.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-get-consumer.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-get-consumer.response.200.errors.message`; string, required)
- `messages` (`queues-get-consumer.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-get-consumer.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-get-consumer.response.200.result`; mq\_consumer-response, optional) — Response body representing a consumer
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

### 4XX

Get Queue Consumer response failure.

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

- `errors` (`queues-get-consumer.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-get-consumer.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-get-consumer.response.4XX.errors.message`; string, required)
- `messages` (`queues-get-consumer.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-get-consumer.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/consumers/methods/get/index.md
