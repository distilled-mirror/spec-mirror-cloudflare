---
title: "Write a key-value pair with optional metadata"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Write a key-value pair with optional metadata

Path: API Reference › KV › Keys

`PUT /accounts/{account_id}/storage/kv/namespaces/{namespace_id}/values/{key_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/values/{key_name}`

Writes a value under the specified key in the Workers KV namespace, creating the key-value pair or replacing its existing value, expiration, and metadata. Send the value as an `application/octet-stream` request body, or use `multipart/form-data` with a `value` part and an optional JSON `metadata` part. Use URL-encoding for special characters (for example, `:`, `!`, `%`) in the key name when constructing the request URL. If neither `expiration` nor `expiration_ttl` is specified, the key-value pair will not expire. If both are set, `expiration_ttl` takes precedence.

Accepted token permissions (at least one required): `Workers KV Storage Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `key_name` (`workers-kv-namespace-write-key-value-pair-with-metadata.path.key_name`; string, required) — A key's name. The name may be at most 512 bytes. All printable, non-whitespace characters are valid. Use percent-encoding to define key names as part of a URL.
  - maxLength: `512` · example: `"My-Key"`
- `namespace_id` (`workers-kv-namespace-write-key-value-pair-with-metadata.path.namespace_id`; string, required) — ID of the Workers KV namespace.
  - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
- `account_id` (`workers-kv-namespace-write-key-value-pair-with-metadata.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `expiration` (`workers-kv-namespace-write-key-value-pair-with-metadata.query.expiration`; number, optional) — Expires the key at a certain time, measured in number of seconds since the UNIX epoch.
  - example: `1578435000`
- `expiration_ttl` (`workers-kv-namespace-write-key-value-pair-with-metadata.query.expiration_ttl`; number, optional) — Number of seconds until the key expires. Must be at least 60. Takes precedence over `expiration` when both are specified.
  - minimum: `60` · example: `300`

## Request body (multipart/form-data)

_Required._

- `value` (`workers-kv-namespace-write-key-value-pair-with-metadata.value`; workers-kv\_value, required) — A byte sequence to be stored, up to 25 MiB in length.
  - example: `"Some Value"`
  - any of the following: `string`, `string`
- `metadata` (`workers-kv-namespace-write-key-value-pair-with-metadata.metadata`; workers-kv\_metadata, optional) — Associates arbitrary JSON data with a key/value pair.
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

```text
{
  "metadata": {
    "someMetadataKey": "someMetadataValue"
  },
  "value": "Some Value"
}
```

## Request body (application/octet-stream)

Any of the following:

- `string`
- `string`

### Example

```text
Some Value
```

## Code samples

### cf CLI

```cf
cf kv keys put <key-name> \
    --namespace-id <namespace-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces/$NAMESPACE_ID/values/$KEY_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/octet-stream' \
    --data-raw 'Some Value'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const value = await client.kv.namespaces.values.update('My-Key', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  namespace_id: '0f2ac74b498b48028cb68387c421e279',
  value: 'Some Value',
});

console.log(value);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
value = client.kv.namespaces.values.update(
    key_name="My-Key",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    namespace_id="0f2ac74b498b48028cb68387c421e279",
    value="Some Value",
)
print(value)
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
  "github.com/cloudflare/cloudflare-go/shared"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  value, err := client.KV.Namespaces.Values.Update(
    context.TODO(),
    "0f2ac74b498b48028cb68387c421e279",
    "My-Key",
    kv.NamespaceValueUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Value: cloudflare.F[kv.NamespaceValueUpdateParamsValueUnion](shared.UnionString("Some Value")),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", value)
}

```

### Terraform

```terraform
resource "cloudflare_workers_kv" "example_workers_kv" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  namespace_id = "0f2ac74b498b48028cb68387c421e279"
  key_name = "My-Key"
  value = "Some Value"
  metadata = jsonencode({})
}

# Import an existing cloudflare_workers_kv:
# terraform import cloudflare_workers_kv.example '<account_id>/<namespace_id>/<key_name>'
```

## Responses

### 200

Write key-value pair with metadata response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.200.result`; object, optional, nullable)

### 4XX

Write key-value pair with metadata response failure.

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

- `errors` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.4XX.result`; object, required, nullable)
- `success` (`workers-kv-namespace-write-key-value-pair-with-metadata.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/kv/keys/methods/put/index.md
