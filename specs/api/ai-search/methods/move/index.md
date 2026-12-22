---
title: "Move an instance to a different namespace."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Move an instance to a different namespace.

Path: API Reference › AI Search

`PATCH /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}`

Moves an instance from its current namespace to the specified target namespace. Use 'default' with --destination-namespace to move the instance back to the default namespace. Fails with 400 if the target namespace already has an instance with the same id (ids must be unique within a namespace — the same id can exist in different namespaces).

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ai-search-move-instance.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-move-instance.path.namespace`; string, required) — Current namespace of the instance.
  - example: `"production"`
- `id` (`ai-search-move-instance.path.id`; string, required) — Instance id.
  - example: `"my-blog"`

## Request body

- `new_namespace` (`ai-search-move-instance.new_namespace`; string, required) — Target namespace to move the instance into.
  - pattern: `^[a-z0-9]([a-z0-9-]{0,26}[a-z0-9])?$` · example: `"staging"`

## Example request

```json
{
  "new_namespace": "staging"
}
```

## Code samples

### cf CLI

```cf
cf ai-search move <instance-id> \
    --source-namespace <source-namespace> \
    --destination-namespace <destination-namespace>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"new_namespace":"staging"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.instances.move('my-blog', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'production',
  new_namespace: 'staging',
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
response = client.aisearch.namespaces.instances.move(
    id="my-blog",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="production",
    new_namespace="staging",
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
  response, err := client.AISearch.Namespaces.Instances.Move(
    context.TODO(),
    "production",
    "my-blog",
    ai_search.NamespaceInstanceMoveParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
      NewNamespace: cloudflare.F("staging"),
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

Instance moved.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`ai-search-move-instance.response.200.result`; object, required)
- `success` (`ai-search-move-instance.response.200.success`; boolean, required)
  - one of `true`

### 400

Ai search with this name already exist.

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

- `errors` (`ai-search-move-instance.response.400.errors`; array of object, required)
  - `code` (`ai-search-move-instance.response.400.errors.code`; number, required)
  - `message` (`ai-search-move-instance.response.400.errors.message`; string, required)
- `success` (`ai-search-move-instance.response.400.success`; boolean, required)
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

- `errors` (`ai-search-move-instance.response.404.errors`; array of object, required)
  - `code` (`ai-search-move-instance.response.404.errors.code`; number, required)
  - `message` (`ai-search-move-instance.response.404.errors.message`; string, required)
- `success` (`ai-search-move-instance.response.404.success`; boolean, required)
  - one of `false`

### 409

Instance modified concurrently please retry move; Ai search instance deletion in progress.

#### Example

```json
{
  "errors": [
    {
      "code": 7108,
      "message": "string"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`ai-search-move-instance.response.409.header.Retry-After`; string, optional) — Seconds to wait before retrying.
  - example: `"10"`

Body:

- `errors` (`ai-search-move-instance.response.409.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-move-instance.response.409.errors.1`)
      - `code` (`ai-search-move-instance.response.409.errors.1.code`; number, required)
        - one of `7108`
    - `object` (`ai-search-move-instance.response.409.errors.2`)
      - `code` (`ai-search-move-instance.response.409.errors.2.code`; number, required)
        - one of `7124`
- `success` (`ai-search-move-instance.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/methods/move/index.md
