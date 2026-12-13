---
title: "Get an origin cloud region mapping"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an origin cloud region mapping

Path: API Reference › Cache › Origin Cloud Regions

`GET /zones/{zone_id}/origin/cloud_regions/{origin_ip}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin/cloud_regions/{origin_ip}`

Returns the cloud region mapping for a single origin IP address. The IP path parameter is normalized before lookup (RFC 5952 for IPv6). Returns 404 if the zone has no mappings or if the specified IP has no mapping.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-v2-get.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `origin_ip` (`origin-cloud-regions-v2-get.path.origin_ip`; string, required) — Origin IP address to look up. IPv4 and IPv6 are supported.
  - example: `"192.0.2.1"`

## Code samples

### cf CLI

```cf
cf cache origin-cloud-regions get <origin-ip>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin/cloud_regions/$ORIGIN_IP \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const originCloudRegion = await client.cache.originCloudRegions.get('192.0.2.1', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(originCloudRegion.origin_ip);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
origin_cloud_region = client.cache.origin_cloud_regions.get(
    origin_ip="192.0.2.1",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(origin_cloud_region.origin_ip)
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
  originCloudRegion, err := client.Cache.OriginCloudRegions.Get(
    context.TODO(),
    "192.0.2.1",
    cache.OriginCloudRegionGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", originCloudRegion.OriginIP)
}

```

### Terraform

```terraform
resource "cloudflare_origin_cloud_region" "example_origin_cloud_region" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  origin_ip = "192.0.2.1"
  region = "us-east-1"
  vendor = "aws"
}

# Import an existing cloudflare_origin_cloud_region:
# terraform import cloudflare_origin_cloud_region.example '<zone_id>/<origin_ip>'

data "cloudflare_origin_cloud_region" "example_origin_cloud_region" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  origin_ip = "192.0.2.1"
}
```

## Responses

### 200

Get origin cloud region mapping response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "modified_on": "2026-03-01T12:00:00Z",
    "origin_ip": "192.0.2.1",
    "region": "us-east-1",
    "vendor": "aws"
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-v2-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-get.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-v2-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-get.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-v2-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-v2-get.response.200.result`; object, optional) — A single origin IP-to-cloud-region mapping.
  - `origin_ip` (`origin-cloud-regions-v2-get.response.200.result.origin_ip`; string, required) — The origin IP address (IPv4 or IPv6). Normalized to canonical form (RFC 5952 for IPv6).
    - example: `"192.0.2.1"`
  - `region` (`origin-cloud-regions-v2-get.response.200.result.region`; string, required) — Cloud vendor region identifier.
    - example: `"us-east-1"`
  - `vendor` (`origin-cloud-regions-v2-get.response.200.result.vendor`; string, required) — Cloud vendor hosting the origin.
    - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`
  - `modified_on` (`origin-cloud-regions-v2-get.response.200.result.modified_on`; string, optional) — Time this mapping was last modified.
    - format: `date-time`

### 4XX

Get origin cloud region mapping failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1142,
      "message": "Unable to retrieve origin_public_cloud_region setting value. The zone setting does not exist."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-v2-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-v2-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-v2-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-v2-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/get/index.md
