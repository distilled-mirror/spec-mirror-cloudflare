---
title: "List Durable Object Namespaces"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Durable Object Namespaces

Path: API Reference › Durable Objects › Namespaces

`GET /accounts/{account_id}/workers/durable_objects/namespaces`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/durable_objects/namespaces`

Returns the Durable Object namespaces owned by an account.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`durable-objects-namespace-list-namespaces.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`durable-objects-namespace-list-namespaces.query.page`; integer, optional) — Current page.
  - minimum: `1` · default: `1`
- `per_page` (`durable-objects-namespace-list-namespaces.query.per_page`; integer, optional) — Items per-page.
  - maximum: `1000` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf durable-objects namespaces list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/durable_objects/namespaces \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const namespace of client.durableObjects.namespaces.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(namespace.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.durable_objects.namespaces.list(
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
  "github.com/cloudflare/cloudflare-go/durable_objects"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.DurableObjects.Namespaces.List(context.TODO(), durable_objects.NamespaceListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Namespaces response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "class": "string",
      "id": "string",
      "name": "string",
      "script": "string",
      "use_sqlite": true
    }
  ]
}
```

- `errors` (`durable-objects-namespace-list-namespaces.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`durable-objects-namespace-list-namespaces.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`durable-objects-namespace-list-namespaces.response.200.errors.message`; string, required)
  - `documentation_url` (`durable-objects-namespace-list-namespaces.response.200.errors.documentation_url`; string, optional)
  - `source` (`durable-objects-namespace-list-namespaces.response.200.errors.source`; object, optional)
    - `pointer` (`durable-objects-namespace-list-namespaces.response.200.errors.source.pointer`; string, optional)
- `messages` (`durable-objects-namespace-list-namespaces.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`durable-objects-namespace-list-namespaces.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`durable-objects-namespace-list-namespaces.response.200.messages.message`; string, required)
  - `documentation_url` (`durable-objects-namespace-list-namespaces.response.200.messages.documentation_url`; string, optional)
  - `source` (`durable-objects-namespace-list-namespaces.response.200.messages.source`; object, optional)
    - `pointer` (`durable-objects-namespace-list-namespaces.response.200.messages.source.pointer`; string, optional)
- `success` (`durable-objects-namespace-list-namespaces.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`durable-objects-namespace-list-namespaces.response.200.result_info`; object, optional)
  - `count` (`durable-objects-namespace-list-namespaces.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`durable-objects-namespace-list-namespaces.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`durable-objects-namespace-list-namespaces.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`durable-objects-namespace-list-namespaces.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`durable-objects-namespace-list-namespaces.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`durable-objects-namespace-list-namespaces.response.200.result`; array of object, optional)
  - `class` (`durable-objects-namespace-list-namespaces.response.200.result.class`; string, optional)
  - `id` (`durable-objects-namespace-list-namespaces.response.200.result.id`; string, optional)
  - `name` (`durable-objects-namespace-list-namespaces.response.200.result.name`; string, optional)
  - `script` (`durable-objects-namespace-list-namespaces.response.200.result.script`; string, optional)
  - `use_sqlite` (`durable-objects-namespace-list-namespaces.response.200.result.use_sqlite`; boolean, optional)

### 4XX

List Namespaces response failure.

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

- `errors` (`durable-objects-namespace-list-namespaces.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`durable-objects-namespace-list-namespaces.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`durable-objects-namespace-list-namespaces.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`durable-objects-namespace-list-namespaces.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/durable-objects/namespaces/methods/list/index.md
