---
title: "Batch create or replace origin cloud region mappings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch create or replace origin cloud region mappings

Path: API Reference › Cache › Origin Cloud Regions

`PUT /zones/{zone_id}/origin/cloud_regions/batch`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin/cloud_regions/batch`

Upserts up to 100 IP-to-cloud-region mappings in a single request. Items in the request body are created or replaced; mappings not included in the request body are preserved unchanged (this is a merge operation, not a full collection replacement). Each item is validated independently — valid items are applied and invalid items are returned in the `failed` array. The vendor and region for every item are validated against the list from `GET /zones/{zone_id}/origin/cloud_regions/supported_regions`.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-v2-batch-upsert.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `origin_ip` (`origin-cloud-regions-v2-batch-upsert.origin_ip`; string, required) — Origin IP address (IPv4 or IPv6). For the single PUT endpoint (`PUT /origin/cloud_regions/{origin_ip}`), this field must match the path parameter or the request will be rejected with a 400 error. For the batch PUT endpoint, this field identifies which mapping to upsert.
  - example: `"192.0.2.1"`
- `region` (`origin-cloud-regions-v2-batch-upsert.region`; string, required) — Cloud vendor region identifier. Must be a valid region for the specified vendor as returned by the supported_regions endpoint.
  - example: `"us-east-1"`
- `vendor` (`origin-cloud-regions-v2-batch-upsert.vendor`; string, required) — Cloud vendor hosting the origin. Must be one of the supported vendors.
  - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`

## Example requests

### batch_put

```json
[
  {
    "origin_ip": "192.0.2.1",
    "region": "us-east-1",
    "vendor": "aws"
  },
  {
    "origin_ip": "2001:db8::1",
    "region": "us-central1",
    "vendor": "gcp"
  }
]
```

## Code samples

### cf CLI

```cf
cf cache origin-cloud-regions bulk-replace
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin/cloud_regions/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"origin_ip":"192.0.2.1","region":"us-east-1","vendor":"aws"},{"origin_ip":"2001:db8::1","region":"us-central1","vendor":"gcp"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cache.originCloudRegions.bulkUpdate({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: [
    {
      origin_ip: '192.0.2.1',
      region: 'us-east-1',
      vendor: 'aws',
    },
    {
      origin_ip: '2001:db8::1',
      region: 'us-central1',
      vendor: 'gcp',
    },
  ],
});

console.log(response.failed);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cache.origin_cloud_regions.bulk_update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "origin_ip": "192.0.2.1",
        "region": "us-east-1",
        "vendor": "aws",
    }, {
        "origin_ip": "2001:db8::1",
        "region": "us-central1",
        "vendor": "gcp",
    }],
)
print(response.failed)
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
  response, err := client.Cache.OriginCloudRegions.BulkUpdate(context.TODO(), cache.OriginCloudRegionBulkUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: []cache.OriginCloudRegionBulkUpdateParamsBody{cache.OriginCloudRegionBulkUpdateParamsBody{
      OriginIP: cloudflare.F("192.0.2.1"),
      Region: cloudflare.F("us-east-1"),
      Vendor: cloudflare.F(cache.OriginCloudRegionBulkUpdateParamsBodyVendorAws),
    }, cache.OriginCloudRegionBulkUpdateParamsBody{
      OriginIP: cloudflare.F("2001:db8::1"),
      Region: cloudflare.F("us-central1"),
      Vendor: cloudflare.F(cache.OriginCloudRegionBulkUpdateParamsBodyVendorGcp),
    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Failed)
}

```

## Responses

### 200

Batch create or replace origin cloud region mappings successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "failed": [],
    "succeeded": [
      {
        "origin_ip": "192.0.2.1",
        "region": "us-east-1",
        "vendor": "aws"
      },
      {
        "origin_ip": "2001:db8::1",
        "region": "us-central1",
        "vendor": "gcp"
      }
    ]
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-v2-batch-upsert.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-batch-upsert.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-batch-upsert.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-v2-batch-upsert.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-v2-batch-upsert.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-v2-batch-upsert.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-v2-batch-upsert.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-v2-batch-upsert.response.200.result`; object, optional) — Response result for a batch origin cloud region operation.
  - `failed` (`origin-cloud-regions-v2-batch-upsert.response.200.result.failed`; array of object, required) — Items that could not be applied, with error details.
    - `origin_ip` (`origin-cloud-regions-v2-batch-upsert.response.200.result.failed.origin_ip`; string, required) — The origin IP address for this item.
      - example: `"192.0.2.1"`
    - `error` (`origin-cloud-regions-v2-batch-upsert.response.200.result.failed.error`; string, optional) — Error message explaining why the item failed. Present only on failed items.
    - `region` (`origin-cloud-regions-v2-batch-upsert.response.200.result.failed.region`; string, optional) — Cloud vendor region identifier. Present on succeeded items (the new value for upsert, the deleted value for delete).
      - example: `"us-east-1"`
    - `vendor` (`origin-cloud-regions-v2-batch-upsert.response.200.result.failed.vendor`; string, optional) — Cloud vendor identifier. Present on succeeded items (the new value for upsert, the deleted value for delete).
      - example: `"aws"`
  - `succeeded` (`origin-cloud-regions-v2-batch-upsert.response.200.result.succeeded`; array of object, required) — Items that were successfully applied.
    - `origin_ip` (`origin-cloud-regions-v2-batch-upsert.response.200.result.succeeded.origin_ip`; string, required) — The origin IP address for this item.
      - example: `"192.0.2.1"`
    - `error` (`origin-cloud-regions-v2-batch-upsert.response.200.result.succeeded.error`; string, optional) — Error message explaining why the item failed. Present only on failed items.
    - `region` (`origin-cloud-regions-v2-batch-upsert.response.200.result.succeeded.region`; string, optional) — Cloud vendor region identifier. Present on succeeded items (the new value for upsert, the deleted value for delete).
      - example: `"us-east-1"`
    - `vendor` (`origin-cloud-regions-v2-batch-upsert.response.200.result.succeeded.vendor`; string, optional) — Cloud vendor identifier. Present on succeeded items (the new value for upsert, the deleted value for delete).
      - example: `"aws"`

### 4XX

Batch create or replace origin cloud region mappings failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1164,
      "message": "Maximum number of IP mappings configured for zone."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-v2-batch-upsert.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-v2-batch-upsert.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-v2-batch-upsert.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-v2-batch-upsert.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/bulk-replace/index.md
