---
title: "Get multiple key-value pairs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get multiple key-value pairs

Path: API Reference › KV › Keys

`POST /accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk/get`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk/get`

Retrieves the text-based values of up to 100 keys from the specified Workers KV namespace. The result maps each requested key to its value. Set `type` to `json` to parse JSON values instead of returning strings, and set `withMetadata` to `true` to include metadata with each value. Binary values are not supported by this operation.

Accepted token permissions (at least one required): `Workers KV Storage Write`, `Workers KV Storage Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `namespace_id` (`workers-kv-namespace-get-multiple-key-value-pairs.path.namespace_id`; string, required) — ID of the Workers KV namespace.
  - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
- `account_id` (`workers-kv-namespace-get-multiple-key-value-pairs.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `keys` (`workers-kv-namespace-get-multiple-key-value-pairs.keys`; array of string, required) — Array of keys to retrieve (maximum of 100).
  - maxLength: `512`
- `type` (`workers-kv-namespace-get-multiple-key-value-pairs.type`; string, optional) — Return values as strings with `text`, or parse stored JSON values with `json`.
  - one of `"text"`, `"json"` · default: `"text"`
- `withMetadata` (`workers-kv-namespace-get-multiple-key-value-pairs.withMetadata`; boolean, optional) — Whether to include metadata in the response.
  - default: `false`

## Example request

```json
{
  "keys": [
    "My-Key"
  ],
  "type": "text",
  "withMetadata": false
}
```

## Code samples

### cf CLI

```cf
cf kv keys bulk-get \
    --namespace-id <namespace-id> \
    --keys <keys>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces/$NAMESPACE_ID/bulk/get \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"keys":["My-Key"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.kv.namespaces.bulkGet('0f2ac74b498b48028cb68387c421e279', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  keys: ['My-Key'],
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.kv.namespaces.bulk_get(
    namespace_id="0f2ac74b498b48028cb68387c421e279",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    keys=["My-Key"],
)
print(response)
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
  response, err := client.KV.Namespaces.BulkGet(
    context.TODO(),
    "0f2ac74b498b48028cb68387c421e279",
    kv.NamespaceBulkGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Keys: cloudflare.F([]string{"My-Key"}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Get multiple key-value pairs response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "values": {
      "key1": "value1",
      "key2": "value2"
    }
  }
}
```

- `errors` (`workers-kv-namespace-get-multiple-key-value-pairs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-get-multiple-key-value-pairs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-get-multiple-key-value-pairs.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-get-multiple-key-value-pairs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-get-multiple-key-value-pairs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-get-multiple-key-value-pairs.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-get-multiple-key-value-pairs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-get-multiple-key-value-pairs.response.200.result`; one of, optional)
  - one of the following:
    - `workers-kv_bulk-get-result`
      - `values` (`workers-kv_bulk-get-result.values`; map of one of, optional) — Requested keys are paired with their values in an object.
        - example: `{"key1":"value1","key2":"value2"}`
    - `workers-kv_bulk-get-result-with-metadata`
      - `values` (`workers-kv_bulk-get-result-with-metadata.values`; map of object, optional) — Requested keys are paired with their values and metadata in an object.
        - example: `{"key1":{"expiration":1577836800,"metadata":{"someMetadataKey":"someMetadataValue"},"value":"value1"},"key2":{"metadata":{"anotherKey":"anotherValue"},"value":"value2"}}`

### 4XX

Get multiple key-value pairs response failure.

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
  "result": {},
  "success": false
}
```

- `errors` (`workers-kv-namespace-get-multiple-key-value-pairs.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers-kv-namespace-get-multiple-key-value-pairs.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers-kv-namespace-get-multiple-key-value-pairs.response.4XX.result`; object, required, nullable)
- `success` (`workers-kv-namespace-get-multiple-key-value-pairs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/kv/keys/methods/bulk-get/index.md
