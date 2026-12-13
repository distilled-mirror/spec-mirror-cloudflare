---
title: "Search Worker Scripts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search Worker Scripts

Path: API Reference › Workers › Scripts

`GET /accounts/{account_id}/workers/scripts-search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts-search`

Search for Worker scripts in an account.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-script-search-workers.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `name` (`worker-script-search-workers.query.name`; string, optional) — Worker name to search for. Both exact and partial matches are returned.
  - example: `"my-worker"`
- `id` (`worker-script-search-workers.query.id`; string, optional) — Worker ID (also called tag) to search for. Only exact matches are returned.
  - example: `"bdf3567828824b74aadd550004cf4913"`
- `order_by` (`worker-script-search-workers.query.order_by`; string, optional) — Property to sort results by. Results are sorted in ascending order.
  - one of `"created_on"`, `"modified_on"`, `"name"` · default: `"name"` · example: `"created_on"`
- `page` (`worker-script-search-workers.query.page`; integer, optional) — Current page.
  - minimum: `1` · default: `1`
- `per_page` (`worker-script-search-workers.query.per_page`; integer, optional) — Items per page.
  - maximum: `100` · minimum: `1` · default: `10`

## Code samples

### cf CLI

```cf
cf workers scripts search
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts-search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.workers.scripts.search({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.workers.scripts.search(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Workers.Scripts.Search(context.TODO(), workers.ScriptSearchParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Search Workers success.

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
      "created_on": "2017-01-01T00:00:00Z",
      "environment_is_default": true,
      "environment_name": "production",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "modified_on": "2017-01-01T00:00:00Z",
      "script_name": "this-is_my_script-01",
      "service_name": "my-service"
    }
  ]
}
```

- `errors` (`worker-script-search-workers.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-search-workers.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-search-workers.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-script-search-workers.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-script-search-workers.response.200.errors.source`; object, optional)
    - `pointer` (`worker-script-search-workers.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-script-search-workers.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-search-workers.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-search-workers.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-script-search-workers.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-script-search-workers.response.200.messages.source`; object, optional)
    - `pointer` (`worker-script-search-workers.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-script-search-workers.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-script-search-workers.response.200.result`; array of object, required)
  - `created_on` (`worker-script-search-workers.response.200.result.created_on`; string, required) — When the script was created.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `id` (`worker-script-search-workers.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_on` (`worker-script-search-workers.response.200.result.modified_on`; string, required) — When the script was last modified.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `script_name` (`worker-script-search-workers.response.200.result.script_name`; string, required) — Name of the script.
    - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`
  - `environment_is_default` (`worker-script-search-workers.response.200.result.environment_is_default`; boolean, optional) — Whether the environment is the default environment.
    - example: `true`
  - `environment_name` (`worker-script-search-workers.response.200.result.environment_name`; string, optional) — Name of the environment.
    - example: `"production"`
  - `service_name` (`worker-script-search-workers.response.200.result.service_name`; string, optional) — Name of the service.
    - example: `"my-service"`
- `result_info` (`worker-script-search-workers.response.200.result_info`; object, optional)
  - `count` (`worker-script-search-workers.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`worker-script-search-workers.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`worker-script-search-workers.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`worker-script-search-workers.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`worker-script-search-workers.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Search Workers failure.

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

- `errors` (`worker-script-search-workers.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-script-search-workers.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-script-search-workers.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-script-search-workers.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/scripts/methods/search/index.md
