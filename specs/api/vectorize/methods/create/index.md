---
title: "Create Vectorize Index"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Vectorize Index

Path: API Reference › Vectorize

`POST /accounts/{account_id}/vectorize/v2/indexes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes`

Creates and returns a new Vectorize Index.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-create-vectorize-index.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `config` (`vectorize-create-vectorize-index.config`; one of, required) — Specifies the type of configuration to use for the index.
  - one of the following:
    - `vectorize_index-dimension-configuration`
      - `dimensions` (`vectorize_index-dimension-configuration.dimensions`; integer, required) — Specifies the number of dimensions for the index
        - maximum: `1536` · minimum: `1` · example: `768`
      - `metric` (`vectorize_index-dimension-configuration.metric`; string, required) — Specifies the type of metric to use calculating distance.
        - one of `"cosine"`, `"euclidean"`, `"dot-product"`
    - `vectorize_index-preset-configuration`
      - `preset` (`vectorize_index-preset-configuration.preset`; string, required) — Specifies the preset to use for the index.
        - one of `"@cf/baai/bge-small-en-v1.5"`, `"@cf/baai/bge-base-en-v1.5"`, `"@cf/baai/bge-large-en-v1.5"`, `"openai/text-embedding-ada-002"`, `"cohere/embed-multilingual-v2.0"` · example: `"@cf/baai/bge-small-en-v1.5"`
- `name` (`vectorize-create-vectorize-index.name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`
- `description` (`vectorize-create-vectorize-index.description`; string, optional) — Specifies the description of the index.
  - example: `"This is my example index."`

## Example request

```json
{
  "config": {
    "dimensions": 768,
    "metric": "cosine"
  },
  "description": "This is my example index.",
  "name": "example-index"
}
```

## Code samples

### cf CLI

```cf
cf vectorize create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"config":{},"name":"example-index"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const createIndex = await client.vectorize.indexes.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  config: { dimensions: 768, metric: 'cosine' },
  name: 'example-index',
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
create_index = client.vectorize.indexes.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    config={
        "dimensions": 768,
        "metric": "cosine",
    },
    name="example-index",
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
  createIndex, err := client.Vectorize.Indexes.New(context.TODO(), vectorize.IndexNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Config: cloudflare.F[vectorize.IndexNewParamsConfigUnion](vectorize.IndexDimensionConfigurationParam{
      Dimensions: cloudflare.F(int64(768)),
      Metric: cloudflare.F(vectorize.IndexDimensionConfigurationMetricCosine),
    }),
    Name: cloudflare.F("example-index"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", createIndex.Config)
}

```

## Responses

### 200

Create Vectorize Index Response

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

- `errors` (`vectorize-create-vectorize-index.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-create-vectorize-index.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-create-vectorize-index.response.200.errors.message`; string, required)
- `messages` (`vectorize-create-vectorize-index.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-create-vectorize-index.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-create-vectorize-index.response.200.messages.message`; string, required)
- `result` (`vectorize-create-vectorize-index.response.200.result`; object, required)
  - `config` (`vectorize-create-vectorize-index.response.200.result.config`; object, optional)
    - `dimensions` (`vectorize-create-vectorize-index.response.200.result.config.dimensions`; integer, required) — Specifies the number of dimensions for the index
      - maximum: `1536` · minimum: `1` · example: `768`
    - `metric` (`vectorize-create-vectorize-index.response.200.result.config.metric`; string, required) — Specifies the type of metric to use calculating distance.
      - one of `"cosine"`, `"euclidean"`, `"dot-product"`
    - `preset` (`vectorize-create-vectorize-index.response.200.result.config.preset`; string, optional) — Specifies the preset to use for the index.
      - one of `"@cf/baai/bge-small-en-v1.5"`, `"@cf/baai/bge-base-en-v1.5"`, `"@cf/baai/bge-large-en-v1.5"`, `"openai/text-embedding-ada-002"`, `"cohere/embed-multilingual-v2.0"` · example: `"@cf/baai/bge-small-en-v1.5"`
  - `created_on` (`vectorize-create-vectorize-index.response.200.result.created_on`; string, optional) — Specifies the timestamp the resource was created as an ISO8601 string.
    - format: `date-time` · example: `"2022-11-15T18:25:44.442097Z"`
  - `description` (`vectorize-create-vectorize-index.response.200.result.description`; string, optional) — Specifies the description of the index.
    - example: `"This is my example index."`
  - `modified_on` (`vectorize-create-vectorize-index.response.200.result.modified_on`; string, optional) — Specifies the timestamp the resource was modified as an ISO8601 string.
    - format: `date-time` · example: `"2022-11-15T18:25:44.442097Z"`
  - `name` (`vectorize-create-vectorize-index.response.200.result.name`; string, optional)
    - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`
- `success` (`vectorize-create-vectorize-index.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create Vectorize Index Failure Response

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

- `errors` (`vectorize-create-vectorize-index.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-create-vectorize-index.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-create-vectorize-index.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-create-vectorize-index.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/methods/create/index.md
