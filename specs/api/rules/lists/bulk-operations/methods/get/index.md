---
title: "Get bulk operation status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get bulk operation status

Path: API Reference › Rules › Lists › Bulk Operations

`GET /accounts/{account_id}/rules/lists/bulk_operations/{operation_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rules/lists/bulk_operations/{operation_id}`

Gets the current status of an asynchronous operation on a list.

The `status` property can have one of the following values: `pending`, `running`, `completed`, or `failed`. If the status is `failed`, the `error` property will contain a message describing the error.

Accepted token permissions (at least one required): `Account Filter Lists Edit`, `Account Filter Lists Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `operation_id` (`lists-get-bulk-operation-status.path.operation_id`; string, required) — The unique operation ID of the asynchronous action.
  - example: `"4da8780eeb215e6cb7f48dd981c4ea02"`
- `account_id` (`lists-get-bulk-operation-status.path.account_id`; string, required) — The Account ID for this resource.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf rules lists bulk-operations get <operation-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rules/lists/bulk_operations/$OPERATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bulkOperation = await client.rules.lists.bulkOperations.get(
  '4da8780eeb215e6cb7f48dd981c4ea02',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(bulkOperation);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bulk_operation = client.rules.lists.bulk_operations.get(
    operation_id="4da8780eeb215e6cb7f48dd981c4ea02",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(bulk_operation)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rules"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  bulkOperation, err := client.Rules.Lists.BulkOperations.Get(
    context.TODO(),
    "4da8780eeb215e6cb7f48dd981c4ea02",
    rules.ListBulkOperationGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bulkOperation)
}

```

## Responses

### 200

Get bulk operation status response.

#### Example

```json
{
  "result": {
    "id": "4da8780eeb215e6cb7f48dd981c4ea02",
    "status": "pending"
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`lists-get-bulk-operation-status.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`
- `errors` (`lists-get-bulk-operation-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lists-get-bulk-operation-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-get-bulk-operation-status.response.200.errors.message`; string, required)
- `messages` (`lists-get-bulk-operation-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lists-get-bulk-operation-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-get-bulk-operation-status.response.200.messages.message`; string, required)
- `success` (`lists-get-bulk-operation-status.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get bulk operation status response failure.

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
  "result": null,
  "success": false
}
```

- `errors` (`lists-get-bulk-operation-status.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lists-get-bulk-operation-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lists-get-bulk-operation-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lists-get-bulk-operation-status.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rules/lists/bulk-operations/methods/get/index.md
