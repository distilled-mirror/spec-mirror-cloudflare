---
title: "Write multiple key-value pairs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Write multiple key-value pairs

Path: API Reference › KV › Keys

`PUT /accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/bulk`

Writes up to 10,000 key-value pairs to the specified Workers KV namespace from a JSON array, with optional metadata and expiration settings for each pair. Existing values and expirations are overwritten. If neither `expiration` nor `expiration_ttl` is specified, the key-value pair will not expire. If both are set, `expiration_ttl` takes precedence. The entire request must be 100 megabytes or less. The result reports the number of successful writes and any keys that failed and should be retried.

Accepted token permissions (at least one required): `Workers KV Storage Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `namespace_id` (`workers-kv-namespace-write-multiple-key-value-pairs.path.namespace_id`; string, required) — ID of the Workers KV namespace.
  - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
- `account_id` (`workers-kv-namespace-write-multiple-key-value-pairs.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `key` (`workers-kv-namespace-write-multiple-key-value-pairs.key`; string, required) — A key's name. The name may be at most 512 bytes. All printable, non-whitespace characters are valid.
  - maxLength: `512` · example: `"My-Key"`
- `value` (`workers-kv-namespace-write-multiple-key-value-pairs.value`; string, required) — A UTF-8 encoded string to be stored, up to 25 MiB in length.
  - maxLength: `26214400` · example: `"Some string"`
- `base64` (`workers-kv-namespace-write-multiple-key-value-pairs.base64`; boolean, optional) — Indicates whether or not the server should base64 decode the value before storing it. Useful for writing values that wouldn't otherwise be valid JSON strings, such as images.
  - default: `false`
- `expiration` (`workers-kv-namespace-write-multiple-key-value-pairs.expiration`; number, optional) — Expires the key at a certain time, measured in number of seconds since the UNIX epoch.
  - example: `1578435000`
- `expiration_ttl` (`workers-kv-namespace-write-multiple-key-value-pairs.expiration_ttl`; number, optional) — Number of seconds until the key expires. Must be at least 60. Takes precedence over `expiration` when both are specified.
  - minimum: `60` · example: `300`
- `metadata` (`workers-kv-namespace-write-multiple-key-value-pairs.metadata`; workers-kv\_list\_metadata, optional) — Arbitrary JSON that is associated with a key.
  - example: `{"someMetadataKey":"someMetadataValue"}`
  - any of the following:
    - `string`
    - `number`
    - `integer`
    - `boolean`
    - `object`
    - `array<unknown>`
      - any of the following:
        - `string`
        - `number`
        - `integer`
        - `boolean`
        - `object`
        - `array<unknown>`

## Example request

```json
[
  {
    "base64": false,
    "expiration": 1578435000,
    "expiration_ttl": 300,
    "key": "My-Key",
    "metadata": {
      "someMetadataKey": "someMetadataValue"
    },
    "value": "Some string"
  }
]
```

## Code samples

### cf CLI

```cf
cf kv keys bulk-put \
    --namespace-id <namespace-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces/$NAMESPACE_ID/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"key":"My-Key","value":"Some string"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.kv.namespaces.bulkUpdate('0f2ac74b498b48028cb68387c421e279', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: [{ key: 'My-Key', value: 'Some string' }],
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
response = client.kv.namespaces.bulk_update(
    namespace_id="0f2ac74b498b48028cb68387c421e279",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "key": "My-Key",
        "value": "Some string",
    }],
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
  response, err := client.KV.Namespaces.BulkUpdate(
    context.TODO(),
    "0f2ac74b498b48028cb68387c421e279",
    kv.NamespaceBulkUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: []kv.NamespaceBulkUpdateParamsBody{kv.NamespaceBulkUpdateParamsBody{
        Key: cloudflare.F("My-Key"),
        Value: cloudflare.F("Some string"),
      }},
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

Write multiple key-value pairs response.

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

- `errors` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.result`; object, optional)
  - `successful_key_count` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.result.successful_key_count`; number, optional) — Number of keys successfully written or deleted by the bulk operation.
    - example: `100`
  - `unsuccessful_keys` (`workers-kv-namespace-write-multiple-key-value-pairs.response.200.result.unsuccessful_keys`; array of string, optional) — Names of keys that failed to be written or deleted. Retry the operation for these keys.

### 4XX

Write multiple key-value pairs response failure.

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

- `errors` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.errors.message`; string, required)
- `messages` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.messages.message`; string, required)
- `success` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.result`; object, optional)
  - `successful_key_count` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.result.successful_key_count`; number, optional) — Number of keys successfully written or deleted by the bulk operation.
    - example: `100`
  - `unsuccessful_keys` (`workers-kv-namespace-write-multiple-key-value-pairs.response.4XX.result.unsuccessful_keys`; array of string, optional) — Names of keys that failed to be written or deleted. Retry the operation for these keys.


Source: https://docs.cf-api-docs.workers.dev/api/kv/keys/methods/bulk-put/index.md
