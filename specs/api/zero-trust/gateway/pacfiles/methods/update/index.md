---
title: "Update a Zero Trust Gateway PAC file"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a Zero Trust Gateway PAC file

Path: API Reference › Zero Trust › Gateway › Pacfiles

`PUT /accounts/{account_id}/gateway/pacfiles/{pacfile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/pacfiles/{pacfile_id}`

Update a configured Zero Trust Gateway PAC file.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `pacfile_id` (`zero-trust-gateway-pacfiles-update.path.pacfile_id`; string, required)
  - example: `"ed35569b41ce4d1facfe683550f54086"`
- `account_id` (`zero-trust-gateway-pacfiles-update.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `contents` (`zero-trust-gateway-pacfiles-update.contents`; string, required) — Actual contents of the PAC file
  - example: `"function FindProxyForURL(url, host) { return \"DIRECT\"; }"`
- `description` (`zero-trust-gateway-pacfiles-update.description`; string, required) — Detailed description of the PAC file.
  - example: `"PAC file for Devops team"`
- `name` (`zero-trust-gateway-pacfiles-update.name`; string, required) — Name of the PAC file.
  - example: `"Devops team"`

## Example request

```json
{
  "contents": "function FindProxyForURL(url, host) { return \"DIRECT\"; }",
  "description": "PAC file for Devops team",
  "name": "Devops team"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust gateway pacfiles update <pacfile-id> \
    --contents <contents> \
    --description <description> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/pacfiles/$PACFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"contents":"function FindProxyForURL(url, host) { return \"DIRECT\"; }","description":"PAC file for Devops team","name":"Devops team"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const pacfile = await client.zeroTrust.gateway.pacfiles.update('ed35569b41ce4d1facfe683550f54086', {
  account_id: '699d98642c564d2e855e9661899b7252',
  contents: 'function FindProxyForURL(url, host) { return "DIRECT"; }',
  description: 'PAC file for Devops team',
  name: 'Devops team',
});

console.log(pacfile.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
pacfile = client.zero_trust.gateway.pacfiles.update(
    pacfile_id="ed35569b41ce4d1facfe683550f54086",
    account_id="699d98642c564d2e855e9661899b7252",
    contents="function FindProxyForURL(url, host) { return \"DIRECT\"; }",
    description="PAC file for Devops team",
    name="Devops team",
)
print(pacfile.id)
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
  pacfile, err := client.ZeroTrust.Gateway.Pacfiles.Update(
    context.TODO(),
    "ed35569b41ce4d1facfe683550f54086",
    zero_trust.GatewayPacfileUpdateParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      Contents: cloudflare.F(`function FindProxyForURL(url, host) { return "DIRECT"; }`),
      Description: cloudflare.F("PAC file for Devops team"),
      Name: cloudflare.F("Devops team"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", pacfile.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_gateway_pacfile" "example_zero_trust_gateway_pacfile" {
  account_id = "699d98642c564d2e855e9661899b7252"
  contents = "function FindProxyForURL(url, host) { return \"DIRECT\"; }"
  name = "Devops team"
  description = "PAC file for Devops team"
  slug = "pac_devops"
}

# Import an existing cloudflare_zero_trust_gateway_pacfile:
# terraform import cloudflare_zero_trust_gateway_pacfile.example '<account_id>/<pacfile_id>'
```

## Responses

### 200

Update a Zero Trust Gateway PAC file response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "contents": "function FindProxyForURL(url, host) { return \"DIRECT\"; }",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "description": "PAC file for Devops team",
    "id": "ed35569b41ce4d1facfe683550f54086",
    "name": "Devops team",
    "slug": "pac_devops",
    "updated_at": "2014-01-01T05:20:00.12345Z",
    "url": "https://pac.cloudflare-gateway.com/699d98642c564d2e855e9661899b7252/pac_devops"
  }
}
```

- `errors` (`zero-trust-gateway-pacfiles-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-update.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-pacfiles-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-update.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-pacfiles-update.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-pacfiles-update.response.200.result`; object, optional)
  - `contents` (`zero-trust-gateway-pacfiles-update.response.200.result.contents`; string, optional) — Actual contents of the PAC file
    - example: `"function FindProxyForURL(url, host) { return \"DIRECT\"; }"`
  - `created_at` (`zero-trust-gateway-pacfiles-update.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zero-trust-gateway-pacfiles-update.response.200.result.description`; string, optional) — Detailed description of the PAC file.
    - example: `"PAC file for Devops team"`
  - `id` (`zero-trust-gateway-pacfiles-update.response.200.result.id`; string, optional)
    - example: `"ed35569b41ce4d1facfe683550f54086"`
  - `name` (`zero-trust-gateway-pacfiles-update.response.200.result.name`; string, optional) — Name of the PAC file.
    - example: `"Devops team"`
  - `slug` (`zero-trust-gateway-pacfiles-update.response.200.result.slug`; string, optional) — URL-friendly version of the PAC file name.
    - example: `"pac_devops"`
  - `updated_at` (`zero-trust-gateway-pacfiles-update.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `url` (`zero-trust-gateway-pacfiles-update.response.200.result.url`; string, optional) — Unique URL to download the PAC file.
    - example: `"https://pac.cloudflare-gateway.com/699d98642c564d2e855e9661899b7252/pac_devops"`

### 4XX

Update a Zero Trust Gateway PAC file response failure.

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

- `errors` (`zero-trust-gateway-pacfiles-update.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-pacfiles-update.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-update.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-update.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-pacfiles-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-pacfiles-update.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/pacfiles/methods/update/index.md
