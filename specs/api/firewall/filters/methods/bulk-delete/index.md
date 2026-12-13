---
title: "Delete filters"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete filters

> **Deprecated.**

Path: API Reference › Firewall › Filters

`DELETE /zones/{zone_id}/filters`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/filters`

Deletes one or more existing filters.

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`filters-delete-filters.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `id` (`filters-delete-filters.query.id`; array of string, required)

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/filters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "id=$ID"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.filters.bulkDelete({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  id: ['372e67954025e0ba6aaa6d586b9e0b61'],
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
response = client.filters.bulk_delete(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    id=["372e67954025e0ba6aaa6d586b9e0b61"],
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
  "github.com/cloudflare/cloudflare-go/filters"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Filters.BulkDelete(context.TODO(), filters.FilterBulkDeleteParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    ID: cloudflare.F([]string{"372e67954025e0ba6aaa6d586b9e0b61"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Delete filters response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "id": "372e67954025e0ba6aaa6d586b9e0b61"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`filters-delete-filters.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`filters-delete-filters.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`filters-delete-filters.response.200.errors.message`; string, required)
- `messages` (`filters-delete-filters.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`filters-delete-filters.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`filters-delete-filters.response.200.messages.message`; string, required)
- `result` (`filters-delete-filters.response.200.result`; array of object, required)
  - `id` (`filters-delete-filters.response.200.result.id`; string, optional) — The unique identifier of the filter.
    - maxLength: `32` · minLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b61"`
- `success` (`filters-delete-filters.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`filters-delete-filters.response.200.result_info`; object, optional)
  - `count` (`filters-delete-filters.response.200.result_info.count`; number, optional) — Defines the total number of results for the requested service.
    - example: `1`
  - `page` (`filters-delete-filters.response.200.result_info.page`; number, optional) — Defines the current page within paginated list of results.
    - example: `1`
  - `per_page` (`filters-delete-filters.response.200.result_info.per_page`; number, optional) — Defines the number of results per page of results.
    - example: `20`
  - `total_count` (`filters-delete-filters.response.200.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
    - example: `2000`

### 4XX

Delete filters response failure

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

- `errors` (`filters-delete-filters.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`filters-delete-filters.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`filters-delete-filters.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`filters-delete-filters.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/filters/methods/bulk-delete/index.md
