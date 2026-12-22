---
title: "Create or Update Item."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create or Update Item.

Path: API Reference › AI Search › Items

`PUT /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items`

Creates or updates an indexed item in an AI Search instance.

Accepted token permissions (at least one required): `AI Search Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-create-or-update-item.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `account_id` (`ai-search-namespace-instance-create-or-update-item.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-create-or-update-item.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Request body

- `key` (`ai-search-namespace-instance-create-or-update-item.key`; string, required) — Item key / filename. Must not exceed 128 characters.
- `next_action` (`ai-search-namespace-instance-create-or-update-item.next_action`; string, required)
  - one of `"INDEX"`
- `wait_for_completion` (`ai-search-namespace-instance-create-or-update-item.wait_for_completion`; boolean, optional) — Wait for indexing before responding. After processing, vector-indexed instances use any time remaining in a 25s wait budget to confirm Vectorize ingestion. Processing itself continues uninterrupted and can exceed that budget. If confirmation times out, the response returns the current item state and background indexing continues. Defaults to false.
  - default: `false`

## Example request

```json
{
  "key": "string",
  "next_action": "INDEX",
  "wait_for_completion": false
}
```

## Code samples

### cf CLI

```cf
cf ai-search items upsert <instance-id> \
    --namespace <namespace> \
    --key <key> \
    --next-action <next-action>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/items \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"key":"<key>","next_action":"INDEX"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.instances.items.createOrUpdate('my-ai-search', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
  key: 'key',
  next_action: 'INDEX',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.aisearch.namespaces.instances.items.create_or_update(
    id="my-ai-search",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
    key="key",
    next_action="INDEX",
)
print(response.id)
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
  response, err := client.AISearch.Namespaces.Instances.Items.NewOrUpdate(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    ai_search.NamespaceInstanceItemNewOrUpdateParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
      Key: cloudflare.F("key"),
      NextAction: cloudflare.F(ai_search.NamespaceInstanceItemNewOrUpdateParamsNextActionIndex),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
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

- `result` (`ai-search-namespace-instance-create-or-update-item.response.200.result`; object, required)
  - `checksum` (`ai-search-namespace-instance-create-or-update-item.response.200.result.checksum`; string, required)
  - `chunks_count` (`ai-search-namespace-instance-create-or-update-item.response.200.result.chunks_count`; integer, required, nullable)
  - `created_at` (`ai-search-namespace-instance-create-or-update-item.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `file_size` (`ai-search-namespace-instance-create-or-update-item.response.200.result.file_size`; number, required, nullable)
  - `id` (`ai-search-namespace-instance-create-or-update-item.response.200.result.id`; string, required)
  - `key` (`ai-search-namespace-instance-create-or-update-item.response.200.result.key`; string, required)
  - `last_seen_at` (`ai-search-namespace-instance-create-or-update-item.response.200.result.last_seen_at`; string, required)
    - format: `date-time`
  - `metadata` (`ai-search-namespace-instance-create-or-update-item.response.200.result.metadata`; map of any of, required, nullable) — Built-in, configured filterable, and retained source metadata for the item.
  - `namespace` (`ai-search-namespace-instance-create-or-update-item.response.200.result.namespace`; string, required)
  - `next_action` (`ai-search-namespace-instance-create-or-update-item.response.200.result.next_action`; string, required, nullable)
    - one of `"INDEX"`, `"DELETE"`, `null`
  - `source_id` (`ai-search-namespace-instance-create-or-update-item.response.200.result.source_id`; string, required, nullable) — Identifies which data source this item belongs to. "builtin" for uploaded files, "{type}:{source}" for external sources, null for legacy items.
  - `status` (`ai-search-namespace-instance-create-or-update-item.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"completed"`, `"error"`, `"skipped"`, `"outdated"`
  - `error` (`ai-search-namespace-instance-create-or-update-item.response.200.result.error`; string, optional)
- `success` (`ai-search-namespace-instance-create-or-update-item.response.200.success`; boolean, required)

### 400

Filename exceeds maximum length.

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

- `errors` (`ai-search-namespace-instance-create-or-update-item.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-create-or-update-item.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-create-or-update-item.response.400.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-create-or-update-item.response.400.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-create-or-update-item.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-create-or-update-item.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-create-or-update-item.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-create-or-update-item.response.404.success`; boolean, required)
  - one of `false`

### 409

Item key already exist.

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

- `errors` (`ai-search-namespace-instance-create-or-update-item.response.409.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-create-or-update-item.response.409.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-create-or-update-item.response.409.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-create-or-update-item.response.409.success`; boolean, required)
  - one of `false`

### 429

Monthly ingestion quota exceeded; Monthly storage quota exceeded; Ai search instance overloaded.

#### Example

```json
{
  "errors": [
    {
      "code": 7116,
      "message": "string"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`ai-search-namespace-instance-create-or-update-item.response.429.header.Retry-After`; string, optional) — Seconds to wait before retrying.
  - example: `"10"`

Body:

- `errors` (`ai-search-namespace-instance-create-or-update-item.response.429.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-instance-create-or-update-item.response.429.errors.1`)
      - `code` (`ai-search-namespace-instance-create-or-update-item.response.429.errors.1.code`; number, required)
        - one of `7116`
    - `object` (`ai-search-namespace-instance-create-or-update-item.response.429.errors.2`)
      - `code` (`ai-search-namespace-instance-create-or-update-item.response.429.errors.2.code`; number, required)
        - one of `7112`
    - `object` (`ai-search-namespace-instance-create-or-update-item.response.429.errors.3`)
      - `code` (`ai-search-namespace-instance-create-or-update-item.response.429.errors.3.code`; number, required)
        - one of `7114`
- `success` (`ai-search-namespace-instance-create-or-update-item.response.429.success`; boolean, required)
  - one of `false`

### 503

Unable to sync item.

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

- `errors` (`ai-search-namespace-instance-create-or-update-item.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-create-or-update-item.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-create-or-update-item.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-create-or-update-item.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/items/methods/upsert/index.md
