---
title: "Update filters"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update filters

> **Deprecated.**

Path: API Reference › Firewall › Filters

`PUT /zones/{zone_id}/filters`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/filters`

Updates one or more existing filters.

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`filters-update-filters.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `description` (`filters-update-filters.description`; string, optional) — An informative summary of the filter.
  - maxLength: `500` · example: `"Restrict access from these browsers on this address range."`
- `expression` (`filters-update-filters.expression`; string, optional) — The filter expression. For more information, refer to [Expressions](https://developers.cloudflare.com/ruleset-engine/rules-language/expressions/).
  - example: `"(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155"`
- `paused` (`filters-update-filters.paused`; boolean, optional) — When true, indicates that the filter is currently paused.
  - example: `false`
- `ref` (`filters-update-filters.ref`; string, optional) — A short reference tag. Allows you to select related filters.
  - maxLength: `50` · example: `"FIL-100"`

## Example request

```json
[
  {
    "description": "Restrict access from these browsers on this address range.",
    "expression": "(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155",
    "paused": false,
    "ref": "FIL-100"
  }
]
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/filters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const firewallFilter of client.filters.bulkUpdate({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: [{}],
})) {
  console.log(firewallFilter.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.filters.bulk_update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{}],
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
  "github.com/cloudflare/cloudflare-go/filters"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Filters.BulkUpdate(context.TODO(), filters.FilterBulkUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: []filters.FilterBulkUpdateParamsBody{filters.FilterBulkUpdateParamsBody{

    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Update filters response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "description": "Restrict access from these browsers on this address range.",
      "expression": "(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155",
      "id": "372e67954025e0ba6aaa6d586b9e0b61",
      "paused": false,
      "ref": "FIL-100"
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

- `errors` (`filters-update-filters.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`filters-update-filters.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`filters-update-filters.response.200.errors.message`; string, required)
- `messages` (`filters-update-filters.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`filters-update-filters.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`filters-update-filters.response.200.messages.message`; string, required)
- `result` (`filters-update-filters.response.200.result`; array of object, required)
  - `description` (`filters-update-filters.response.200.result.description`; string, optional) — An informative summary of the filter.
    - maxLength: `500` · example: `"Restrict access from these browsers on this address range."`
  - `expression` (`filters-update-filters.response.200.result.expression`; string, optional) — The filter expression. For more information, refer to [Expressions](https://developers.cloudflare.com/ruleset-engine/rules-language/expressions/).
    - example: `"(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155"`
  - `id` (`filters-update-filters.response.200.result.id`; string, optional) — The unique identifier of the filter.
    - maxLength: `32` · minLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b61"`
  - `paused` (`filters-update-filters.response.200.result.paused`; boolean, optional) — When true, indicates that the filter is currently paused.
    - example: `false`
  - `ref` (`filters-update-filters.response.200.result.ref`; string, optional) — A short reference tag. Allows you to select related filters.
    - maxLength: `50` · example: `"FIL-100"`
- `success` (`filters-update-filters.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`filters-update-filters.response.200.result_info`; object, optional)
  - `count` (`filters-update-filters.response.200.result_info.count`; number, optional) — Defines the total number of results for the requested service.
    - example: `1`
  - `page` (`filters-update-filters.response.200.result_info.page`; number, optional) — Defines the current page within paginated list of results.
    - example: `1`
  - `per_page` (`filters-update-filters.response.200.result_info.per_page`; number, optional) — Defines the number of results per page of results.
    - example: `20`
  - `total_count` (`filters-update-filters.response.200.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
    - example: `2000`

### 4XX

Update filters response failure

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

- `errors` (`filters-update-filters.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`filters-update-filters.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`filters-update-filters.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`filters-update-filters.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/filters/methods/bulk-update/index.md
