---
title: "List PAC files"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List PAC files

Path: API Reference › Zero Trust › Gateway › Pacfiles

`GET /accounts/{account_id}/gateway/pacfiles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/pacfiles`

List all Zero Trust Gateway PAC files for an account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-gateway-pacfiles-list.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `page` (`zero-trust-gateway-pacfiles-list.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`zero-trust-gateway-pacfiles-list.query.per_page`; integer, optional) — Number of items per page.
  - maximum: `200` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf zero-trust gateway pacfiles list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/pacfiles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const pacfileListResponse of client.zeroTrust.gateway.pacfiles.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(pacfileListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.gateway.pacfiles.list(
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Gateway.Pacfiles.List(context.TODO(), zero_trust.GatewayPacfileListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_gateway_pacfiles" "example_zero_trust_gateway_pacfiles" {
  account_id = "699d98642c564d2e855e9661899b7252"
}
```

## Responses

### 200

Returns a list of PAC files response.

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
      "created_at": "2014-01-01T05:20:00.12345Z",
      "description": "PAC file for Devops team",
      "id": "ed35569b41ce4d1facfe683550f54086",
      "name": "Devops team",
      "slug": "pac_devops",
      "updated_at": "2014-01-01T05:20:00.12345Z",
      "url": "https://pac.cloudflare-gateway.com/699d98642c564d2e855e9661899b7252/pac_devops"
    }
  ]
}
```

- `errors` (`zero-trust-gateway-pacfiles-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-list.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-pacfiles-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-list.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-pacfiles-list.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-gateway-pacfiles-list.response.200.result_info`; object, optional)
  - `total_pages` (`zero-trust-gateway-pacfiles-list.response.200.result_info.total_pages`; number, optional) — Indicate the total number of pages.
    - example: `100`
- `result` (`zero-trust-gateway-pacfiles-list.response.200.result`; array of object, optional)
  - `created_at` (`zero-trust-gateway-pacfiles-list.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zero-trust-gateway-pacfiles-list.response.200.result.description`; string, optional) — Detailed description of the PAC file.
    - example: `"PAC file for Devops team"`
  - `id` (`zero-trust-gateway-pacfiles-list.response.200.result.id`; string, optional)
    - example: `"ed35569b41ce4d1facfe683550f54086"`
  - `name` (`zero-trust-gateway-pacfiles-list.response.200.result.name`; string, optional) — Name of the PAC file.
    - example: `"Devops team"`
  - `slug` (`zero-trust-gateway-pacfiles-list.response.200.result.slug`; string, optional) — URL-friendly version of the PAC file name.
    - example: `"pac_devops"`
  - `updated_at` (`zero-trust-gateway-pacfiles-list.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `url` (`zero-trust-gateway-pacfiles-list.response.200.result.url`; string, optional) — Unique URL to download the PAC file.
    - example: `"https://pac.cloudflare-gateway.com/699d98642c564d2e855e9661899b7252/pac_devops"`

### 4XX

Returns a list of PAC files response failure.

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

- `errors` (`zero-trust-gateway-pacfiles-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-pacfiles-list.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-list.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-list.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-pacfiles-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-pacfiles-list.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/pacfiles/methods/list/index.md
