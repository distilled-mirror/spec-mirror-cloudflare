---
title: "Delete Item."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Item.

Path: API Reference › AI Search › Items

`DELETE /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}`

Deletes a file from a managed AI Search instance and removes its indexed data.

Accepted token permissions (at least one required): `AI Search Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-delete-item.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `item_id` (`ai-search-namespace-instance-delete-item.path.item_id`; string, required)
- `account_id` (`ai-search-namespace-instance-delete-item.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-delete-item.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Code samples

### cf CLI

```cf
cf ai-search items delete <item-id> \
    --namespace <namespace> \
    --instance-id <instance-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/items/$ITEM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const item = await client.aiSearch.namespaces.instances.items.delete('item_id', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
  id: 'my-ai-search',
});

console.log(item.key);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
item = client.aisearch.namespaces.instances.items.delete(
    item_id="item_id",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
    id="my-ai-search",
)
print(item.key)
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
  item, err := client.AISearch.Namespaces.Instances.Items.Delete(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    "item_id",
    ai_search.NamespaceInstanceItemDeleteParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item.Key)
}

```

## Responses

### 200

Item deleted successfully.

#### Example

```json
{
  "result": {
    "key": "string"
  },
  "success": true
}
```

- `result` (`ai-search-namespace-instance-delete-item.response.200.result`; object, required)
  - `key` (`ai-search-namespace-instance-delete-item.response.200.result.key`; string, required)
- `success` (`ai-search-namespace-instance-delete-item.response.200.success`; boolean, required)

### 400

This operation requires a managed instance; Ai search is paused.

#### Example

```json
{
  "errors": [
    {
      "code": 7053,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-instance-delete-item.response.400.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-instance-delete-item.response.400.errors.1`)
      - `code` (`ai-search-namespace-instance-delete-item.response.400.errors.1.code`; number, required)
        - one of `7053`
    - `object` (`ai-search-namespace-instance-delete-item.response.400.errors.2`)
      - `code` (`ai-search-namespace-instance-delete-item.response.400.errors.2.code`; number, required)
        - one of `7032`
- `success` (`ai-search-namespace-instance-delete-item.response.400.success`; boolean, required)
  - one of `false`

### 404

Item not found.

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

- `errors` (`ai-search-namespace-instance-delete-item.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-delete-item.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-delete-item.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-delete-item.response.404.success`; boolean, required)
  - one of `false`

### 409

Ai search managed resources unavailable.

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

- `errors` (`ai-search-namespace-instance-delete-item.response.409.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-delete-item.response.409.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-delete-item.response.409.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-delete-item.response.409.success`; boolean, required)
  - one of `false`

### 429

AI Search instance overloaded. A retried DELETE may return 404 if the earlier attempt completed; treat that as deleted.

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

Headers:

- `Retry-After` (`ai-search-namespace-instance-delete-item.response.429.header.Retry-After`; string, required) — Seconds to wait before retrying.
  - example: `"1"`

Body:

- `errors` (`ai-search-namespace-instance-delete-item.response.429.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-delete-item.response.429.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-delete-item.response.429.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-delete-item.response.429.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/items/methods/delete/index.md
