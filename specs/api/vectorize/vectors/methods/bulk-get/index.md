---
title: "Get Vectors By Identifier"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Vectors By Identifier

Path: API Reference › Vectorize › Vectors

`POST /accounts/{account_id}/vectorize/v2/indexes/{index_name}/get_by_ids`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}/get_by_ids`

Get a set of vectors from an index by their vector identifiers.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`, `Vectorize Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-get-vectors-by-id.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-get-vectors-by-id.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Request body

_Required._

- `ids` (`vectorize-get-vectors-by-id.ids`; array of string, optional) — A list of vector identifiers to retrieve from the index indicated by the path.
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
cf vectorize vectors bulk-get \
    --index-name <index-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME/get_by_ids \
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

// Automatically fetches more pages as needed.
for await (const indexGetByIDsResponse of client.vectorize.indexes.getByIDs('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(indexGetByIDsResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.vectorize.indexes.get_by_ids(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/vectorize"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Vectorize.Indexes.GetByIDs(
    context.TODO(),
    "example-index",
    vectorize.IndexGetByIDsParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Get Vectors By Identifier Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "id": "some-vector-id",
      "metadata": {
        "another-key": "another-value",
        "customer-id": 442
      },
      "values": [
        0.812,
        0.621,
        0.261
      ]
    },
    {
      "id": "other-vector-id",
      "metadata": {
        "another-key": "with-a-value",
        "customer-id": 2151
      },
      "namespace": "namespaced",
      "values": [
        0.961,
        0.751,
        0.661
      ]
    }
  ],
  "success": true
}
```

- `errors` (`vectorize-get-vectors-by-id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-get-vectors-by-id.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-get-vectors-by-id.response.200.errors.message`; string, required)
- `messages` (`vectorize-get-vectors-by-id.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-get-vectors-by-id.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-get-vectors-by-id.response.200.messages.message`; string, required)
- `result` (`vectorize-get-vectors-by-id.response.200.result`; array of object, required) — Array of vectors with matching ids.
  - example: `[{"id":"some-vector-id","metadata":{"another-key":"another-value","customer-id":442},"values":[0.812,0.621,0.261]},{"id":"other-vector-id","metadata":{"another-key":"with-a-value","customer-id":2151},"namespace":"namespaced","values":[0.961,0.751,0.661]}]`
  - `id` (`vectorize-get-vectors-by-id.response.200.result.id`; string, optional) — Identifier for a Vector
    - maxLength: `64` · example: `"some-vector-id-023e105f4ecef8ad9ca31a8372d0c353"`
  - `metadata` (`vectorize-get-vectors-by-id.response.200.result.metadata`; object, optional)
  - `namespace` (`vectorize-get-vectors-by-id.response.200.result.namespace`; string, optional, nullable)
  - `values` (`vectorize-get-vectors-by-id.response.200.result.values`; array of number, optional)
- `success` (`vectorize-get-vectors-by-id.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Vectors By Identifier Failure Response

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

- `errors` (`vectorize-get-vectors-by-id.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-get-vectors-by-id.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-get-vectors-by-id.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-get-vectors-by-id.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/vectors/methods/bulk-get/index.md
