---
title: "Updates the Zero Trust Connectivity Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Updates the Zero Trust Connectivity Settings

Path: API Reference › Zero Trust › Connectivity Settings

`PATCH /accounts/{account_id}/zerotrust/connectivity_settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/connectivity_settings`

Updates the Zero Trust Connectivity Settings for the given account.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-accounts-patch-connectivity-settings.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `icmp_proxy_enabled` (`zero-trust-accounts-patch-connectivity-settings.icmp_proxy_enabled`; boolean, optional) — A flag to enable the ICMP proxy for the account network.
  - example: `true`
- `offramp_warp_enabled` (`zero-trust-accounts-patch-connectivity-settings.offramp_warp_enabled`; boolean, optional) — A flag to enable WARP to WARP traffic.
  - example: `true`

## Example request

```json
{
  "icmp_proxy_enabled": true,
  "offramp_warp_enabled": true
}
```

## Code samples

### cf CLI

```cf
cf zero-trust connectivity-settings edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/connectivity_settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"icmp_proxy_enabled":true,"offramp_warp_enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.connectivitySettings.edit({
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(response.icmp_proxy_enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.connectivity_settings.edit(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(response.icmp_proxy_enabled)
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
  response, err := client.ZeroTrust.ConnectivitySettings.Edit(context.TODO(), zero_trust.ConnectivitySettingEditParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.IcmpProxyEnabled)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_connectivity_settings" "example_zero_trust_connectivity_settings" {
  account_id = "699d98642c564d2e855e9661899b7252"
  icmp_proxy_enabled = true
  offramp_warp_enabled = true
}

# Import an existing cloudflare_zero_trust_connectivity_settings:
# terraform import cloudflare_zero_trust_connectivity_settings.example '<account_id>'
```

## Responses

### 200

Update Zero Trust Connectivity Settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "icmp_proxy_enabled": true,
    "offramp_warp_enabled": true
  },
  "success": true
}
```

- `errors` (`zero-trust-accounts-patch-connectivity-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-patch-connectivity-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-patch-connectivity-settings.response.200.errors.message`; string, required)
  - `context` (`zero-trust-accounts-patch-connectivity-settings.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-accounts-patch-connectivity-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-patch-connectivity-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-patch-connectivity-settings.response.200.messages.message`; string, required)
  - `context` (`zero-trust-accounts-patch-connectivity-settings.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-accounts-patch-connectivity-settings.response.200.result`; object, required)
  - `icmp_proxy_enabled` (`zero-trust-accounts-patch-connectivity-settings.response.200.result.icmp_proxy_enabled`; boolean, optional) — A flag to enable the ICMP proxy for the account network.
    - example: `true`
  - `offramp_warp_enabled` (`zero-trust-accounts-patch-connectivity-settings.response.200.result.offramp_warp_enabled`; boolean, optional) — A flag to enable WARP to WARP traffic.
    - example: `true`
- `success` (`zero-trust-accounts-patch-connectivity-settings.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update Zero Trust Connectivity Settings response failure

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

- `errors` (`zero-trust-accounts-patch-connectivity-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-patch-connectivity-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-accounts-patch-connectivity-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-patch-connectivity-settings.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/connectivity-settings/methods/edit/index.md
