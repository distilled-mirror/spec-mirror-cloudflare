---
title: "Delete Metadata Index"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Metadata Index

Path: API Reference › Vectorize › Metadata Indexes

`POST /accounts/{account_id}/vectorize/v2/indexes/{index_name}/metadata_index/delete`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}/metadata_index/delete`

Allow Vectorize to delete the specified metadata index.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-delete-metadata-index.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-delete-metadata-index.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Request body

_Required._

- `propertyName` (`vectorize-delete-metadata-index.propertyName`; string, required) — Specifies the metadata property for which the index must be deleted.
  - example: `"random_metadata_property"`

## Example request

```json
{
  "propertyName": "random_metadata_property"
}
```

## Code samples

### cf CLI

```cf
cf vectorize metadata-indexes delete <index-name> \
    --property-name <property-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME/metadata_index/delete \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"propertyName":"random_metadata_property"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const metadataIndex = await client.vectorize.indexes.metadataIndex.delete('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  propertyName: 'random_metadata_property',
});

console.log(metadataIndex.mutationId);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
metadata_index = client.vectorize.indexes.metadata_index.delete(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    property_name="random_metadata_property",
)
print(metadata_index.mutation_id)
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
  metadataIndex, err := client.Vectorize.Indexes.MetadataIndex.Delete(
    context.TODO(),
    "example-index",
    vectorize.IndexMetadataIndexDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      PropertyName: cloudflare.F("random_metadata_property"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", metadataIndex.MutationID)
}

```

## Responses

### 200

Delete Metadata Index Response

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

- `errors` (`vectorize-delete-metadata-index.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-delete-metadata-index.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-delete-metadata-index.response.200.errors.message`; string, required)
- `messages` (`vectorize-delete-metadata-index.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-delete-metadata-index.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-delete-metadata-index.response.200.messages.message`; string, required)
- `result` (`vectorize-delete-metadata-index.response.200.result`; object, required)
  - `mutationId` (`vectorize-delete-metadata-index.response.200.result.mutationId`; string, optional) — The unique identifier for the async mutation operation containing the changeset.
    - format: `uuid` · maxLength: `36` · example: `"0000aaaa-11bb-22cc-33dd-444444eeeeee"`
- `success` (`vectorize-delete-metadata-index.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete Metadata Index Failure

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

- `errors` (`vectorize-delete-metadata-index.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-delete-metadata-index.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-delete-metadata-index.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-delete-metadata-index.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/metadata-indexes/methods/delete/index.md
