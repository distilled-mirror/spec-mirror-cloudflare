---
title: "Delete IP profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete IP profile

Path: API Reference › Zero Trust › Devices › IP Profiles

`DELETE /accounts/{account_id}/devices/ip-profiles/{profile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/ip-profiles/{profile_id}`

Delete a WARP Device IP profile.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete-ip-profile.path.account_id`; string, required)
- `profile_id` (`delete-ip-profile.path.profile_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust devices ip-profiles delete <profile-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/ip-profiles/$PROFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ipProfile = await client.zeroTrust.devices.ipProfiles.delete('profile_id', {
  account_id: 'account_id',
});

console.log(ipProfile.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ip_profile = client.zero_trust.devices.ip_profiles.delete(
    profile_id="profile_id",
    account_id="account_id",
)
print(ip_profile.id)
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
  ipProfile, err := client.ZeroTrust.Devices.IPProfiles.Delete(
    context.TODO(),
    "profile_id",
    zero_trust.DeviceIPProfileDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ipProfile.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_ip_profile" "example_zero_trust_device_ip_profile" {
  account_id = "account_id"
  match = "identity.email == \"test@cloudflare.com\""
  name = "IPv4 Cloudflare Source IPs"
  precedence = 100
  subnet_id = "b70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  description = "example comment"
  enabled = true
}

# Import an existing cloudflare_zero_trust_device_ip_profile:
# terraform import cloudflare_zero_trust_device_ip_profile.example '<account_id>/<profile_id>'
```

## Responses

### 200

Delete Device IP profile response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  },
  "success": true
}
```

- `errors` (`delete-ip-profile.response.200.errors`; array of object, required)
  - `code` (`delete-ip-profile.response.200.errors.code`; integer, required)
  - `message` (`delete-ip-profile.response.200.errors.message`; string, required)
- `messages` (`delete-ip-profile.response.200.messages`; array of object, required)
  - `code` (`delete-ip-profile.response.200.messages.code`; integer, required)
  - `message` (`delete-ip-profile.response.200.messages.message`; string, required)
- `result` (`delete-ip-profile.response.200.result`; object, required)
  - `id` (`delete-ip-profile.response.200.result.id`; string, optional) — ID of the deleted Device IP profile.
    - example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `success` (`delete-ip-profile.response.200.success`; boolean, required) — Whether the API call was successful.

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`delete-ip-profile.response.4XX.errors`; array of object, required)
  - `code` (`delete-ip-profile.response.4XX.errors.code`; integer, required)
  - `message` (`delete-ip-profile.response.4XX.errors.message`; string, required)
- `messages` (`delete-ip-profile.response.4XX.messages`; array of object, required)
  - `code` (`delete-ip-profile.response.4XX.messages.code`; integer, required)
  - `message` (`delete-ip-profile.response.4XX.messages.message`; string, required)
- `result` (`delete-ip-profile.response.4XX.result`; object, required, nullable)
- `success` (`delete-ip-profile.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/ip-profiles/methods/delete/index.md
