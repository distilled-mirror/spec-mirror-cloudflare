---
title: "List Metadata Indexes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Metadata Indexes

Path: API Reference › Vectorize › Metadata Indexes

`GET /accounts/{account_id}/vectorize/v2/indexes/{index_name}/metadata_index/list`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}/metadata_index/list`

List Metadata Indexes for the specified Vectorize Index.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`, `Vectorize Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-list-metadata-indexes.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-list-metadata-indexes.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Code samples

### cf CLI

```cf
cf vectorize metadata-indexes list \
    --index-name <index-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME/metadata_index/list \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const metadataIndices = await client.vectorize.indexes.metadataIndex.list('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(metadataIndices.metadataIndexes);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
metadata_indices = client.vectorize.indexes.metadata_index.list(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(metadata_indices.metadata_indexes)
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
  metadataIndices, err := client.Vectorize.Indexes.MetadataIndex.List(
    context.TODO(),
    "example-index",
    vectorize.IndexMetadataIndexListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", metadataIndices.MetadataIndexes)
}

```

## Responses

### 200

List Metadata Index Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "metadataIndexes": [
      {
        "indexType": "number",
        "propertyName": "some-num-prop"
      },
      {
        "indexType": "string",
        "propertyName": "some-str-prop"
      },
      {
        "indexType": "boolean",
        "propertyName": "some-bool-prop"
      }
    ]
  },
  "success": true
}
```

- `errors` (`vectorize-list-metadata-indexes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-list-metadata-indexes.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-list-metadata-indexes.response.200.errors.message`; string, required)
- `messages` (`vectorize-list-metadata-indexes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-list-metadata-indexes.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-list-metadata-indexes.response.200.messages.message`; string, required)
- `result` (`vectorize-list-metadata-indexes.response.200.result`; object, required)
  - example: `{"metadataIndexes":[{"indexType":"number","propertyName":"some-num-prop"},{"indexType":"string","propertyName":"some-str-prop"},{"indexType":"boolean","propertyName":"some-bool-prop"}]}`
  - `metadataIndexes` (`vectorize-list-metadata-indexes.response.200.result.metadataIndexes`; array of object, optional) — Array of indexed metadata properties.
    - `indexType` (`vectorize-list-metadata-indexes.response.200.result.metadataIndexes.indexType`; string, optional) — Specifies the type of indexed metadata property.
      - one of `"string"`, `"number"`, `"boolean"`
    - `propertyName` (`vectorize-list-metadata-indexes.response.200.result.metadataIndexes.propertyName`; string, optional) — Specifies the indexed metadata property.
      - example: `"random_metadata_property"`
- `success` (`vectorize-list-metadata-indexes.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List Metadata Index Failure Response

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

- `errors` (`vectorize-list-metadata-indexes.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-list-metadata-indexes.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-list-metadata-indexes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-list-metadata-indexes.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/metadata-indexes/methods/list/index.md
