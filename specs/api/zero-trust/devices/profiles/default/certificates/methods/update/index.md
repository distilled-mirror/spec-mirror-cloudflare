---
title: "Update device certificate provisioning status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update device certificate provisioning status

Path: API Reference › Zero Trust › Devices › Profiles › Default › Certificates

`PATCH /zones/{zone_id}/devices/policy/certificates`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/devices/policy/certificates`

Enable Zero Trust Clients to provision a certificate, containing a x509 subject, and referenced by Access device posture policies when the client visits MTLS protected domains. This facilitates device posture without a WARP session.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`devices-update-policy-certificates.path.zone_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `enabled` (`devices-update-policy-certificates.enabled`; boolean, required) — The current status of the device policy certificate provisioning feature for WARP clients.
  - example: `true`

## Example request

```json
{
  "enabled": true
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/devices/policy/certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const devicePolicyCertificates = await client.zeroTrust.devices.policies.default.certificates.edit({
  zone_id: '699d98642c564d2e855e9661899b7252',
  enabled: true,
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
device_policy_certificates = client.zero_trust.devices.policies.default.certificates.edit(
    zone_id="699d98642c564d2e855e9661899b7252",
    enabled=True,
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
  devicePolicyCertificates, err := client.ZeroTrust.Devices.Policies.Default.Certificates.Edit(context.TODO(), zero_trust.DevicePolicyDefaultCertificateEditParams{
    ZoneID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    DevicePolicyCertificates: zero_trust.DevicePolicyCertificatesParam{
      Enabled: cloudflare.F(true),
    },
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
```

## Responses

### 200

Update a zone to toggle permission for devices to provision certificates response.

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

- `errors` (`devices-update-policy-certificates.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-update-policy-certificates.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-update-policy-certificates.response.200.errors.message`; string, required)
- `messages` (`devices-update-policy-certificates.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-update-policy-certificates.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-update-policy-certificates.response.200.messages.message`; string, required)
- `result` (`devices-update-policy-certificates.response.200.result`; object, required)
  - `enabled` (`devices-update-policy-certificates.response.200.result.enabled`; boolean, required) — The current status of the device policy certificate provisioning feature for WARP clients.
    - example: `true`
- `success` (`devices-update-policy-certificates.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Patch a zone to toggle permission for devices to provision certificates failure.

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

- `errors` (`devices-update-policy-certificates.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-update-policy-certificates.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-update-policy-certificates.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-update-policy-certificates.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/default/certificates/methods/update/index.md
