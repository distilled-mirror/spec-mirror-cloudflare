---
title: "Get Item."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Item.

Path: API Reference › AI Search › Items

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}`

Retrieves a specific indexed item from an AI Search instance.

Accepted token permissions (at least one required): `AI Search Write`, `AI Search Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-get-item.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `item_id` (`ai-search-namespace-instance-get-item.path.item_id`; string, required)
- `account_id` (`ai-search-namespace-instance-get-item.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-get-item.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Code samples

### cf CLI

```cf
cf ai-search items get <item-id> \
    --namespace <namespace> \
    --instance-id <instance-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/items/$ITEM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const item = await client.aiSearch.namespaces.instances.items.get('item_id', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
  id: 'my-ai-search',
});

console.log(item.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
item = client.aisearch.namespaces.instances.items.get(
    item_id="item_id",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
    id="my-ai-search",
)
print(item.id)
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
  item, err := client.AISearch.Namespaces.Instances.Items.Get(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    "item_id",
    ai_search.NamespaceInstanceItemGetParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item.ID)
}

```

## Responses

### 200

Returns a AI Search Item detail.

#### Example

```json
{
  "result": {
    "checksum": "string",
    "chunks_count": 0,
    "created_at": "2019-08-24T14:15:22Z",
    "error": "string",
    "file_size": 0,
    "id": "string",
    "key": "string",
    "last_seen_at": "2019-08-24T14:15:22Z",
    "metadata": {
      "property1": "string",
      "property2": "string"
    },
    "namespace": "string",
    "next_action": "INDEX",
    "source_id": "string",
    "status": "queued"
  },
  "success": true
}
```

- `result` (`ai-search-namespace-instance-get-item.response.200.result`; object, required)
  - `checksum` (`ai-search-namespace-instance-get-item.response.200.result.checksum`; string, required)
  - `chunks_count` (`ai-search-namespace-instance-get-item.response.200.result.chunks_count`; integer, required, nullable)
  - `created_at` (`ai-search-namespace-instance-get-item.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `file_size` (`ai-search-namespace-instance-get-item.response.200.result.file_size`; number, required, nullable)
  - `id` (`ai-search-namespace-instance-get-item.response.200.result.id`; string, required)
  - `key` (`ai-search-namespace-instance-get-item.response.200.result.key`; string, required)
  - `last_seen_at` (`ai-search-namespace-instance-get-item.response.200.result.last_seen_at`; string, required)
    - format: `date-time`
  - `metadata` (`ai-search-namespace-instance-get-item.response.200.result.metadata`; map of any of, required, nullable) — Built-in, configured filterable, and retained source metadata for the item.
  - `namespace` (`ai-search-namespace-instance-get-item.response.200.result.namespace`; string, required)
  - `next_action` (`ai-search-namespace-instance-get-item.response.200.result.next_action`; string, required, nullable)
    - one of `"INDEX"`, `"DELETE"`, `null`
  - `source_id` (`ai-search-namespace-instance-get-item.response.200.result.source_id`; string, required, nullable) — Identifies which data source this item belongs to. "builtin" for uploaded files, "{type}:{source}" for external sources, null for legacy items.
  - `status` (`ai-search-namespace-instance-get-item.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"completed"`, `"error"`, `"skipped"`, `"outdated"`
  - `error` (`ai-search-namespace-instance-get-item.response.200.result.error`; string, optional)
- `success` (`ai-search-namespace-instance-get-item.response.200.success`; boolean, required)

### 404

Job not found.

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

- `errors` (`ai-search-namespace-instance-get-item.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-get-item.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-get-item.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-get-item.response.404.success`; boolean, required)
  - one of `false`

### 503

Unable to connect to ai search.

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

- `errors` (`ai-search-namespace-instance-get-item.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-get-item.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-get-item.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-get-item.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/items/methods/get/index.md
