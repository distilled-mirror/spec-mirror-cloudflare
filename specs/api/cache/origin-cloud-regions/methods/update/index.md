---
title: "Create or replace an origin cloud region mapping"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create or replace an origin cloud region mapping

Path: API Reference › Cache › Origin Cloud Regions

`PUT /zones/{zone_id}/origin/cloud_regions/{origin_ip}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin/cloud_regions/{origin_ip}`

Creates a new IP-to-cloud-region mapping or replaces the existing mapping for the specified IP. PUT is idempotent — calling it repeatedly with the same body produces the same result. The IP path parameter is normalized to canonical form (RFC 5952 for IPv6) before storage. The vendor and region are validated against the list from `GET /zones/{zone_id}/origin/cloud_regions/supported_regions`. Returns 400 if the `origin_ip` in the body does not match the URL path parameter. Returns 403 (code 1164) when the zone has reached the limit of 3,500 IP mappings.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-v2-upsert.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `origin_ip` (`origin-cloud-regions-v2-upsert.path.origin_ip`; string, required) — Origin IP address to create or replace.
  - example: `"192.0.2.1"`

## Request body

_Required._

- `origin_ip` (`origin-cloud-regions-v2-upsert.origin_ip`; string, required) — Origin IP address (IPv4 or IPv6). For the single PUT endpoint (`PUT /origin/cloud_regions/{origin_ip}`), this field must match the path parameter or the request will be rejected with a 400 error. For the batch PUT endpoint, this field identifies which mapping to upsert.
  - example: `"192.0.2.1"`
- `region` (`origin-cloud-regions-v2-upsert.region`; string, required) — Cloud vendor region identifier. Must be a valid region for the specified vendor as returned by the supported_regions endpoint.
  - example: `"us-east-1"`
- `vendor` (`origin-cloud-regions-v2-upsert.vendor`; string, required) — Cloud vendor hosting the origin. Must be one of the supported vendors.
  - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`

## Example requests

### aws

```json
{
  "origin_ip": "192.0.2.1",
  "region": "us-east-1",
  "vendor": "aws"
}
```

## Code samples

### cf CLI

```cf
cf cache origin-cloud-regions update <origin-ip> \
    --region <region> \
    --vendor <vendor>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin/cloud_regions/$ORIGIN_IP \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"origin_ip":"192.0.2.1","region":"us-east-1","vendor":"aws"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const originCloudRegion = await client.cache.originCloudRegions.update('192.0.2.1', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  origin_ip: '192.0.2.1',
  region: 'us-east-1',
  vendor: 'aws',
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
origin_cloud_region = client.cache.origin_cloud_regions.update(
    path_origin_ip="192.0.2.1",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    body_origin_ip="192.0.2.1",
    region="us-east-1",
    vendor="aws",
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
  originCloudRegion, err := client.Cache.OriginCloudRegions.Update(
    context.TODO(),
    "192.0.2.1",
    cache.OriginCloudRegionUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      OriginIP: cloudflare.F("192.0.2.1"),
      Region: cloudflare.F("us-east-1"),
      Vendor: cloudflare.F(cache.OriginCloudRegionUpdateParamsVendorAws),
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
```

## Responses

### 200

Create or replace origin cloud region mapping response.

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

- `errors` (`origin-cloud-regions-v2-upsert.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-upsert.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-upsert.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-v2-upsert.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-upsert.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-upsert.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-v2-upsert.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-v2-upsert.response.200.result`; object, optional) — A single origin IP-to-cloud-region mapping.
  - `origin_ip` (`origin-cloud-regions-v2-upsert.response.200.result.origin_ip`; string, required) — The origin IP address (IPv4 or IPv6). Normalized to canonical form (RFC 5952 for IPv6).
    - example: `"192.0.2.1"`
  - `region` (`origin-cloud-regions-v2-upsert.response.200.result.region`; string, required) — Cloud vendor region identifier.
    - example: `"us-east-1"`
  - `vendor` (`origin-cloud-regions-v2-upsert.response.200.result.vendor`; string, required) — Cloud vendor hosting the origin.
    - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`
  - `modified_on` (`origin-cloud-regions-v2-upsert.response.200.result.modified_on`; string, optional) — Time this mapping was last modified.
    - format: `date-time`

### 4XX

Create or replace origin cloud region mapping failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1157,
      "message": "The vendor provided doesn't exist or the region provided does not exist for the specified cloud vendor"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-v2-upsert.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-v2-upsert.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-v2-upsert.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-v2-upsert.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/update/index.md
