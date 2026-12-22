---
title: "Download Item Content."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download Item Content.

Path: API Reference › AI Search › Items

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}/download`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item_id}/download`

Downloads the raw file content for a specific item from the managed AI Search instance storage.

Accepted token permissions (at least one required): `AI Search Write`, `AI Search Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-get-item-content.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `item_id` (`ai-search-namespace-instance-get-item-content.path.item_id`; string, required)
- `account_id` (`ai-search-namespace-instance-get-item-content.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-get-item-content.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Code samples

### cf CLI

```cf
cf ai-search items download <item-id> \
    --namespace <namespace> \
    --instance-id <instance-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/items/$ITEM_ID/download \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.instances.items.download('item_id', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
  id: 'my-ai-search',
});

console.log(response);

const content = await response.blob();
console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.aisearch.namespaces.instances.items.download(
    item_id="item_id",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
    id="my-ai-search",
)
print(response)
content = response.read()
print(content)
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
  response, err := client.AISearch.Namespaces.Instances.Items.Download(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    "item_id",
    ai_search.NamespaceInstanceItemDownloadParams{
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

Raw file content.

#### Example

```text
string
```

#### Body (application/octet-stream)

Type: `string`

- format: `binary`

### 400

This operation requires a managed instance; Content download not available for external source items; Ai search is paused.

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

- `errors` (`ai-search-namespace-instance-get-item-content.response.400.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-instance-get-item-content.response.400.errors.1`)
      - `code` (`ai-search-namespace-instance-get-item-content.response.400.errors.1.code`; number, required)
        - one of `7053`
    - `object` (`ai-search-namespace-instance-get-item-content.response.400.errors.2`)
      - `code` (`ai-search-namespace-instance-get-item-content.response.400.errors.2.code`; number, required)
        - one of `7059`
    - `object` (`ai-search-namespace-instance-get-item-content.response.400.errors.3`)
      - `code` (`ai-search-namespace-instance-get-item-content.response.400.errors.3.code`; number, required)
        - one of `7032`
- `success` (`ai-search-namespace-instance-get-item-content.response.400.success`; boolean, required)
  - one of `false`

### 403

Items in this instance were crawled from a public site for search and AI input only. Full page content isn't available for download; use the search endpoint to retrieve cited excerpts.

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

- `errors` (`ai-search-namespace-instance-get-item-content.response.403.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-get-item-content.response.403.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-get-item-content.response.403.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-get-item-content.response.403.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-get-item-content.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-get-item-content.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-get-item-content.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-get-item-content.response.404.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-get-item-content.response.409.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-get-item-content.response.409.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-get-item-content.response.409.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-get-item-content.response.409.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-get-item-content.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-get-item-content.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-get-item-content.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-get-item-content.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/items/methods/download/index.md
