---
title: "Get Queue Metrics"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Queue Metrics

Path: API Reference › Queues › Metrics

`GET /accounts/{account_id}/queues/{queue_id}/metrics`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}/metrics`

Returns best-effort metrics for a Queue. Values may be approximate due to the distributed nature of Queues.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Queues Metadata Read`, `Queues Write`, `Queues Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-get-metrics.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-get-metrics.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf queues metrics get <queue-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID/metrics \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.queues.getMetrics('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.backlog_bytes);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.queues.get_metrics(
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.backlog_bytes)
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
  response, err := client.Queues.GetMetrics(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.QueueGetMetricsParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.BacklogBytes)
}

```

## Responses

### 200

Queue metrics.

#### Body (application/json)

- `errors` (`queues-get-metrics.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-get-metrics.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-get-metrics.response.200.errors.message`; string, required)
- `messages` (`queues-get-metrics.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-get-metrics.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`queues-get-metrics.response.200.result`; object, optional) — Best-effort metrics for the queue. Values may be approximate due to the distributed nature of queues.
  - `backlog_bytes` (`queues-get-metrics.response.200.result.backlog_bytes`; number, required) — The size in bytes of unacknowledged messages in the queue.
    - example: `1024`
  - `backlog_count` (`queues-get-metrics.response.200.result.backlog_count`; number, required) — The number of unacknowledged messages in the queue.
    - example: `5`
  - `oldest_message_timestamp_ms` (`queues-get-metrics.response.200.result.oldest_message_timestamp_ms`; number, required) — Unix timestamp in milliseconds of the oldest unacknowledged message in the queue. Returns 0 if unknown.
    - example: `1710950954154`

##### Example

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
    "backlog_bytes": 1024,
    "backlog_count": 5,
    "oldest_message_timestamp_ms": 1710950954154
  }
}
```

#### Body (text/event-stream)

- `backlog_bytes` (`queues-get-metrics.response.200.text-event-stream.backlog_bytes`; number, required) — The size in bytes of unacknowledged messages in the queue.
  - example: `1024`
- `backlog_count` (`queues-get-metrics.response.200.text-event-stream.backlog_count`; number, required) — The number of unacknowledged messages in the queue.
  - example: `5`
- `oldest_message_timestamp_ms` (`queues-get-metrics.response.200.text-event-stream.oldest_message_timestamp_ms`; number, required) — Unix timestamp in milliseconds of the oldest unacknowledged message in the queue. Returns 0 if unknown.
  - example: `1710950954154`

##### Example

```text
{
  "backlog_bytes": 1024,
  "backlog_count": 5,
  "oldest_message_timestamp_ms": 1710950954154
}
```

### 4XX

Failure response.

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

- `errors` (`queues-get-metrics.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-get-metrics.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-get-metrics.response.4XX.errors.message`; string, required)
- `messages` (`queues-get-metrics.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-get-metrics.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/metrics/methods/get/index.md
