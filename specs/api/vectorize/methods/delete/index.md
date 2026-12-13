---
title: "Delete Vectorize Index"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Vectorize Index

Path: API Reference › Vectorize

`DELETE /accounts/{account_id}/vectorize/v2/indexes/{index_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}`

Deletes the specified Vectorize Index.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-delete-vectorize-index.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-delete-vectorize-index.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Code samples

### cf CLI

```cf
cf vectorize delete <index-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const index = await client.vectorize.indexes.delete('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(index);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
index = client.vectorize.indexes.delete(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(index)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/vectorize"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  index, err := client.Vectorize.Indexes.Delete(
    context.TODO(),
    "example-index",
    vectorize.IndexDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", index)
}

```

## Responses

### 200

Delete Vectorize Index Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`vectorize-delete-vectorize-index.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-delete-vectorize-index.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-delete-vectorize-index.response.200.errors.message`; string, required)
- `messages` (`vectorize-delete-vectorize-index.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-delete-vectorize-index.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-delete-vectorize-index.response.200.messages.message`; string, required)
- `result` (`vectorize-delete-vectorize-index.response.200.result`; object, required, nullable)
- `success` (`vectorize-delete-vectorize-index.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete Vectorize Index Failure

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
  "result": null,
  "success": false
}
```

- `errors` (`vectorize-delete-vectorize-index.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-delete-vectorize-index.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-delete-vectorize-index.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-delete-vectorize-index.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/methods/delete/index.md
