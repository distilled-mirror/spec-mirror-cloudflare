---
title: "List Queues"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Queues

Path: API Reference › Queues

`GET /accounts/{account_id}/queues`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues`

Returns the queues owned by an account.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Queues Metadata Read`, `Queues Write`, `Queues Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`queues-list.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`queues-list.query.page`; integer, optional) — Page number of queues, starting at 1.
  - minimum: `1` · default: `1`
- `per_page` (`queues-list.query.per_page`; integer, optional) — Number of queues per page. Takes precedence over the legacy perPage query parameter.
  - maximum: `500` · minimum: `1` · default: `100`
- `name` (`queues-list.query.name`; array of string, optional) — Filter queues by exact name. Repeat this parameter to match any of the supplied names.

## Code samples

### cf CLI

```cf
cf queues list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const queue of client.queues.list({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' })) {
  console.log(queue.queue_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.queues.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.queue_id)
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
  page, err := client.Queues.List(context.TODO(), queues.QueueListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_queues" "example_queues" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List of all Queues that belong to this account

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
  "result": [
    {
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
  ],
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  }
}
```

- `errors` (`queues-list.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-list.response.200.errors.message`; string, required)
- `messages` (`queues-list.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-list.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-list.response.200.result`; array of object, optional)
  - `consumers` (`queues-list.response.200.result.consumers`; array of mq\_consumer-response, optional)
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
  - `consumers_total_count` (`queues-list.response.200.result.consumers_total_count`; number, optional)
  - `created_on` (`queues-list.response.200.result.created_on`; string, optional)
  - `jurisdiction` (`queues-list.response.200.result.jurisdiction`; string, optional)
    - one of `"eu"`, `"us"`, `"fedramp"` · example: `"eu"`
  - `modified_on` (`queues-list.response.200.result.modified_on`; string, optional)
  - `producers` (`queues-list.response.200.result.producers`; array of mq\_producer, optional)
    - one of the following:
      - `mq_worker-producer`
        - `script` (`mq_worker-producer.script`; string, optional)
        - `type` (`mq_worker-producer.type`; string, optional)
          - one of `"worker"`
      - `mq_r2-producer`
        - `bucket_name` (`mq_r2-producer.bucket_name`; string, optional)
        - `type` (`mq_r2-producer.type`; string, optional)
          - one of `"r2_bucket"`
  - `producers_total_count` (`queues-list.response.200.result.producers_total_count`; number, optional)
  - `queue_id` (`queues-list.response.200.result.queue_id`; string, optional)
  - `queue_name` (`queues-list.response.200.result.queue_name`; string, optional)
    - example: `"example-queue"`
  - `settings` (`queues-list.response.200.result.settings`; object, optional) — Delivery and message retention settings for the queue.
    - `delivery_delay` (`queues-list.response.200.result.settings.delivery_delay`; integer, optional) — Number of seconds to delay delivery of all messages to consumers.
      - maximum: `86400` · minimum: `0` · example: `5`
    - `delivery_paused` (`queues-list.response.200.result.settings.delivery_paused`; boolean, optional) — Indicates if this queue will attempt delivery of messages to any attached consumers.
      - example: `false`
    - `message_retention_period` (`queues-list.response.200.result.settings.message_retention_period`; integer, optional) — Number of seconds to retain unconsumed messages before they expire. The maximum is 86400 seconds (24 hours) on the Workers Free plan.
      - maximum: `1209600` · minimum: `60` · example: `345600`
- `result_info` (`queues-list.response.200.result_info`; object, optional)
  - `count` (`queues-list.response.200.result_info.count`; number, optional) — Total number of queues
    - example: `1`
  - `page` (`queues-list.response.200.result_info.page`; number, optional) — Current page within paginated list of queues
    - example: `1`
  - `per_page` (`queues-list.response.200.result_info.per_page`; number, optional) — Number of queues per page
    - example: `20`
  - `total_count` (`queues-list.response.200.result_info.total_count`; number, optional) — Total queues available without any search parameters
    - example: `2000`
  - `total_pages` (`queues-list.response.200.result_info.total_pages`; number, optional) — Total pages available without any search parameters
    - example: `100`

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

- `errors` (`queues-list.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-list.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-list.response.4XX.errors.message`; string, required)
- `messages` (`queues-list.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-list.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/methods/list/index.md
