---
title: "Query Vectors"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query Vectors

Path: API Reference › Vectorize › Vectors

`POST /accounts/{account_id}/vectorize/v2/indexes/{index_name}/query`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}/query`

Finds vectors closest to a given vector in an index.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`, `Vectorize Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-query-vector.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-query-vector.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Request body

_Required._

- `vector` (`vectorize-query-vector.vector`; array of number, required) — The search vector that will be used to find the nearest neighbors.
  - example: `[0.5,0.5,0.5]`
- `filter` (`vectorize-query-vector.filter`; object, optional) — A metadata filter expression used to limit nearest neighbor results.
  - example: `{"has_viewed":{"$ne":true},"streaming_platform":"netflix"}`
- `returnMetadata` (`vectorize-query-vector.returnMetadata`; string, optional) — Whether to return no metadata, indexed metadata or all metadata associated with the closest vectors.
  - one of `"none"`, `"indexed"`, `"all"` · default: `"none"`
- `returnValues` (`vectorize-query-vector.returnValues`; boolean, optional) — Whether to return the values associated with the closest vectors.
  - default: `false`
- `topK` (`vectorize-query-vector.topK`; number, optional) — The number of nearest neighbors to find.
  - default: `5` · example: `5`

## Example request

```json
{
  "filter": {
    "has_viewed": {
      "$ne": true
    },
    "streaming_platform": "netflix"
  },
  "returnMetadata": "none",
  "returnValues": false,
  "topK": 5,
  "vector": [
    0.5,
    0.5,
    0.5
  ]
}
```

## Code samples

### cf CLI

```cf
cf vectorize vectors query <index-name> \
    --vector <vector>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME/query \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"vector":[0.5,0.5,0.5]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.vectorize.indexes.query('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  vector: [0.5, 0.5, 0.5],
});

console.log(response.count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.vectorize.indexes.query(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    vector=[0.5, 0.5, 0.5],
)
print(response.count)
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
  response, err := client.Vectorize.Indexes.Query(
    context.TODO(),
    "example-index",
    vectorize.IndexQueryParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Vector: cloudflare.F([]float64{0.500000, 0.500000, 0.500000}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Count)
}

```

## Responses

### 200

Query Vectors Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "count": 0,
    "matches": [
      {
        "id": "some-vector-id-023e105f4ecef8ad9ca31a8372d0c353",
        "metadata": {},
        "namespace": "string",
        "score": 0,
        "values": [
          0
        ]
      }
    ]
  },
  "success": true
}
```

- `errors` (`vectorize-query-vector.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-query-vector.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-query-vector.response.200.errors.message`; string, required)
- `messages` (`vectorize-query-vector.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-query-vector.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-query-vector.response.200.messages.message`; string, required)
- `result` (`vectorize-query-vector.response.200.result`; object, required)
  - `count` (`vectorize-query-vector.response.200.result.count`; integer, optional) — Specifies the count of vectors returned by the search
  - `matches` (`vectorize-query-vector.response.200.result.matches`; array of object, optional) — Array of vectors matched by the search
    - `id` (`vectorize-query-vector.response.200.result.matches.id`; string, optional) — Identifier for a Vector
      - maxLength: `64` · example: `"some-vector-id-023e105f4ecef8ad9ca31a8372d0c353"`
    - `metadata` (`vectorize-query-vector.response.200.result.matches.metadata`; object, optional, nullable)
    - `namespace` (`vectorize-query-vector.response.200.result.matches.namespace`; string, optional, nullable)
    - `score` (`vectorize-query-vector.response.200.result.matches.score`; number, optional) — The score of the vector according to the index's distance metric
    - `values` (`vectorize-query-vector.response.200.result.matches.values`; array of number, optional, nullable)
- `success` (`vectorize-query-vector.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Query Vectors Failure Response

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

- `errors` (`vectorize-query-vector.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-query-vector.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-query-vector.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-query-vector.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/vectors/methods/query/index.md
