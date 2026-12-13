---
title: "Delete logo query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete logo query

Path: API Reference › Brand Protection › Logos

`DELETE /accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/queries/{query_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/queries/{query_id}`

Permanently deletes a saved logo query and all of its matches. If the query does not exist in this account, the request fails with error code 404.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_DeleteLogoQuery.path.account_id`; string, required)
  - minLength: `1`
- `query_id` (`delete_DeleteLogoQuery.path.query_id`; string, required) — ID of the logo query.
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf brand-protection logos delete <query-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/logo/queries/$QUERY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const logo = await client.brandProtection.v2.logos.delete('x', { account_id: 'x' });

console.log(logo.message);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
logo = client.brand_protection.v2.logos.delete(
    query_id="x",
    account_id="x",
)
print(logo.message)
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
  logo, err := client.BrandProtection.V2.Logos.Delete(
    context.TODO(),
    "x",
    brand_protection.V2LogoDeleteParams{
      AccountID: cloudflare.F("x"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", logo.Message)
}

```

## Responses

### 200

Logo query deleted successfully

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`delete_DeleteLogoQuery.response.200.message`; string, required)
- `success` (`delete_DeleteLogoQuery.response.200.success`; boolean, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/logos/methods/delete/index.md
