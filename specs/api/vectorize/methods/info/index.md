---
title: "Get Vectorize Index Info"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Vectorize Index Info

Path: API Reference › Vectorize

`GET /accounts/{account_id}/vectorize/v2/indexes/{index_name}/info`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/vectorize/v2/indexes/{index_name}/info`

Get information about a vectorize index.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Vectorize Write`, `Vectorize Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`vectorize-index-info.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `index_name` (`vectorize-index-info.path.index_name`; string, required)
  - pattern: `^([a-z]+[a-z0-9_-]*[a-z0-9]+)$` · example: `"example-index"`

## Code samples

### cf CLI

```cf
cf vectorize info <index-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/vectorize/v2/indexes/$INDEX_NAME/info \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.vectorize.indexes.info('example-index', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.dimensions);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.vectorize.indexes.info(
    index_name="example-index",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.dimensions)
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
  response, err := client.Vectorize.Indexes.Info(
    context.TODO(),
    "example-index",
    vectorize.IndexInfoParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Dimensions)
}

```

## Responses

### 200

Get Vectorize Index Info Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "dimensions": 768,
    "processedUpToDatetime": "2024-07-22T18:25:44.442097Z",
    "processedUpToMutation": "0000aaaa-11bb-22cc-33dd-444444eeeeee",
    "vectorCount": 300000
  },
  "success": true
}
```

- `errors` (`vectorize-index-info.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-index-info.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-index-info.response.200.errors.message`; string, required)
- `messages` (`vectorize-index-info.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`vectorize-index-info.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`vectorize-index-info.response.200.messages.message`; string, required)
- `result` (`vectorize-index-info.response.200.result`; object, required)
  - `dimensions` (`vectorize-index-info.response.200.result.dimensions`; integer, optional) — Specifies the number of dimensions for the index
    - maximum: `1536` · minimum: `1` · example: `768`
  - `processedUpToDatetime` (`vectorize-index-info.response.200.result.processedUpToDatetime`; string, optional, nullable) — Specifies the timestamp the last mutation batch was processed as an ISO8601 string.
    - format: `date-time` · example: `"2024-07-22T18:25:44.442097Z"`
  - `processedUpToMutation` (`vectorize-index-info.response.200.result.processedUpToMutation`; string, optional, nullable) — The unique identifier for the async mutation operation containing the changeset.
    - format: `uuid` · maxLength: `36` · example: `"0000aaaa-11bb-22cc-33dd-444444eeeeee"`
  - `vectorCount` (`vectorize-index-info.response.200.result.vectorCount`; integer, optional) — Specifies the number of vectors present in the index
    - example: `300000`
- `success` (`vectorize-index-info.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Vectorize Index Info Failure Response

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

- `errors` (`vectorize-index-info.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`vectorize-index-info.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`vectorize-index-info.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`vectorize-index-info.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/vectorize/methods/info/index.md
