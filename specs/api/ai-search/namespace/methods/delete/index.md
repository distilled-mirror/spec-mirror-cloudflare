---
title: "Delete a namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a namespace

Path: API Reference › AI Search › Namespace

`DELETE /accounts/{account_id}/ai-search/namespaces/{name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{name}`

Deletes a namespace permanently. The namespace must not contain any instances (instances whose deletion is still in progress do not count), and the default namespace cannot be deleted.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-delete-namespace.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `name` (`ai-search-delete-namespace.path.name`; string, required)
  - example: `"production"`

## Code samples

### cf CLI

```cf
cf ai-search namespace delete <namespace>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const namespace = await client.aiSearch.namespaces.delete('production', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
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
namespace = client.aisearch.namespaces.delete(
    name="production",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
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
  "github.com/cloudflare/cloudflare-go/ai_search"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  namespace, err := client.AISearch.Namespaces.Delete(
    context.TODO(),
    "production",
    ai_search.NamespaceDeleteParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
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
# No HCL example is available for cloudflare_ai_search_namespace.
```

## Responses

### 200

Namespace deleted.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`ai-search-delete-namespace.response.200.result`; object, required)
- `success` (`ai-search-delete-namespace.response.200.success`; boolean, required)
  - one of `true`

### 400

Namespace not empty.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-delete-namespace.response.400.errors`; array of object, required)
  - `code` (`ai-search-delete-namespace.response.400.errors.code`; number, required)
  - `message` (`ai-search-delete-namespace.response.400.errors.message`; string, required)
- `success` (`ai-search-delete-namespace.response.400.success`; boolean, required)
  - one of `false`

### 404

Namespace not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-delete-namespace.response.404.errors`; array of object, required)
  - `code` (`ai-search-delete-namespace.response.404.errors.code`; number, required)
  - `message` (`ai-search-delete-namespace.response.404.errors.message`; string, required)
- `success` (`ai-search-delete-namespace.response.404.success`; boolean, required)
  - one of `false`

### 409

Namespace modified concurrently please retry.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-delete-namespace.response.409.errors`; array of object, required)
  - `code` (`ai-search-delete-namespace.response.409.errors.code`; number, required)
  - `message` (`ai-search-delete-namespace.response.409.errors.message`; string, required)
- `success` (`ai-search-delete-namespace.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/namespace/methods/delete/index.md
