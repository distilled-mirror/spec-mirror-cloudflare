---
title: "Delete Queue"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Queue

Path: API Reference › Queues

`DELETE /accounts/{account_id}/queues/{queue_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/queues/{queue_id}`

Deletes a Queue.

Accepted token permissions (at least one required): `Workers Admin`, `Queues Write`, `Workers Scripts Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `queue_id` (`queues-delete.path.queue_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`queues-delete.path.account_id`; string, required) — A Resource identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf queues delete <queue-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/queues/$QUEUE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const queue = await client.queues.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(queue.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
queue = client.queues.delete(
    queue_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(queue.errors)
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
  queue, err := client.Queues.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    queues.QueueDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", queue.Errors)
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

Successful delete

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
  "success": true
}
```

- `errors` (`queues-delete.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-delete.response.200.errors.message`; string, required)
- `messages` (`queues-delete.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-delete.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`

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

- `errors` (`queues-delete.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`queues-delete.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`queues-delete.response.4XX.errors.message`; string, required)
- `messages` (`queues-delete.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`queues-delete.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/queues/methods/delete/index.md
