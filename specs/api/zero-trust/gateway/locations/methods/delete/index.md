---
title: "Delete a Zero Trust Gateway location"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Zero Trust Gateway location

Path: API Reference › Zero Trust › Gateway › Locations

`DELETE /accounts/{account_id}/gateway/locations/{location_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/locations/{location_id}`

Delete a configured Zero Trust Gateway location.

Accepted token permissions (at least one required): `Cloudflare Zero Trust Secure DNS Locations Write`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `location_id` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.path.location_id`; string, required)
  - example: `"ed35569b41ce4d1facfe683550f54086"`
- `account_id` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway locations delete <location-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/locations/$LOCATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const location = await client.zeroTrust.gateway.locations.delete(
  'ed35569b41ce4d1facfe683550f54086',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(location);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
location = client.zero_trust.gateway.locations.delete(
    location_id="ed35569b41ce4d1facfe683550f54086",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(location)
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
  location, err := client.ZeroTrust.Gateway.Locations.Delete(
    context.TODO(),
    "ed35569b41ce4d1facfe683550f54086",
    zero_trust.GatewayLocationDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", location)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dns_location" "example_zero_trust_dns_location" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "Austin Office Location"
  client_default = false
  dns_destination_ips_id = "0e4a32c6-6fb8-4858-9296-98f51631e8e6"
  dns64_enabled = false
  ecs_support = false
  endpoints = {
    doh = {
      enabled = true
      networks = [{
        network = "2001:85a3::/64"
      }]
      require_token = true
    }
    dot = {
      enabled = true
      networks = [{
        network = "2001:85a3::/64"
      }]
    }
    ipv4 = {
      enabled = true
    }
    ipv6 = {
      enabled = true
      networks = [{
        network = "2001:85a3::/64"
      }]
    }
  }
  max_ttl = {
    mode = "override"
    ttl_secs = 3600
  }
  networks = [{
    network = "192.0.2.1/32"
  }]
}

# Import an existing cloudflare_zero_trust_dns_location:
# terraform import cloudflare_zero_trust_dns_location.example '<account_id>/<location_id>'
```

## Responses

### 200

Deletes a Zero Trust Gateway location response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.200.result`; object, optional)

### 4XX

Deletes a Zero Trust Gateway location response failure.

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

- `errors` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-locations-delete-zero-trust-gateway-location.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/locations/methods/delete/index.md
