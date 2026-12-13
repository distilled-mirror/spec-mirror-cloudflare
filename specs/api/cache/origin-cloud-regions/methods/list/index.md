---
title: "List origin cloud region mappings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List origin cloud region mappings

Path: API Reference › Cache › Origin Cloud Regions

`GET /zones/{zone_id}/origin/cloud_regions`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin/cloud_regions`

Returns all IP-to-cloud-region mappings configured for the zone with pagination support. Each mapping tells Cloudflare which cloud vendor and region hosts the origin at that IP, enabling the edge to route via the nearest Tiered Cache upper-tier co-located with that cloud provider. Returns an empty array when no mappings exist.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-v2-list.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`origin-cloud-regions-v2-list.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`origin-cloud-regions-v2-list.query.per_page`; integer, optional) — Number of items per page.
  - maximum: `100` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf cache origin-cloud-regions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin/cloud_regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const originCloudRegionListResponse of client.cache.originCloudRegions.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(originCloudRegionListResponse.origin_ip);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.cache.origin_cloud_regions.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.origin_ip)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cache"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Cache.OriginCloudRegions.List(context.TODO(), cache.OriginCloudRegionListParams{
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
data "cloudflare_origin_cloud_regions" "example_origin_cloud_regions" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List origin cloud region mappings response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [],
  "result_info": {
    "count": 0,
    "page": 1,
    "per_page": 20,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-v2-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-list.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-v2-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-list.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-v2-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-v2-list.response.200.result`; array of object, required)
  - `origin_ip` (`origin-cloud-regions-v2-list.response.200.result.origin_ip`; string, required) — The origin IP address (IPv4 or IPv6). Normalized to canonical form (RFC 5952 for IPv6).
    - example: `"192.0.2.1"`
  - `region` (`origin-cloud-regions-v2-list.response.200.result.region`; string, required) — Cloud vendor region identifier.
    - example: `"us-east-1"`
  - `vendor` (`origin-cloud-regions-v2-list.response.200.result.vendor`; string, required) — Cloud vendor hosting the origin.
    - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`
  - `modified_on` (`origin-cloud-regions-v2-list.response.200.result.modified_on`; string, optional) — Time this mapping was last modified.
    - format: `date-time`
- `result_info` (`origin-cloud-regions-v2-list.response.200.result_info`; object, required) — Pagination metadata for list responses.
  - `count` (`origin-cloud-regions-v2-list.response.200.result_info.count`; integer, required) — Number of items returned in this response.
    - example: `2`
  - `page` (`origin-cloud-regions-v2-list.response.200.result_info.page`; integer, required) — Current page number.
    - example: `1`
  - `per_page` (`origin-cloud-regions-v2-list.response.200.result_info.per_page`; integer, required) — Number of items per page.
    - example: `20`
  - `total_count` (`origin-cloud-regions-v2-list.response.200.result_info.total_count`; integer, required) — Total number of mappings configured for the zone.
    - example: `2`
  - `total_pages` (`origin-cloud-regions-v2-list.response.200.result_info.total_pages`; integer, required) — Total number of pages.
    - example: `1`

### 4XX

List origin cloud region mappings failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1146,
      "message": "invalid per_page parameter, must be between 1 and 100"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-v2-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-v2-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-v2-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-v2-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/list/index.md
