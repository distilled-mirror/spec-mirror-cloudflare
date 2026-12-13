---
title: "Upsert Vectors"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upsert Vectors

Path: API Reference › Vectorize › Vectors

`POST /accounts/{account_id}/vectorize/v2/indexes/{index_name}/upsert`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}/upsert`

Upserts vectors into the specified index, creating them if they do not exist and returns a mutation id corresponding to the vectors enqueued for upsertion.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-upsert-vector.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-upsert-vector.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Query parameters

- `unparsable-behavior` (`vectorize-upsert-vector.query.unparsable-behavior`; string, optional) — Behavior for ndjson parse failures.
  - one of `"error"`, `"discard"`

## Request body (application/x-ndjson)

_Required._

Type: `string`

- format: `binary` · example: `"@/path/to/vectors.ndjson"`

## Example request

```json
"@/path/to/vectors.ndjson"
```

## Code samples

### cf CLI

```cf
cf vectorize vectors upsert <index-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME/upsert \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/x-ndjson' \
    --data-binary '@/path/to/vectors.ndjson'
```

### TypeScript

```typescript
import fs from 'fs';
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.vectorize.indexes.upsert('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: fs.createReadStream('path/to/file'),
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
response = client.vectorize.indexes.upsert(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=b"Example data",
)
print(response.mutation_id)
```

### Go

```go
package main

import (
  "bytes"
  "context"
  "fmt"
  "io"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/vectorize"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Vectorize.Indexes.Upsert(
    context.TODO(),
    "example-index",
    vectorize.IndexUpsertParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: io.Reader(bytes.NewBuffer([]byte("Example data"))),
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

Upsert Vectors Response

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

- `errors` (`vectorize-upsert-vector.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-upsert-vector.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-upsert-vector.response.200.errors.message`; string, required)
- `messages` (`vectorize-upsert-vector.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-upsert-vector.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-upsert-vector.response.200.messages.message`; string, required)
- `result` (`vectorize-upsert-vector.response.200.result`; object, required)
  - `mutationId` (`vectorize-upsert-vector.response.200.result.mutationId`; string, optional) — The unique identifier for the async mutation operation containing the changeset.
    - format: `uuid` · maxLength: `36` · example: `"0000aaaa-11bb-22cc-33dd-444444eeeeee"`
- `success` (`vectorize-upsert-vector.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Upsert Vectors Failure Response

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

- `errors` (`vectorize-upsert-vector.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-upsert-vector.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-upsert-vector.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-upsert-vector.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/vectors/methods/upsert/index.md
