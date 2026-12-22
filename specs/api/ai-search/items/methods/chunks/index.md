---
title: "List Item Chunks."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Item Chunks.

Path: API Reference › AI Search › Items

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}/chunks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}/chunks`

Lists chunks for a specific item in an AI Search instance, including their text content.

Accepted token permissions (at least one required): `AI Search Write`, `AI Search Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-list-item-chunks.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `item_id` (`ai-search-namespace-instance-list-item-chunks.path.item_id`; string, required)
- `account_id` (`ai-search-namespace-instance-list-item-chunks.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-list-item-chunks.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Query parameters

- `limit` (`ai-search-namespace-instance-list-item-chunks.query.limit`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `20`
- `offset` (`ai-search-namespace-instance-list-item-chunks.query.offset`; integer, optional)
  - minimum: `0` · default: `0`

## Code samples

### cf CLI

```cf
cf ai-search items chunks <item-id> \
    --namespace <namespace> \
    --instance-id <instance-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/items/$ITEM_ID/chunks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.instances.items.chunks('item_id', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
  id: 'my-ai-search',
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
response = client.aisearch.namespaces.instances.items.chunks(
    item_id="item_id",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
    id="my-ai-search",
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
  "github.com/cloudflare/cloudflare-go/ai_search"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AISearch.Namespaces.Instances.Items.Chunks(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    "item_id",
    ai_search.NamespaceInstanceItemChunksParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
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

Returns the AI Search item chunks with text content.

#### Example

```json
{
  "result": [
    {
      "end_byte": 0,
      "id": "string",
      "item": {
        "key": "string",
        "metadata": {},
        "timestamp": 0
      },
      "media_end_ms": 0,
      "media_start_ms": 0,
      "source_media_type": "audio",
      "start_byte": 0,
      "text": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "limit": 0,
    "offset": 0,
    "total": 0
  },
  "success": true
}
```

- `result` (`ai-search-namespace-instance-list-item-chunks.response.200.result`; array of object, required)
  - `id` (`ai-search-namespace-instance-list-item-chunks.response.200.result.id`; string, required)
  - `item` (`ai-search-namespace-instance-list-item-chunks.response.200.result.item`; object, required)
    - `key` (`ai-search-namespace-instance-list-item-chunks.response.200.result.item.key`; string, required)
    - `metadata` (`ai-search-namespace-instance-list-item-chunks.response.200.result.item.metadata`; object, optional)
    - `timestamp` (`ai-search-namespace-instance-list-item-chunks.response.200.result.item.timestamp`; number, optional)
  - `text` (`ai-search-namespace-instance-list-item-chunks.response.200.result.text`; string, required)
  - `end_byte` (`ai-search-namespace-instance-list-item-chunks.response.200.result.end_byte`; number, optional)
  - `media_end_ms` (`ai-search-namespace-instance-list-item-chunks.response.200.result.media_end_ms`; integer, optional) — Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the chunk covers.
    - minimum: `0`
  - `media_start_ms` (`ai-search-namespace-instance-list-item-chunks.response.200.result.media_start_ms`; integer, optional) — Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the chunk begins in.
    - minimum: `0`
  - `source_media_type` (`ai-search-namespace-instance-list-item-chunks.response.200.result.source_media_type`; string, optional) — Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.
    - one of `"audio"`, `"video"`
  - `start_byte` (`ai-search-namespace-instance-list-item-chunks.response.200.result.start_byte`; number, optional)
- `result_info` (`ai-search-namespace-instance-list-item-chunks.response.200.result_info`; object, required)
  - `count` (`ai-search-namespace-instance-list-item-chunks.response.200.result_info.count`; integer, required)
  - `limit` (`ai-search-namespace-instance-list-item-chunks.response.200.result_info.limit`; integer, required)
  - `offset` (`ai-search-namespace-instance-list-item-chunks.response.200.result_info.offset`; integer, required)
  - `total` (`ai-search-namespace-instance-list-item-chunks.response.200.result_info.total`; integer, required)
- `success` (`ai-search-namespace-instance-list-item-chunks.response.200.success`; boolean, required)

### 400

Input Validation Error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-instance-list-item-chunks.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-item-chunks.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-item-chunks.response.400.errors.message`; string, required)
  - `path` (`ai-search-namespace-instance-list-item-chunks.response.400.errors.path`; array of string, required)
- `success` (`ai-search-namespace-instance-list-item-chunks.response.400.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-list-item-chunks.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-item-chunks.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-item-chunks.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-item-chunks.response.404.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-list-item-chunks.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-item-chunks.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-item-chunks.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-item-chunks.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/items/methods/chunks/index.md
