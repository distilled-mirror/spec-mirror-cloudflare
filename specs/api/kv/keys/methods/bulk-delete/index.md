---
title: "Delete multiple key-value pairs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete multiple key-value pairs

Path: API Reference › KV › Keys

`POST /accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk/delete`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk/delete`

Deletes up to 10,000 key-value pairs from the specified Workers KV namespace. Send a JSON array of the key names to delete. The result reports the number of successful deletions and any keys that failed and should be retried.

Accepted token permissions (at least one required): `Workers KV Storage Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `namespace_id` (`workers-kv-namespace-delete-multiple-key-value-pairs.path.namespace_id`; string, required) — ID of the Workers KV namespace.
  - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
- `account_id` (`workers-kv-namespace-delete-multiple-key-value-pairs.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Type: `array<string>`

- maxLength: `512`

## Example request

```json
[
  "My-Key"
]
```

## Code samples

### cf CLI

```cf
cf kv keys bulk-delete \
    --namespace-id <namespace-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces/$NAMESPACE_ID/bulk/delete \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '["My-Key"]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.kv.namespaces.bulkDelete('0f2ac74b498b48028cb68387c421e279', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: ['My-Key'],
});

console.log(response.successful_key_count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.kv.namespaces.bulk_delete(
    namespace_id="0f2ac74b498b48028cb68387c421e279",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=["My-Key"],
)
print(response.successful_key_count)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/kv"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.KV.Namespaces.BulkDelete(
    context.TODO(),
    "0f2ac74b498b48028cb68387c421e279",
    kv.NamespaceBulkDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: []string{"My-Key"},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.SuccessfulKeyCount)
}

```

## Responses

### 200

Delete multiple key-value pairs response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "successful_key_count": 100,
    "unsuccessful_keys": [
      "string"
    ]
  }
}
```

- `errors` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.result`; object, optional)
  - `successful_key_count` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.result.successful_key_count`; number, optional) — Number of keys successfully written or deleted by the bulk operation.
    - example: `100`
  - `unsuccessful_keys` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.200.result.unsuccessful_keys`; array of string, optional) — Names of keys that failed to be written or deleted. Retry the operation for these keys.

### 4XX

Delete multiple key-value pairs response failure.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "successful_key_count": 100,
    "unsuccessful_keys": [
      "string"
    ]
  }
}
```

- `errors` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.errors.message`; string, required)
- `messages` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.messages.message`; string, required)
- `success` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.result`; object, optional)
  - `successful_key_count` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.result.successful_key_count`; number, optional) — Number of keys successfully written or deleted by the bulk operation.
    - example: `100`
  - `unsuccessful_keys` (`workers-kv-namespace-delete-multiple-key-value-pairs.response.4XX.result.unsuccessful_keys`; array of string, optional) — Names of keys that failed to be written or deleted. Retry the operation for these keys.


Source: https://docs.cf-api-docs.workers.dev/api/kv/keys/methods/bulk-delete/index.md
