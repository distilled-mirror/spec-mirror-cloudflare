---
title: "Items List."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Items List.

Path: API Reference › AI Search › Items

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items`

Lists indexed items in an AI Search instance.

Accepted token permissions (at least one required): `AI Search Write`, `AI Search Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-list-items.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `account_id` (`ai-search-namespace-instance-list-items.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-list-items.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Query parameters

- `page` (`ai-search-namespace-instance-list-items.query.page`; integer, optional)
  - maximum: `10000` · minimum: `1` · default: `1`
- `per_page` (`ai-search-namespace-instance-list-items.query.per_page`; integer, optional)
  - maximum: `50` · minimum: `0` · default: `20`
- `search` (`ai-search-namespace-instance-list-items.query.search`; string, optional)
  - maxLength: `256`
- `sort_by` (`ai-search-namespace-instance-list-items.query.sort_by`; string, optional) — Sort order for items. "status" (default) sorts items according to status priority, then last_seen_at. "modified_at" sorts items according to file modification time (most recent first), falling back to created_at.
  - one of `"status"`, `"modified_at"` · default: `"status"`
- `status` (`ai-search-namespace-instance-list-items.query.status`; string, optional)
  - one of `"queued"`, `"running"`, `"completed"`, `"error"`, `"skipped"`, `"outdated"`
- `source` (`ai-search-namespace-instance-list-items.query.source`; string, optional) — Return only items with this source_id. Use "builtin" for uploaded files, or a source identifier like "web-crawler:https://example.com".
  - maxLength: `512`
- `metadata_filter` (`ai-search-namespace-instance-list-items.query.metadata_filter`; string, optional) — JSON-encoded metadata filter using Vectorize filter syntax. Examples: {"folder":"reports/"}, {"timestamp":{"$gte":1700000000000}}, {"folder":{"$in":["docs/","reports/"]}}.
  - maxLength: `2048`
- `item_id` (`ai-search-namespace-instance-list-items.query.item_id`; string, optional) — Return only the item with this unique ID. Returns at most one item.
  - maxLength: `64`
- `key` (`ai-search-namespace-instance-list-items.query.key`; string, optional) — Return only items with this exact key (object key / filename). Each key is unique within a source, so combine with `source` to disambiguate across data sources.
  - maxLength: `1024`

## Code samples

### cf CLI

```cf
cf ai-search items list \
    --namespace <namespace> \
    --instance-id <instance-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/items \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const itemListResponse of client.aiSearch.namespaces.instances.items.list(
  'my-ai-search',
  { account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22', namespace: 'my-namespace' },
)) {
  console.log(itemListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.aisearch.namespaces.instances.items.list(
    id="my-ai-search",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
)
page = page.result[0]
print(page.id)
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
  page, err := client.AISearch.Namespaces.Instances.Items.List(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    ai_search.NamespaceInstanceItemListParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Returns the AI Search items.

#### Example

```json
{
  "result": [
    {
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
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 20,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`ai-search-namespace-instance-list-items.response.200.result`; array of object, required)
  - `checksum` (`ai-search-namespace-instance-list-items.response.200.result.checksum`; string, required)
  - `chunks_count` (`ai-search-namespace-instance-list-items.response.200.result.chunks_count`; integer, required, nullable)
  - `created_at` (`ai-search-namespace-instance-list-items.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `file_size` (`ai-search-namespace-instance-list-items.response.200.result.file_size`; number, required, nullable)
  - `id` (`ai-search-namespace-instance-list-items.response.200.result.id`; string, required)
  - `key` (`ai-search-namespace-instance-list-items.response.200.result.key`; string, required)
  - `last_seen_at` (`ai-search-namespace-instance-list-items.response.200.result.last_seen_at`; string, required)
    - format: `date-time`
  - `metadata` (`ai-search-namespace-instance-list-items.response.200.result.metadata`; map of any of, required, nullable) — Built-in, configured filterable, and retained source metadata for the item.
  - `namespace` (`ai-search-namespace-instance-list-items.response.200.result.namespace`; string, required)
  - `next_action` (`ai-search-namespace-instance-list-items.response.200.result.next_action`; string, required, nullable)
    - one of `"INDEX"`, `"DELETE"`, `null`
  - `source_id` (`ai-search-namespace-instance-list-items.response.200.result.source_id`; string, required, nullable) — Identifies which data source this item belongs to. "builtin" for uploaded files, "{type}:{source}" for external sources, null for legacy items.
  - `status` (`ai-search-namespace-instance-list-items.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"completed"`, `"error"`, `"skipped"`, `"outdated"`
  - `error` (`ai-search-namespace-instance-list-items.response.200.result.error`; string, optional)
- `result_info` (`ai-search-namespace-instance-list-items.response.200.result_info`; object, required)
  - `count` (`ai-search-namespace-instance-list-items.response.200.result_info.count`; integer, required)
  - `page` (`ai-search-namespace-instance-list-items.response.200.result_info.page`; integer, required)
  - `total_count` (`ai-search-namespace-instance-list-items.response.200.result_info.total_count`; integer, required)
  - `per_page` (`ai-search-namespace-instance-list-items.response.200.result_info.per_page`; integer, optional)
    - maximum: `50` · minimum: `5` · default: `20`
- `success` (`ai-search-namespace-instance-list-items.response.200.success`; boolean, required)

### 400

Metadata filter unknown field.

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

- `errors` (`ai-search-namespace-instance-list-items.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-items.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-items.response.400.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-items.response.400.success`; boolean, required)
  - one of `false`

### 404

Ai search not found.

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

- `errors` (`ai-search-namespace-instance-list-items.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-items.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-items.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-items.response.404.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-list-items.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-items.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-items.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-items.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/items/methods/list/index.md
