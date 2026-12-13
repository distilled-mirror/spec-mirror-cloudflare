---
title: "List logo matches"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List logo matches

Path: API Reference › Brand Protection › Logo Matches

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/matches`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/matches`

Lists images that matched a saved logo query, most recently matched first by default. Set `download=true` to include each matched image as base64 data.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_LogoMatchList.path.account_id`; string, required)
  - minLength: `1`

## Query parameters

- `query_id` (`get_LogoMatchList.query.query_id`; string, required) — ID of the logo query whose matches to list.
  - minLength: `1`
- `offset` (`get_LogoMatchList.query.offset`; string, optional) — Number of matches to skip, for pagination. Defaults to 0.
  - default: `"0"`
- `limit` (`get_LogoMatchList.query.limit`; string, optional) — Maximum number of matches to return. Defaults to 50.
  - default: `"50"`
- `download` (`get_LogoMatchList.query.download`; string, optional) — Set to `true` to include each matched image as base64 data in `image_data`, with its MIME type in `content_type`.
- `orderBy` (`get_LogoMatchList.query.orderBy`; string, optional) — Field to sort by: `matchedAt`, `domain`, `similarityScore`, or `registrar`. Defaults to `matchedAt`.
  - one of `"matchedAt"`, `"domain"`, `"similarityScore"`, `"registrar"`
- `order` (`get_LogoMatchList.query.order`; string, optional) — Sort direction: `asc` or `desc`. Defaults to `desc`.
  - one of `"asc"`, `"desc"`

## Code samples

### cf CLI

```cf
cf brand-protection logo-matches get \
    --query-id <query-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/logo/matches \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "query_id=$QUERY_ID"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const logoMatch = await client.brandProtection.v2.logoMatches.get({
  account_id: 'x',
  query_id: 'x',
});

console.log(logoMatch.matches);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
logo_match = client.brand_protection.v2.logo_matches.get(
    account_id="x",
    query_id="x",
)
print(logo_match.matches)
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
  logoMatch, err := client.BrandProtection.V2.LogoMatches.Get(context.TODO(), brand_protection.V2LogoMatchGetParams{
    AccountID: cloudflare.F("x"),
    QueryID: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", logoMatch.Matches)
}

```

## Responses

### 200

Successfully retrieved logo matches

#### Example

```json
{
  "matches": [
    {
      "content_type": "string",
      "domain": "string",
      "id": 0,
      "image_data": "string",
      "matched_at": "string",
      "query_id": 0,
      "registrar": "string",
      "similarity_score": 0,
      "url_scan_id": "string"
    }
  ],
  "total": 0
}
```

- `matches` (`get_LogoMatchList.response.200.matches`; array of object, required)
  - `domain` (`get_LogoMatchList.response.200.matches.domain`; string, required, nullable) — Domain where the matching image was found, if known.
  - `id` (`get_LogoMatchList.response.200.matches.id`; integer, required) — ID of the logo match.
  - `matched_at` (`get_LogoMatchList.response.200.matches.matched_at`; string, required, nullable) — When the match was recorded.
  - `query_id` (`get_LogoMatchList.response.200.matches.query_id`; integer, required) — ID of the logo query that produced this match.
  - `registrar` (`get_LogoMatchList.response.200.matches.registrar`; string, required, nullable) — Registrar of `domain`, if known.
  - `similarity_score` (`get_LogoMatchList.response.200.matches.similarity_score`; number, required) — Visual similarity between the matched image and the query logo. Higher is closer.
  - `url_scan_id` (`get_LogoMatchList.response.200.matches.url_scan_id`; string, required, nullable)
  - `content_type` (`get_LogoMatchList.response.200.matches.content_type`; string, optional) — MIME type of the matched image (only present when download=true)
  - `image_data` (`get_LogoMatchList.response.200.matches.image_data`; string, optional) — Base64-encoded matched image (only present when download=true)
- `total` (`get_LogoMatchList.response.200.total`; integer, required)
  - minimum: `0`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/logo-matches/methods/get/index.md
