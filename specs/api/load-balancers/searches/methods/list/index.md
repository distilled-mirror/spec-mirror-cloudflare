---
title: "Search Resources"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search Resources

Path: API Reference › Load Balancers › Searches

`GET /accounts/{account_id}/load_balancers/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/search`

Search for Load Balancing resources.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-load-balancer-search-search-resources.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `query` (`account-load-balancer-search-search-resources.query.query`; string, optional) — Search query term.
  - default: `""` · example: `"primary"`
- `references` (`account-load-balancer-search-search-resources.query.references`; string, optional) — The type of references to include. "*" to include both referral and referrer references. "" to not include any reference information.
  - one of `""`, `"*"`, `"referral"`, `"referrer"` · default: `""` · example: `"*"`
- `page` (`account-load-balancer-search-search-resources.query.page`; number, optional)
  - minimum: `1`
- `per_page` (`account-load-balancer-search-search-resources.query.per_page`; number, optional)
  - maximum: `1000` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf load-balancers searches list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const searchListResponse of client.loadBalancers.searches.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(searchListResponse.resources);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.load_balancers.searches.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.resources)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/load_balancers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.LoadBalancers.Searches.List(context.TODO(), load_balancers.SearchListParams{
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

Search Resources response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 20,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": {
    "resources": [
      {
        "reference_type": "referral",
        "references": [
          {
            "reference_type": "referrer",
            "resource_id": "699d98642c564d2e855e9661899b7252",
            "resource_name": "www.example.com",
            "resource_type": "load_balancer"
          },
          {
            "reference_type": "referral",
            "resource_id": "f1aba936b94213e5b8dca0c0dbf1f9cc",
            "resource_name": "Login page monitor",
            "resource_type": "monitor"
          }
        ],
        "resource_id": "17b5962d775c646f3f9725cbc7a53df4",
        "resource_name": "primary-dc-1",
        "resource_type": "pool"
      }
    ]
  }
}
```

- `errors` (`account-load-balancer-search-search-resources.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-search-search-resources.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-search-search-resources.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-search-search-resources.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-search-search-resources.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-search-search-resources.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-search-search-resources.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`account-load-balancer-search-search-resources.response.200.result_info`; object, required)
  - `count` (`account-load-balancer-search-search-resources.response.200.result_info.count`; number, optional) — Total number of results on the current page.
    - example: `20`
  - `page` (`account-load-balancer-search-search-resources.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`account-load-balancer-search-search-resources.response.200.result_info.per_page`; number, optional) — Number of results per page.
    - example: `20`
  - `total_count` (`account-load-balancer-search-search-resources.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`account-load-balancer-search-search-resources.response.200.result_info.total_pages`; number, optional) — Total number of pages available.
    - example: `100`
- `result` (`account-load-balancer-search-search-resources.response.200.result`; object, required)
  - `resources` (`account-load-balancer-search-search-resources.response.200.result.resources`; array of object, optional) — A list of resources matching the search query.
    - `reference_type` (`account-load-balancer-search-search-resources.response.200.result.resources.reference_type`; string, optional) — When listed as a reference, the type (direction) of the reference.
      - one of `"referral"`, `"referrer"`
    - `references` (`account-load-balancer-search-search-resources.response.200.result.resources.references`; array of object, optional) — A list of references to (referrer) or from (referral) this resource.
      - example: `[{"reference_type":"referrer","resource_id":"699d98642c564d2e855e9661899b7252","resource_name":"www.example.com","resource_type":"load_balancer"},{"reference_type":"referral","resource_id":"f1aba936b94213e5b8dca0c0dbf1f9cc","resource_name":"Login page monitor","resource_type":"monitor"}]`
    - `resource_id` (`account-load-balancer-search-search-resources.response.200.result.resources.resource_id`; string, optional)
      - example: `"17b5962d775c646f3f9725cbc7a53df4"`
    - `resource_name` (`account-load-balancer-search-search-resources.response.200.result.resources.resource_name`; string, optional) — The human-identifiable name of the resource.
      - example: `"primary-dc-1"`
    - `resource_type` (`account-load-balancer-search-search-resources.response.200.result.resources.resource_type`; string, optional) — The type of the resource.
      - one of `"load_balancer"`, `"monitor"`, `"pool"` · example: `"pool"`

### 4XX

Search Resources response failure.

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

- `errors` (`account-load-balancer-search-search-resources.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-search-search-resources.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-search-search-resources.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-search-search-resources.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/searches/methods/list/index.md
