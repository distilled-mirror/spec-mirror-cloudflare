---
title: "List filters"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List filters

> **Deprecated.**

Path: API Reference › Firewall › Filters

`GET /zones/{zone_id}/filters`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/filters`

Fetches filters in a zone. You can filter the results using several optional parameters.

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`filters-list-filters.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `paused` (`filters-list-filters.query.paused`; one of, optional)
  - one of the following: `firewall_filters_components-schemas-paused`
- `expression` (`filters-list-filters.query.expression`; string, optional) — A case-insensitive string to find in the expression.
  - example: `"php"`
- `description` (`filters-list-filters.query.description`; string, optional) — A case-insensitive string to find in the description.
  - example: `"browsers"`
- `ref` (`filters-list-filters.query.ref`; string, optional) — The filter ref (a short reference tag) to search for. Must be an exact match.
  - example: `"FIL-100"`
- `page` (`filters-list-filters.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`filters-list-filters.query.per_page`; number, optional) — Number of filters per page.
  - maximum: `100` · minimum: `5` · default: `25`
- `id` (`filters-list-filters.query.id`; string, optional) — The unique identifier of the filter.
  - maxLength: `32` · minLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b61"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/filters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const firewallFilter of client.filters.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
page = client.filters.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  page, err := client.Filters.List(context.TODO(), filters.FilterListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_filter" "example_filter" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  filter_id = "372e67954025e0ba6aaa6d586b9e0b61"
}

data "cloudflare_filters" "example_filters" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "372e67954025e0ba6aaa6d586b9e0b61"
  description = "browsers"
  expression = "php"
  paused = false
  ref = "FIL-100"
}
```

## Responses

### 200

List filters response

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

- `errors` (`filters-list-filters.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`filters-list-filters.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`filters-list-filters.response.200.errors.message`; string, required)
- `messages` (`filters-list-filters.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`filters-list-filters.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`filters-list-filters.response.200.messages.message`; string, required)
- `result` (`filters-list-filters.response.200.result`; array of object, required)
  - `description` (`filters-list-filters.response.200.result.description`; string, optional) — An informative summary of the filter.
    - maxLength: `500` · example: `"Restrict access from these browsers on this address range."`
  - `expression` (`filters-list-filters.response.200.result.expression`; string, optional) — The filter expression. For more information, refer to [Expressions](https://developers.cloudflare.com/ruleset-engine/rules-language/expressions/).
    - example: `"(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155"`
  - `id` (`filters-list-filters.response.200.result.id`; string, optional) — The unique identifier of the filter.
    - maxLength: `32` · minLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b61"`
  - `paused` (`filters-list-filters.response.200.result.paused`; boolean, optional) — When true, indicates that the filter is currently paused.
    - example: `false`
  - `ref` (`filters-list-filters.response.200.result.ref`; string, optional) — A short reference tag. Allows you to select related filters.
    - maxLength: `50` · example: `"FIL-100"`
- `success` (`filters-list-filters.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`filters-list-filters.response.200.result_info`; object, optional)
  - `count` (`filters-list-filters.response.200.result_info.count`; number, optional) — Defines the total number of results for the requested service.
    - example: `1`
  - `page` (`filters-list-filters.response.200.result_info.page`; number, optional) — Defines the current page within paginated list of results.
    - example: `1`
  - `per_page` (`filters-list-filters.response.200.result_info.per_page`; number, optional) — Defines the number of results per page of results.
    - example: `20`
  - `total_count` (`filters-list-filters.response.200.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
    - example: `2000`

### 4XX

List filters response failure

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

- `errors` (`filters-list-filters.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`filters-list-filters.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`filters-list-filters.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`filters-list-filters.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/filters/methods/list/index.md
