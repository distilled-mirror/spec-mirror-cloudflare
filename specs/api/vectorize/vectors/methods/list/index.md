---
title: "List Vectors"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Vectors

Path: API Reference › Vectorize › Vectors

`GET /accounts/{account_id}/vectorize/v2/indexes/{index_name}/list`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}/list`

Returns a paginated list of vector identifiers from the specified index.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`, `Vectorize Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-list-vectors.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-list-vectors.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Query parameters

- `count` (`vectorize-list-vectors.query.count`; integer, optional) — Maximum number of vectors to return
  - maximum: `1000` · minimum: `1` · default: `100` · example: `50`
- `cursor` (`vectorize-list-vectors.query.cursor`; string, optional) — Cursor for pagination to get the next page of results
  - example: `"suUTaDY5PFUiRweVccnzyt9n75suNPbXHPshvCzue5mHjtj7Letjvzlza9eGj099"`

## Code samples

### cf CLI

```cf
cf vectorize vectors list \
    --index-name <index-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME/list \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.vectorize.indexes.listVectors('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
response = client.vectorize.indexes.list_vectors(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  response, err := client.Vectorize.Indexes.ListVectors(
    context.TODO(),
    "example-index",
    vectorize.IndexListVectorsParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

List Vectors Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "count": 100,
    "cursorExpirationTimestamp": "2025-08-12T20:32:52.469144957+00:00",
    "isTruncated": true,
    "nextCursor": "suUTaDY5PFUiRweVccnzyt9n75suNPbXHPshvCzue5mHjtj7Letjvzlza9eGj099",
    "totalCount": 500,
    "vectors": [
      {
        "id": "some-vector-id-023e105f4ecef8ad9ca31a8372d0c353"
      }
    ]
  },
  "success": true
}
```

- `errors` (`vectorize-list-vectors.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-list-vectors.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-list-vectors.response.200.errors.message`; string, required)
- `messages` (`vectorize-list-vectors.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-list-vectors.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-list-vectors.response.200.messages.message`; string, required)
- `result` (`vectorize-list-vectors.response.200.result`; object, required)
  - `count` (`vectorize-list-vectors.response.200.result.count`; integer, required) — Number of vectors returned in this response
    - example: `100`
  - `isTruncated` (`vectorize-list-vectors.response.200.result.isTruncated`; boolean, required) — Whether there are more vectors available beyond this response
    - example: `true`
  - `totalCount` (`vectorize-list-vectors.response.200.result.totalCount`; integer, required) — Total number of vectors in the index
    - example: `500`
  - `vectors` (`vectorize-list-vectors.response.200.result.vectors`; array of object, required) — Array of vector items
    - `id` (`vectorize-list-vectors.response.200.result.vectors.id`; string, required) — Identifier for a Vector
      - maxLength: `64` · example: `"some-vector-id-023e105f4ecef8ad9ca31a8372d0c353"`
  - `cursorExpirationTimestamp` (`vectorize-list-vectors.response.200.result.cursorExpirationTimestamp`; string, optional, nullable) — When the cursor expires as an ISO8601 string
    - format: `date-time` · example: `"2025-08-12T20:32:52.469144957+00:00"`
  - `nextCursor` (`vectorize-list-vectors.response.200.result.nextCursor`; string, optional, nullable) — Cursor for the next page of results
    - example: `"suUTaDY5PFUiRweVccnzyt9n75suNPbXHPshvCzue5mHjtj7Letjvzlza9eGj099"`
- `success` (`vectorize-list-vectors.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List Vectors Failure Response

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

- `errors` (`vectorize-list-vectors.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-list-vectors.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-list-vectors.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-list-vectors.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/vectors/methods/list/index.md
