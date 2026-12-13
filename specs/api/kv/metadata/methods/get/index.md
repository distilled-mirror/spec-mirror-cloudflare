---
title: "Get a key's metadata"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a key's metadata

Path: API Reference › KV › Metadata

`GET /accounts/{account_id}/storage/kv/namespaces/{namespace_id}/metadata/{key_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/metadata/{key_name}`

Returns the JSON metadata associated with the specified key in the Workers KV namespace, without retrieving its value. Use URL-encoding for special characters (for example, `:`, `!`, `%`) in the key name when constructing the request URL.

Accepted token permissions (at least one required): `Workers KV Storage Write`, `Workers KV Storage Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `key_name` (`workers-kv-namespace-read-the-metadata-for-a-key.path.key_name`; string, required) — A key's name. The name may be at most 512 bytes. All printable, non-whitespace characters are valid. Use percent-encoding to define key names as part of a URL.
  - maxLength: `512` · example: `"My-Key"`
- `namespace_id` (`workers-kv-namespace-read-the-metadata-for-a-key.path.namespace_id`; string, required) — ID of the Workers KV namespace.
  - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
- `account_id` (`workers-kv-namespace-read-the-metadata-for-a-key.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf kv metadata get <key-name> \
    --namespace-id <namespace-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces/$NAMESPACE_ID/metadata/$KEY_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const metadata = await client.kv.namespaces.metadata.get('My-Key', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  namespace_id: '0f2ac74b498b48028cb68387c421e279',
});

console.log(metadata);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
metadata = client.kv.namespaces.metadata.get(
    key_name="My-Key",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    namespace_id="0f2ac74b498b48028cb68387c421e279",
)
print(metadata)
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
  metadata, err := client.KV.Namespaces.Metadata.Get(
    context.TODO(),
    "0f2ac74b498b48028cb68387c421e279",
    "My-Key",
    kv.NamespaceMetadataGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", metadata)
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

Read the metadata for a key response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "someMetadataKey": "someMetadataValue"
  }
}
```

- `errors` (`workers-kv-namespace-read-the-metadata-for-a-key.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-read-the-metadata-for-a-key.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-read-the-metadata-for-a-key.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-read-the-metadata-for-a-key.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-read-the-metadata-for-a-key.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-read-the-metadata-for-a-key.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-read-the-metadata-for-a-key.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-read-the-metadata-for-a-key.response.200.result`; workers-kv\_list\_metadata, optional) — Arbitrary JSON that is associated with a key.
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

### 4XX

Read the metadata for a key response failure.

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

- `errors` (`workers-kv-namespace-read-the-metadata-for-a-key.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers-kv-namespace-read-the-metadata-for-a-key.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers-kv-namespace-read-the-metadata-for-a-key.response.4XX.result`; object, required, nullable)
- `success` (`workers-kv-namespace-read-the-metadata-for-a-key.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/kv/metadata/methods/get/index.md
