---
title: "Delete Vectors By Identifier"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Vectors By Identifier

Path: API Reference › Vectorize › Vectors

`POST /accounts/{account_id}/vectorize/v2/indexes/{index_name}/delete_by_ids`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}/delete_by_ids`

Delete a set of vectors from an index by their vector identifiers.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-delete-vectors-by-id.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-delete-vectors-by-id.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Request body

_Required._

- `ids` (`vectorize-delete-vectors-by-id.ids`; array of string, optional) — A list of vector identifiers to delete from the index indicated by the path.
  - maxLength: `64` · example: `["5121db81354a40c6aedc3fe1ace51c59","f90eb49c2107486abdfd78c67e853430"]`

## Example request

```json
{
  "ids": [
    "5121db81354a40c6aedc3fe1ace51c59",
    "f90eb49c2107486abdfd78c67e853430"
  ]
}
```

## Code samples

### cf CLI

```cf
cf vectorize vectors bulk-delete \
    --index-name <index-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME/delete_by_ids \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ids":["5121db81354a40c6aedc3fe1ace51c59","f90eb49c2107486abdfd78c67e853430"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.vectorize.indexes.deleteByIDs('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.mutationId);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.vectorize.indexes.delete_by_ids(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.mutation_id)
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
  response, err := client.Vectorize.Indexes.DeleteByIDs(
    context.TODO(),
    "example-index",
    vectorize.IndexDeleteByIDsParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.MutationID)
}

```

## Responses

### 200

Delete Vector Identifiers Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "mutationId": "0000aaaa-11bb-22cc-33dd-444444eeeeee"
  },
  "success": true
}
```

- `errors` (`vectorize-delete-vectors-by-id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-delete-vectors-by-id.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-delete-vectors-by-id.response.200.errors.message`; string, required)
- `messages` (`vectorize-delete-vectors-by-id.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-delete-vectors-by-id.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-delete-vectors-by-id.response.200.messages.message`; string, required)
- `result` (`vectorize-delete-vectors-by-id.response.200.result`; object, required)
  - `mutationId` (`vectorize-delete-vectors-by-id.response.200.result.mutationId`; string, optional) — The unique identifier for the async mutation operation containing the changeset.
    - format: `uuid` · maxLength: `36` · example: `"0000aaaa-11bb-22cc-33dd-444444eeeeee"`
- `success` (`vectorize-delete-vectors-by-id.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete Vector Identifiers Failure Response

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

- `errors` (`vectorize-delete-vectors-by-id.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-delete-vectors-by-id.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-delete-vectors-by-id.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-delete-vectors-by-id.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/vectors/methods/bulk-delete/index.md
