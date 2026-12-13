---
title: "Delete a namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a namespace

Path: API Reference › KV › Namespaces

`DELETE /accounts/{account_id}/storage/kv/namespaces/{namespace_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}`

Deletes the specified Workers KV namespace and its stored key-value pairs from the account.

Accepted token permissions (at least one required): `Workers KV Storage Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `namespace_id` (`workers-kv-namespace-remove-a-namespace.path.namespace_id`; string, required) — ID of the Workers KV namespace.
  - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
- `account_id` (`workers-kv-namespace-remove-a-namespace.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf kv namespaces delete <namespace-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces/$NAMESPACE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const namespace = await client.kv.namespaces.delete('0f2ac74b498b48028cb68387c421e279', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(namespace);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
namespace = client.kv.namespaces.delete(
    namespace_id="0f2ac74b498b48028cb68387c421e279",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(namespace)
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
  namespace, err := client.KV.Namespaces.Delete(
    context.TODO(),
    "0f2ac74b498b48028cb68387c421e279",
    kv.NamespaceDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", namespace)
}

```

### Terraform

```terraform
resource "cloudflare_workers_kv_namespace" "example_workers_kv_namespace" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  title = "My Own Namespace"
  jurisdiction = "eu"
  mode = "instant"
}

# Import an existing cloudflare_workers_kv_namespace:
# terraform import cloudflare_workers_kv_namespace.example '<account_id>/<namespace_id>'
```

## Responses

### 200

Remove a Namespace response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`workers-kv-namespace-remove-a-namespace.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-remove-a-namespace.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-remove-a-namespace.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-remove-a-namespace.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-remove-a-namespace.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-remove-a-namespace.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-remove-a-namespace.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-remove-a-namespace.response.200.result`; object, optional, nullable)

### 4XX

Remove a Namespace response failure.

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

- `errors` (`workers-kv-namespace-remove-a-namespace.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers-kv-namespace-remove-a-namespace.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers-kv-namespace-remove-a-namespace.response.4XX.result`; object, required, nullable)
- `success` (`workers-kv-namespace-remove-a-namespace.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/kv/namespaces/methods/delete/index.md
