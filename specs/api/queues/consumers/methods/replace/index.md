---
title: "Update Queue Consumer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Queue Consumer

Path: API Reference › Queues › Consumers

`PUT /accounts/{account_id}/queues/{queue_id}/consumers/{consumer_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/consumers/{consumer_id}`

Replaces a Queue consumer, or creates it if it does not exist.

Accepted token permissions (at least one required): `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `consumer_id` (`queues-update-consumer.path.consumer_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `queue_id` (`queues-update-consumer.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-update-consumer.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Every option has:

- `dead_letter_queue` (`<option>.dead_letter_queue`; string, optional)
  - example: `"example-queue"`

One of the following, each adding:

- `mq_http-consumer-request` (`http_pull`)
  - `type` (`mq_http-consumer-request.type`; string, required)
    - one of `"http_pull"`
  - `settings` (`mq_http-consumer-request.settings`; object, optional)
    - `batch_size` (`mq_http-consumer-request.settings.batch_size`; number, optional) — The maximum number of messages to include in a batch.
      - example: `50`
    - `max_retries` (`mq_http-consumer-request.settings.max_retries`; number, optional) — The maximum number of retries
      - example: `3`
    - `retry_delay` (`mq_http-consumer-request.settings.retry_delay`; number, optional) — The number of seconds to delay before making the message available for another attempt.
      - example: `10`
    - `visibility_timeout_ms` (`mq_http-consumer-request.settings.visibility_timeout_ms`; number, optional) — The number of milliseconds that a message is exclusively leased. After the timeout, the message becomes available for another attempt.
      - example: `6000`
- `mq_worker-consumer-request` (`worker`)
  - `script_name` (`mq_worker-consumer-request.script_name`; string, required) — Name of a Worker
    - example: `"my-consumer-worker"`
  - `type` (`mq_worker-consumer-request.type`; string, required)
    - one of `"worker"`
  - `settings` (`mq_worker-consumer-request.settings`; object, optional)
    - `batch_size` (`mq_worker-consumer-request.settings.batch_size`; number, optional) — The maximum number of messages to include in a batch.
      - example: `50`
    - `max_concurrency` (`mq_worker-consumer-request.settings.max_concurrency`; number, optional) — Maximum number of concurrent consumers that may consume from this Queue. Set to `null` to automatically opt in to the platform's maximum (recommended).
      - example: `10`
    - `max_retries` (`mq_worker-consumer-request.settings.max_retries`; number, optional) — The maximum number of retries
      - example: `3`
    - `max_wait_time_ms` (`mq_worker-consumer-request.settings.max_wait_time_ms`; number, optional) — The number of milliseconds to wait for a batch to fill up before attempting to deliver it
      - example: `5000`
    - `retry_delay` (`mq_worker-consumer-request.settings.retry_delay`; number, optional) — The number of seconds to delay before making the message available for another attempt.
      - example: `10`

Discriminator: `type`

## Example request

```json
{
  "dead_letter_queue": "example-queue",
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
```

## Code samples

### cf CLI

```cf
cf queues consumers replace <consumer-id> \
    --queue-id <queue-id> \
    --type <type>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/consumers/$CONSUMER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"script_name":"my-consumer-worker","type":"worker"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const consumer = await client.queues.consumers.update('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  queue_id: '023e105f4ecef8ad9ca31a8372d0c353',
  script_name: 'my-consumer-worker',
  type: 'worker',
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
consumer = client.queues.consumers.update(
    consumer_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    script_name="my-consumer-worker",
    type="worker",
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
  consumer, err := client.Queues.Consumers.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.ConsumerUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: queues.ConsumerUpdateParamsBodyMqWorkerConsumerRequest{
        ScriptName: cloudflare.F("my-consumer-worker"),
        Type: cloudflare.F(queues.ConsumerUpdateParamsBodyMqWorkerConsumerRequestTypeWorker),
      },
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
```

## Responses

### 200

Update Queue Consumer response.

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

- `errors` (`queues-update-consumer.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-update-consumer.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-update-consumer.response.200.errors.message`; string, required)
- `messages` (`queues-update-consumer.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-update-consumer.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-update-consumer.response.200.result`; mq\_consumer-response, optional) — Response body representing a consumer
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

Update Queue Consumer response failure.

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

- `errors` (`queues-update-consumer.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-update-consumer.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-update-consumer.response.4XX.errors.message`; string, required)
- `messages` (`queues-update-consumer.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-update-consumer.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/consumers/methods/replace/index.md
