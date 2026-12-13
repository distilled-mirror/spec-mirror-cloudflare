---
title: "Get Vectorize Index"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Vectorize Index

Path: API Reference › Vectorize

`GET /accounts/{account_id}/vectorize/v2/indexes/{index_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}`

Returns the specified Vectorize Index.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`, `Vectorize Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-get-vectorize-index.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-get-vectorize-index.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Code samples

### cf CLI

```cf
cf vectorize get <index-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const createIndex = await client.vectorize.indexes.get('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(createIndex.config);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
create_index = client.vectorize.indexes.get(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(create_index.config)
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
  createIndex, err := client.Vectorize.Indexes.Get(
    context.TODO(),
    "example-index",
    vectorize.IndexGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", createIndex.Config)
}

```

## Responses

### 200

Get Vectorize Index Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "config": {
      "dimensions": 768,
      "metric": "cosine",
      "preset": "@cf/baai/bge-small-en-v1.5"
    },
    "created_on": "2022-11-15T18:25:44.442097Z",
    "description": "This is my example index.",
    "modified_on": "2022-11-15T18:25:44.442097Z",
    "name": "example-index"
  },
  "success": true
}
```

- `errors` (`vectorize-get-vectorize-index.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-get-vectorize-index.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-get-vectorize-index.response.200.errors.message`; string, required)
- `messages` (`vectorize-get-vectorize-index.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-get-vectorize-index.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-get-vectorize-index.response.200.messages.message`; string, required)
- `result` (`vectorize-get-vectorize-index.response.200.result`; object, required)
  - `config` (`vectorize-get-vectorize-index.response.200.result.config`; object, optional)
    - `dimensions` (`vectorize-get-vectorize-index.response.200.result.config.dimensions`; integer, required) — Specifies the number of dimensions for the index
      - maximum: `1536` · minimum: `1` · example: `768`
    - `metric` (`vectorize-get-vectorize-index.response.200.result.config.metric`; string, required) — Specifies the type of metric to use calculating distance.
      - one of `"cosine"`, `"euclidean"`, `"dot-product"`
    - `preset` (`vectorize-get-vectorize-index.response.200.result.config.preset`; string, optional) — Specifies the preset to use for the index.
      - one of `"@cf/baai/bge-small-en-v1.5"`, `"@cf/baai/bge-base-en-v1.5"`, `"@cf/baai/bge-large-en-v1.5"`, `"openai/text-embedding-ada-002"`, `"cohere/embed-multilingual-v2.0"` · example: `"@cf/baai/bge-small-en-v1.5"`
  - `created_on` (`vectorize-get-vectorize-index.response.200.result.created_on`; string, optional) — Specifies the timestamp the resource was created as an ISO8601 string.
    - format: `date-time` · example: `"2022-11-15T18:25:44.442097Z"`
  - `description` (`vectorize-get-vectorize-index.response.200.result.description`; string, optional) — Specifies the description of the index.
    - example: `"This is my example index."`
  - `modified_on` (`vectorize-get-vectorize-index.response.200.result.modified_on`; string, optional) — Specifies the timestamp the resource was modified as an ISO8601 string.
    - format: `date-time` · example: `"2022-11-15T18:25:44.442097Z"`
  - `name` (`vectorize-get-vectorize-index.response.200.result.name`; string, optional)
    - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`
- `success` (`vectorize-get-vectorize-index.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Vectorize Index Failure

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

- `errors` (`vectorize-get-vectorize-index.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-get-vectorize-index.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-get-vectorize-index.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-get-vectorize-index.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/methods/get/index.md
