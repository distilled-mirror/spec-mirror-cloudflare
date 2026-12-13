---
title: "List Regional Hostnames"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Regional Hostnames

Path: API Reference › Addressing › Regional Hostnames

`GET /zones/{zone_id}/addressing/regional_hostnames`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/addressing/regional_hostnames`

List all Regional Hostnames within a zone.

Accepted token permissions (at least one required): `DLS: Write`, `DLS: Read`, `DNS Read`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dls-zone-regional-hostnames-list.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf addressing regional-hostnames list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/addressing/regional_hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const regionalHostnameListResponse of client.addressing.regionalHostnames.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(regionalHostnameListResponse.created_on);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.addressing.regional_hostnames.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.created_on)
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
  page, err := client.Addressing.RegionalHostnames.List(context.TODO(), addressing.RegionalHostnameListParams{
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
data "cloudflare_regional_hostnames" "example_regional_hostnames" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List hostnames response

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
      "created_on": "2014-01-01T05:20:00.12345Z",
      "hostname": "foo.example.com",
      "region_key": "ca",
      "routing": "dns"
    }
  ]
}
```

- `errors` (`dls-zone-regional-hostnames-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dls-zone-regional-hostnames-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dls-zone-regional-hostnames-list.response.200.errors.message`; string, required)
  - `documentation_url` (`dls-zone-regional-hostnames-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`dls-zone-regional-hostnames-list.response.200.errors.source`; object, optional)
    - `pointer` (`dls-zone-regional-hostnames-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`dls-zone-regional-hostnames-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dls-zone-regional-hostnames-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dls-zone-regional-hostnames-list.response.200.messages.message`; string, required)
  - `documentation_url` (`dls-zone-regional-hostnames-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`dls-zone-regional-hostnames-list.response.200.messages.source`; object, optional)
    - `pointer` (`dls-zone-regional-hostnames-list.response.200.messages.source.pointer`; string, optional)
- `success` (`dls-zone-regional-hostnames-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`dls-zone-regional-hostnames-list.response.200.result_info`; object, optional)
  - `count` (`dls-zone-regional-hostnames-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`dls-zone-regional-hostnames-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`dls-zone-regional-hostnames-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`dls-zone-regional-hostnames-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`dls-zone-regional-hostnames-list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`dls-zone-regional-hostnames-list.response.200.result`; array of object, optional)
  - `created_on` (`dls-zone-regional-hostnames-list.response.200.result.created_on`; string, required) — When the regional hostname was created
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `hostname` (`dls-zone-regional-hostnames-list.response.200.result.hostname`; string, required) — DNS hostname to be regionalized, must be a subdomain of the zone. Wildcards are supported for one level, e.g `*.example.com`
    - example: `"foo.example.com"`
  - `region_key` (`dls-zone-regional-hostnames-list.response.200.result.region_key`; string, required) — Identifying key for the region
    - example: `"ca"`
  - `routing` (`dls-zone-regional-hostnames-list.response.200.result.routing`; string, required) — Configure which routing method to use for the regional hostname
    - default: `"dns"` · example: `"dns"`

### 4XX

Failure to list hostnames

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

- `errors` (`dls-zone-regional-hostnames-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dls-zone-regional-hostnames-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dls-zone-regional-hostnames-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dls-zone-regional-hostnames-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/regional-hostnames/methods/list/index.md
