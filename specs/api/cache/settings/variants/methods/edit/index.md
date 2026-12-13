---
title: "Change variants setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change variants setting

Path: API Reference › Cache › Settings › Variants

`PATCH /zones/{zone_id}/cache/variants`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/variants`

Variant support enables caching variants of images with certain file extensions in addition to the original. This only applies when the origin server sends the 'Vary: Accept' response header. If the origin server sends 'Vary: Accept' but does not serve the variant requested, the response will not be cached. This will be indicated with BYPASS cache status in the response headers.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-change-variants-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`zone-cache-settings-change-variants-setting.value`; object, required) — Value of the zone setting.
  - `avif` (`zone-cache-settings-change-variants-setting.value.avif`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for avif.
    - example: `["image/webp","image/jpeg"]`
  - `bmp` (`zone-cache-settings-change-variants-setting.value.bmp`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for bmp.
    - example: `["image/webp","image/jpeg"]`
  - `gif` (`zone-cache-settings-change-variants-setting.value.gif`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for gif.
    - example: `["image/webp","image/jpeg"]`
  - `jp2` (`zone-cache-settings-change-variants-setting.value.jp2`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for jp2.
    - example: `["image/webp","image/avif"]`
  - `jpeg` (`zone-cache-settings-change-variants-setting.value.jpeg`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for jpeg.
    - example: `["image/webp","image/avif"]`
  - `jpg` (`zone-cache-settings-change-variants-setting.value.jpg`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for jpg.
    - example: `["image/webp","image/avif"]`
  - `jpg2` (`zone-cache-settings-change-variants-setting.value.jpg2`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for jpg2.
    - example: `["image/webp","image/avif"]`
  - `png` (`zone-cache-settings-change-variants-setting.value.png`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for png.
    - example: `["image/webp","image/avif"]`
  - `tif` (`zone-cache-settings-change-variants-setting.value.tif`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for tif.
    - example: `["image/webp","image/avif"]`
  - `tiff` (`zone-cache-settings-change-variants-setting.value.tiff`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for tiff.
    - example: `["image/webp","image/avif"]`
  - `webp` (`zone-cache-settings-change-variants-setting.value.webp`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for webp.
    - example: `["image/jpeg","image/avif"]`

## Example request

```json
{
  "value": {
    "avif": [
      "image/webp",
      "image/jpeg"
    ],
    "bmp": [
      "image/webp",
      "image/jpeg"
    ],
    "gif": [
      "image/webp",
      "image/jpeg"
    ],
    "jp2": [
      "image/webp",
      "image/avif"
    ],
    "jpeg": [
      "image/webp",
      "image/avif"
    ],
    "jpg": [
      "image/webp",
      "image/avif"
    ],
    "jpg2": [
      "image/webp",
      "image/avif"
    ],
    "png": [
      "image/webp",
      "image/avif"
    ],
    "tif": [
      "image/webp",
      "image/avif"
    ],
    "tiff": [
      "image/webp",
      "image/avif"
    ],
    "webp": [
      "image/jpeg",
      "image/avif"
    ]
  }
}
```

## Code samples

### cf CLI

```cf
cf cache settings variants edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/variants \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cache.variants.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  value: {},
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cache.variants.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    value={},
)
print(response.id)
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
  response, err := client.Cache.Variants.Edit(context.TODO(), cache.VariantEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Value: cloudflare.F(cache.VariantEditParamsValue{

    }),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zone_cache_variants" "example_zone_cache_variants" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = {
    avif = ["image/webp", "image/jpeg"]
    bmp = ["image/webp", "image/jpeg"]
    gif = ["image/webp", "image/jpeg"]
    jp2 = ["image/webp", "image/avif"]
    jpeg = ["image/webp", "image/avif"]
    jpg = ["image/webp", "image/avif"]
    jpg2 = ["image/webp", "image/avif"]
    png = ["image/webp", "image/avif"]
    tif = ["image/webp", "image/avif"]
    tiff = ["image/webp", "image/avif"]
    webp = ["image/jpeg", "image/avif"]
  }
}

