---
title: "Push Message Batch"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Push Message Batch

Path: API Reference › Queues › Messages

`POST /accounts/{account_id}/queues/{queue_id}/messages/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/messages/batch`

Pushes a batch of messages to a Queue.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-push-messages.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-push-messages.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `delay_seconds` (`queues-push-messages.delay_seconds`; number, optional) — The number of seconds to wait for attempting to deliver this batch to consumers
  - example: `"text"`
- `messages` (`queues-push-messages.messages`; array of mq\_queue-message, optional)
  - `delay_seconds` (`queues-push-messages.messages.delay_seconds`; number, optional) — The number of seconds to wait for attempting to deliver this message to consumers
    - example: `"text"`
  - and one of the following:
    - `mq_queue-message-text`
      - `body` (`mq_queue-message-text.body`; string, optional)
      - `content_type` (`mq_queue-message-text.content_type`; string, optional)
        - one of `"text"`
    - `mq_queue-message-json`
      - `body` (`mq_queue-message-json.body`; object, optional)
      - `content_type` (`mq_queue-message-json.content_type`; string, optional)
        - one of `"json"`

## Example request

```json
{
  "delay_seconds": "text",
  "messages": [
    {
      "delay_seconds": "text",
      "body": "string",
      "content_type": "text"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf queues messages bulk-push \
    --queue-id <queue-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/messages/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"delay_seconds":"text"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.queues.messages.bulkPush('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.metadata);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.queues.messages.bulk_push(
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.metadata)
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
  response, err := client.Queues.Messages.BulkPush(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.MessageBulkPushParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Metadata)
}

```

## Responses

### 200

Successful batch ingestion.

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
    "metadata": {
      "metrics": {
        "backlog_bytes": 1024,
        "backlog_count": 5,
        "oldest_message_timestamp_ms": 1710950954154
      }
    }
  }
}
```

- `errors` (`queues-push-messages.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-push-messages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-push-messages.response.200.errors.message`; string, required)
- `messages` (`queues-push-messages.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-push-messages.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-push-messages.response.200.result`; object, optional)
  - `metadata` (`queues-push-messages.response.200.result.metadata`; object, optional)
    - `metrics` (`queues-push-messages.response.200.result.metadata.metrics`; object, optional) — Best-effort metrics for the queue. Values may be approximate due to the distributed nature of queues.
      - `backlog_bytes` (`queues-push-messages.response.200.result.metadata.metrics.backlog_bytes`; number, required) — The size in bytes of unacknowledged messages in the queue.
        - example: `1024`
      - `backlog_count` (`queues-push-messages.response.200.result.metadata.metrics.backlog_count`; number, required) — The number of unacknowledged messages in the queue.
        - example: `5`
      - `oldest_message_timestamp_ms` (`queues-push-messages.response.200.result.metadata.metrics.oldest_message_timestamp_ms`; number, required) — Unix timestamp in milliseconds of the oldest unacknowledged message in the queue. Returns 0 if unknown.
        - example: `1710950954154`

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

- `errors` (`queues-push-messages.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-push-messages.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-push-messages.response.4XX.errors.message`; string, required)
- `messages` (`queues-push-messages.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-push-messages.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/messages/methods/bulk-push/index.md
