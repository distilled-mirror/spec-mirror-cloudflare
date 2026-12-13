---
title: "Create logo query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create logo query

Path: API Reference › Brand Protection › Logos

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/queries`

Uploads a logo and creates a saved logo query that finds visually similar images on scanned websites. The tag must be unique among the account's logo queries. By default, the new query also searches previously scanned images (see `search_lookback`). Creation fails when the account has reached its Brand Protection query limit, which counts domain and logo queries together.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_InsertLogoQuery.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `image_data` (`post_InsertLogoQuery.image_data`; string, required) — Base64 encoded image data. Can include data URI prefix (e.g., 'data:image/png;base64,...') or just the base64 string. Supported formats: PNG, JPEG, GIF, WebP, BMP, and SVG. ICO is also accepted when the data includes a `data:image/x-icon;base64,` prefix.
  - minLength: `1`
- `similarity_threshold` (`post_InsertLogoQuery.similarity_threshold`; number, required) — Minimum similarity score (0-1) required for visual matches
  - maximum: `1` · minimum: `0`
- `tag` (`post_InsertLogoQuery.tag`; string, required) — Name of the logo query. Must be unique among the account's logo queries.
  - minLength: `1`
- `search_lookback` (`post_InsertLogoQuery.search_lookback`; boolean, optional) — If true, also search previously scanned images for matches above the similarity threshold. Defaults to `true`.
  - default: `true`

## Example request

```json
{
  "image_data": "string",
  "search_lookback": true,
  "similarity_threshold": 1,
  "tag": "string"
}
```

## Code samples

### cf CLI

```cf
cf brand-protection logos create \
    --image-data <image-data> \
    --similarity-threshold <similarity-threshold> \
    --tag <tag>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/logo/queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"image_data":"<image_data>","similarity_threshold":0,"tag":"<tag>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const logo = await client.brandProtection.v2.logos.create({
  account_id: 'x',
  image_data: 'x',
  similarity_threshold: 0,
  tag: 'x',
});

console.log(logo.query_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
logo = client.brand_protection.v2.logos.create(
    account_id="x",
    image_data="x",
    similarity_threshold=0,
    tag="x",
)
print(logo.query_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/brand_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  logo, err := client.BrandProtection.V2.Logos.New(context.TODO(), brand_protection.V2LogoNewParams{
    AccountID: cloudflare.F("x"),
    ImageData: cloudflare.F("x"),
    SimilarityThreshold: cloudflare.F(0.000000),
    Tag: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", logo.QueryID)
}

```

## Responses

### 200

Logo query inserted successfully

#### Example

```json
{
  "message": "string",
  "query_id": 0,
  "success": true
}
```

- `message` (`post_InsertLogoQuery.response.200.message`; string, required)
- `success` (`post_InsertLogoQuery.response.200.success`; boolean, required)
- `query_id` (`post_InsertLogoQuery.response.200.query_id`; integer, optional) — ID of the created logo query.

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/logos/methods/create/index.md
