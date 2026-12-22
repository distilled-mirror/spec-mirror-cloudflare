---
title: "Item Logs."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Item Logs.

Path: API Reference › AI Search › Items

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}/logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}/logs`

Lists processing logs for a specific item in an AI Search instance.

Accepted token permissions (at least one required): `AI Search Write`, `AI Search Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-logs-item.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `item_id` (`ai-search-namespace-instance-logs-item.path.item_id`; string, required)
- `account_id` (`ai-search-namespace-instance-logs-item.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-logs-item.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Query parameters

- `limit` (`ai-search-namespace-instance-logs-item.query.limit`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `50`
- `cursor` (`ai-search-namespace-instance-logs-item.query.cursor`; string, optional)
  - maxLength: `512`

## Code samples

### cf CLI

```cf
cf ai-search items logs <item-id> \
    --namespace <namespace> \
    --instance-id <instance-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/items/$ITEM_ID/logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.instances.items.logs('item_id', {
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
response = client.aisearch.namespaces.instances.items.logs(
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
  response, err := client.AISearch.Namespaces.Instances.Items.Logs(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    "item_id",
    ai_search.NamespaceInstanceItemLogsParams{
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

Returns the AI Search item logs.

#### Example

```json
{
  "result": [
    {
      "action": "string",
      "chunkCount": 0,
      "errorType": "string",
      "fileKey": "string",
      "message": "string",
      "processingTimeMs": 0,
      "timestamp": "2019-08-24T14:15:22Z"
    }
  ],
  "result_info": {
    "count": 0,
    "cursor": "string",
    "per_page": 0,
    "truncated": true
  },
  "success": true
}
```

- `result` (`ai-search-namespace-instance-logs-item.response.200.result`; array of object, required)
  - `action` (`ai-search-namespace-instance-logs-item.response.200.result.action`; string, required)
  - `chunkCount` (`ai-search-namespace-instance-logs-item.response.200.result.chunkCount`; integer, required, nullable)
  - `errorType` (`ai-search-namespace-instance-logs-item.response.200.result.errorType`; string, required, nullable)
  - `fileKey` (`ai-search-namespace-instance-logs-item.response.200.result.fileKey`; string, required)
  - `message` (`ai-search-namespace-instance-logs-item.response.200.result.message`; string, required, nullable)
  - `processingTimeMs` (`ai-search-namespace-instance-logs-item.response.200.result.processingTimeMs`; integer, required, nullable)
  - `timestamp` (`ai-search-namespace-instance-logs-item.response.200.result.timestamp`; string, required)
    - format: `date-time`
- `result_info` (`ai-search-namespace-instance-logs-item.response.200.result_info`; object, required)
  - `count` (`ai-search-namespace-instance-logs-item.response.200.result_info.count`; integer, required)
  - `cursor` (`ai-search-namespace-instance-logs-item.response.200.result_info.cursor`; string, required, nullable)
  - `per_page` (`ai-search-namespace-instance-logs-item.response.200.result_info.per_page`; integer, required)
  - `truncated` (`ai-search-namespace-instance-logs-item.response.200.result_info.truncated`; boolean, required)
- `success` (`ai-search-namespace-instance-logs-item.response.200.success`; boolean, required)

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

- `errors` (`ai-search-namespace-instance-logs-item.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-logs-item.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-logs-item.response.400.errors.message`; string, required)
  - `path` (`ai-search-namespace-instance-logs-item.response.400.errors.path`; array of string, required)
- `success` (`ai-search-namespace-instance-logs-item.response.400.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-logs-item.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-logs-item.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-logs-item.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-logs-item.response.404.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-logs-item.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-logs-item.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-logs-item.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-logs-item.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/items/methods/logs/index.md
