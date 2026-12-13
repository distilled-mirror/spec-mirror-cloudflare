---
title: "Get device certificate provisioning status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get device certificate provisioning status

Path: API Reference › Zero Trust › Devices › Profiles › Default › Certificates

`GET /zones/{zone_id}/devices/policy/certificates`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/devices/policy/certificates`

Fetches device certificate provisioning.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`devices-get-policy-certificates.path.zone_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/devices/policy/certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const devicePolicyCertificates = await client.zeroTrust.devices.policies.default.certificates.get({
  zone_id: '699d98642c564d2e855e9661899b7252',
});

console.log(devicePolicyCertificates.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
device_policy_certificates = client.zero_trust.devices.policies.default.certificates.get(
    zone_id="699d98642c564d2e855e9661899b7252",
)
print(device_policy_certificates.enabled)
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
  devicePolicyCertificates, err := client.ZeroTrust.Devices.Policies.Default.Certificates.Get(context.TODO(), zero_trust.DevicePolicyDefaultCertificateGetParams{
    ZoneID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", devicePolicyCertificates.Enabled)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_default_profile_certificates" "example_zero_trust_device_default_profile_certificates" {
  zone_id = "699d98642c564d2e855e9661899b7252"
  enabled = true
}

data "cloudflare_zero_trust_device_default_profile_certificates" "example_zero_trust_device_default_profile_certificates" {
  zone_id = "699d98642c564d2e855e9661899b7252"
}
```

## Responses

### 200

Get WARP client provision certificates enabled status response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "enabled": true
  },
  "success": true
}
```

- `errors` (`devices-get-policy-certificates.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-get-policy-certificates.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-get-policy-certificates.response.200.errors.message`; string, required)
- `messages` (`devices-get-policy-certificates.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-get-policy-certificates.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-get-policy-certificates.response.200.messages.message`; string, required)
- `result` (`devices-get-policy-certificates.response.200.result`; object, required)
  - `enabled` (`devices-get-policy-certificates.response.200.result.enabled`; boolean, required) — The current status of the device policy certificate provisioning feature for WARP clients.
    - example: `true`
- `success` (`devices-get-policy-certificates.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get WARP client provision certificates enabled status failure.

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

- `errors` (`devices-get-policy-certificates.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-get-policy-certificates.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-get-policy-certificates.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-get-policy-certificates.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/default/certificates/methods/get/index.md
