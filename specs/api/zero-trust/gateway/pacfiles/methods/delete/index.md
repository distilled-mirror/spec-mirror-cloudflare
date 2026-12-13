---
title: "Delete a PAC file"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a PAC file

Path: API Reference › Zero Trust › Gateway › Pacfiles

`DELETE /accounts/{account_id}/gateway/pacfiles/{pacfile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/pacfiles/{pacfile_id}`

Delete a configured Zero Trust Gateway PAC file.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `pacfile_id` (`zero-trust-gateway-pacfiles-delete.path.pacfile_id`; string, required)
  - example: `"ed35569b41ce4d1facfe683550f54086"`
- `account_id` (`zero-trust-gateway-pacfiles-delete.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway pacfiles delete <pacfile-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/pacfiles/$PACFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const pacfile = await client.zeroTrust.gateway.pacfiles.delete('ed35569b41ce4d1facfe683550f54086', {
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(pacfile);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
pacfile = client.zero_trust.gateway.pacfiles.delete(
    pacfile_id="ed35569b41ce4d1facfe683550f54086",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(pacfile)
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
  pacfile, err := client.ZeroTrust.Gateway.Pacfiles.Delete(
    context.TODO(),
    "ed35569b41ce4d1facfe683550f54086",
    zero_trust.GatewayPacfileDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", pacfile)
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

Returns a deleted PAC file response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`zero-trust-gateway-pacfiles-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-delete.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-pacfiles-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-delete.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-pacfiles-delete.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-pacfiles-delete.response.200.result`; object, optional)

### 4XX

Returns a deleted PAC file response failure.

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

- `errors` (`zero-trust-gateway-pacfiles-delete.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-pacfiles-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-pacfiles-delete.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-pacfiles-delete.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-pacfiles-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-pacfiles-delete.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/pacfiles/methods/delete/index.md