# Import an existing cloudflare_zone_cache_variants:
# terraform import cloudflare_zone_cache_variants.example '<zone_id>'
```

## Responses

### 200

Change variants setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "variants",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": {
      "avif": [
        "image/webp",
        "image/jpeg"
      ],
      "bmp": [
        "image/webp",
        "image/jpeg"
      ],
      "gif": [
        "image/webp",
        "image/jpeg"
      ],
      "jp2": [
        "image/webp",
        "image/avif"
      ],
      "jpeg": [
        "image/webp",
        "image/avif"
      ],
      "jpg": [
        "image/webp",
        "image/avif"
      ],
      "jpg2": [
        "image/webp",
        "image/avif"
      ],
      "png": [
        "image/webp",
        "image/avif"
      ],
      "tif": [
        "image/webp",
        "image/avif"
      ],
      "tiff": [
        "image/webp",
        "image/avif"
      ],
      "webp": [
        "image/jpeg",
        "image/avif"
      ]
    }
  }
}
```

- `errors` (`zone-cache-settings-change-variants-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-change-variants-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-change-variants-setting.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-change-variants-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-change-variants-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-change-variants-setting.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-change-variants-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-change-variants-setting.response.200.result`; object, optional) — Variant support enables caching variants of images with certain file extensions in addition to the original. This only applies when the origin server sends the 'Vary: Accept' response header. If the origin server sends 'Vary: Accept' but does not serve the variant requested, the response will not be cached. This will be indicated with BYPASS cache status in the response headers.
  - `id` (`zone-cache-settings-change-variants-setting.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"variants"` · example: `"variants"`
  - `value` (`zone-cache-settings-change-variants-setting.response.200.result.value`; object, required) — Value of the zone setting.
    - `avif` (`zone-cache-settings-change-variants-setting.response.200.result.value.avif`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for avif.
      - example: `["image/webp","image/jpeg"]`
    - `bmp` (`zone-cache-settings-change-variants-setting.response.200.result.value.bmp`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for bmp.
      - example: `["image/webp","image/jpeg"]`
    - `gif` (`zone-cache-settings-change-variants-setting.response.200.result.value.gif`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for gif.
      - example: `["image/webp","image/jpeg"]`
    - `jp2` (`zone-cache-settings-change-variants-setting.response.200.result.value.jp2`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for jp2.
      - example: `["image/webp","image/avif"]`
    - `jpeg` (`zone-cache-settings-change-variants-setting.response.200.result.value.jpeg`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for jpeg.
      - example: `["image/webp","image/avif"]`
    - `jpg` (`zone-cache-settings-change-variants-setting.response.200.result.value.jpg`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for jpg.
      - example: `["image/webp","image/avif"]`
    - `jpg2` (`zone-cache-settings-change-variants-setting.response.200.result.value.jpg2`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for jpg2.
      - example: `["image/webp","image/avif"]`
    - `png` (`zone-cache-settings-change-variants-setting.response.200.result.value.png`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for png.
      - example: `["image/webp","image/avif"]`
    - `tif` (`zone-cache-settings-change-variants-setting.response.200.result.value.tif`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for tif.
      - example: `["image/webp","image/avif"]`
    - `tiff` (`zone-cache-settings-change-variants-setting.response.200.result.value.tiff`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for tiff.
      - example: `["image/webp","image/avif"]`
    - `webp` (`zone-cache-settings-change-variants-setting.response.200.result.value.webp`; array of string, optional) — List of strings with the MIME types of all the variants that should be served for webp.
      - example: `["image/jpeg","image/avif"]`
  - `modified_on` (`zone-cache-settings-change-variants-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Change variants setting response failure.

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

- `errors` (`zone-cache-settings-change-variants-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-change-variants-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-change-variants-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-change-variants-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/settings/variants/methods/edit/index.md
