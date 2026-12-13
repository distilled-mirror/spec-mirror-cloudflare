---
title: "List logo queries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List logo queries

Path: API Reference › Brand Protection › Logos

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/queries`

Lists the account's saved logo queries. Set `id` to return a single query object instead of an array. Set `download=true` to include each logo image as base64 data.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_GetLogoQueries.path.account_id`; string, required)
  - minLength: `1`

## Query parameters

- `id` (`get_GetLogoQueries.query.id`; string, optional) — ID of a logo query. When set, `result` is that single query object instead of an array.
- `download` (`get_GetLogoQueries.query.download`; string, optional) — Set to `true` to include each logo image as base64 data in `image_data`, with its MIME type in `content_type`.

## Code samples

### cf CLI

```cf
cf brand-protection logos get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/logo/queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const logos = await client.brandProtection.v2.logos.get({ account_id: 'x' });

console.log(logos);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
logos = client.brand_protection.v2.logos.get(
    account_id="x",
)
print(logos)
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
  logos, err := client.BrandProtection.V2.Logos.Get(context.TODO(), brand_protection.V2LogoGetParams{
    AccountID: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", logos)
}

```

## Responses

### 200

Successfully retrieved logo queries

#### Example

```json
[
  {
    "content_type": "string",
    "id": 0,
    "image_data": "string",
    "r2_path": "string",
    "similarity_threshold": 0,
    "tag": "string",
    "uploaded_at": "string"
  }
]
```

- `id` (`get_GetLogoQueries.response.200.id`; integer, required) — ID of the logo query.
- `r2_path` (`get_GetLogoQueries.response.200.r2_path`; string, required)
- `similarity_threshold` (`get_GetLogoQueries.response.200.similarity_threshold`; number, required) — Minimum similarity score (0-1) required for a visual match.
- `tag` (`get_GetLogoQueries.response.200.tag`; string, required) — Name of the logo query.
- `uploaded_at` (`get_GetLogoQueries.response.200.uploaded_at`; string, required, nullable) — When the logo was uploaded.
- `content_type` (`get_GetLogoQueries.response.200.content_type`; string, optional) — MIME type of the image (only present when download=true)
- `image_data` (`get_GetLogoQueries.response.200.image_data`; string, optional) — Base64-encoded image data (only present when download=true)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/logos/methods/get/index.md
