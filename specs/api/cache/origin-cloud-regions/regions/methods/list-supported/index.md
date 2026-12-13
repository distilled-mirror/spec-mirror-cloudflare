---
title: "List supported cloud vendors and regions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List supported cloud vendors and regions

Path: API Reference › Cache › Origin Cloud Regions › Regions

`GET /zones/{zone_id}/origin/cloud_regions/supported_regions`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin/cloud_regions/supported_regions`

Returns the cloud vendors and regions that are valid values for origin cloud region mappings. Each region includes the Tiered Cache upper-tier colocation codes that will be used for cache routing when a mapping targeting that region is active. Requires the zone to have Tiered Cache enabled.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-v2-supported-regions.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf cache origin-cloud-regions regions list-supported
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin/cloud_regions/supported_regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cache.originCloudRegions.supportedRegions({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.obtained_codes);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cache.origin_cloud_regions.supported_regions(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.obtained_codes)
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
  response, err := client.Cache.OriginCloudRegions.SupportedRegions(context.TODO(), cache.OriginCloudRegionSupportedRegionsParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ObtainedCodes)
}

```

## Responses

### 200

List supported cloud vendors and regions response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "obtained_codes": true,
    "vendors": {
      "aws": [
        {
          "name": "us-east-1",
          "upper_tier_colos": [
            "IAD",
            "EWR"
          ]
        },
        {
          "name": "us-west-2",
          "upper_tier_colos": [
            "SEA"
          ]
        }
      ],
      "gcp": [
        {
          "name": "us-central1",
          "upper_tier_colos": [
            "ORD"
          ]
        }
      ]
    }
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-v2-supported-regions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-supported-regions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-supported-regions.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-v2-supported-regions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-supported-regions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-supported-regions.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-v2-supported-regions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-v2-supported-regions.response.200.result`; object, optional) — Cloud vendors and their supported regions for origin cloud region mappings.
  - `obtained_codes` (`origin-cloud-regions-v2-supported-regions.response.200.result.obtained_codes`; boolean, required) — Whether Cloudflare airport codes (IATA colo identifiers) were successfully resolved for the `upper_tier_colos` field on each region. When `false`, the `upper_tier_colos` arrays may be empty or incomplete.
  - `vendors` (`origin-cloud-regions-v2-supported-regions.response.200.result.vendors`; map of array\<object\>, required) — Map of vendor name to list of supported regions.

### 4XX

List supported cloud vendors and regions failure.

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

- `errors` (`origin-cloud-regions-v2-supported-regions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-v2-supported-regions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-v2-supported-regions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-v2-supported-regions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/regions/methods/list-supported/index.md
