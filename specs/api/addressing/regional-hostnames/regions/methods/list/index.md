---
title: "List Regions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Regions

Path: API Reference › Addressing › Regional Hostnames › Regions

`GET /accounts/{account_id}/addressing/regional_hostnames/regions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/regional_hostnames/regions`

List all Regional Services regions available for use by this account.

Accepted token permissions (at least one required): `DLS: Write`, `DLS: Read`, `DNS Read`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dls-account-regional-hostnames-list-regions.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf addressing regional-hostnames regions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/regional_hostnames/regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const regionListResponse of client.addressing.regionalHostnames.regions.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(regionListResponse.key);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.addressing.regional_hostnames.regions.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.key)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/addressing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Addressing.RegionalHostnames.Regions.List(context.TODO(), addressing.RegionalHostnameRegionListParams{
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

List regions response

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
      "key": "ca",
      "label": "Canada"
    }
  ]
}
```

- `errors` (`dls-account-regional-hostnames-list-regions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dls-account-regional-hostnames-list-regions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dls-account-regional-hostnames-list-regions.response.200.errors.message`; string, required)
  - `documentation_url` (`dls-account-regional-hostnames-list-regions.response.200.errors.documentation_url`; string, optional)
  - `source` (`dls-account-regional-hostnames-list-regions.response.200.errors.source`; object, optional)
    - `pointer` (`dls-account-regional-hostnames-list-regions.response.200.errors.source.pointer`; string, optional)
- `messages` (`dls-account-regional-hostnames-list-regions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dls-account-regional-hostnames-list-regions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dls-account-regional-hostnames-list-regions.response.200.messages.message`; string, required)
  - `documentation_url` (`dls-account-regional-hostnames-list-regions.response.200.messages.documentation_url`; string, optional)
  - `source` (`dls-account-regional-hostnames-list-regions.response.200.messages.source`; object, optional)
    - `pointer` (`dls-account-regional-hostnames-list-regions.response.200.messages.source.pointer`; string, optional)
- `success` (`dls-account-regional-hostnames-list-regions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`dls-account-regional-hostnames-list-regions.response.200.result_info`; object, optional)
  - `count` (`dls-account-regional-hostnames-list-regions.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`dls-account-regional-hostnames-list-regions.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`dls-account-regional-hostnames-list-regions.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`dls-account-regional-hostnames-list-regions.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`dls-account-regional-hostnames-list-regions.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`dls-account-regional-hostnames-list-regions.response.200.result`; array of object, optional)
  - `key` (`dls-account-regional-hostnames-list-regions.response.200.result.key`; string, optional) — Identifying key for the region
    - example: `"ca"`
  - `label` (`dls-account-regional-hostnames-list-regions.response.200.result.label`; string, optional) — Human-readable text label for the region
    - example: `"Canada"`

### 4XX

Failure to list regions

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

- `errors` (`dls-account-regional-hostnames-list-regions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dls-account-regional-hostnames-list-regions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dls-account-regional-hostnames-list-regions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dls-account-regional-hostnames-list-regions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/regional-hostnames/regions/methods/list/index.md
