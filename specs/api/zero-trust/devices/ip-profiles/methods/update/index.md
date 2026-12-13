---
title: "Update IP profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update IP profile

Path: API Reference › Zero Trust › Devices › IP Profiles

`PATCH /accounts/{account_id}/devices/ip-profiles/{profile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/ip-profiles/{profile_id}`

Updates a WARP Device IP profile. Currently, only IPv4 Device subnets can be associated.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`update-ip-profile.path.account_id`; string, required)
- `profile_id` (`update-ip-profile.path.profile_id`; string, required)

## Request body

_Required._

- `description` (`update-ip-profile.description`; string, optional) — An optional description of the Device IP profile.
  - example: `"example comment"`
- `enabled` (`update-ip-profile.enabled`; boolean, optional) — Whether the Device IP profile is enabled.
  - example: `true`
- `match` (`update-ip-profile.match`; string, optional) — The wirefilter expression to match registrations. Available values: "identity.name", "identity.email", "identity.groups.id", "identity.groups.name", "identity.groups.email", "identity.saml_attributes".
  - maxLength: `10000` · example: `"identity.email == \"test@cloudflare.com\""`
- `name` (`update-ip-profile.name`; string, optional) — A user-friendly name for the Device IP profile.
  - example: `"IPv4 Cloudflare Source IPs"`
- `precedence` (`update-ip-profile.precedence`; integer, optional) — The precedence of the Device IP profile. Lower values indicate higher precedence. Device IP profile will be evaluated in ascending order of this field.
  - example: `100`
- `subnet_id` (`update-ip-profile.subnet_id`; string, optional) — The ID of the Subnet.
  - example: `"b70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Example request

```json
{
  "description": "example comment",
  "enabled": true,
  "match": "identity.email == \"test@cloudflare.com\"",
  "name": "IPv4 Cloudflare Source IPs",
  "precedence": 100,
  "subnet_id": "b70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust devices ip-profiles update <profile-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/ip-profiles/$PROFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"example comment","enabled":true,"match":"identity.email == \"test@cloudflare.com\"","name":"IPv4 Cloudflare Source IPs","precedence":100,"subnet_id":"b70ff985-a4ef-4643-bbbc-4a0ed4fc8415"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ipProfile = await client.zeroTrust.devices.ipProfiles.update('profile_id', {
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
ip_profile = client.zero_trust.devices.ip_profiles.update(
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
  ipProfile, err := client.ZeroTrust.Devices.IPProfiles.Update(
    context.TODO(),
    "profile_id",
    zero_trust.DeviceIPProfileUpdateParams{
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

Update Device IP profile response.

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
    "created_at": "2025-02-14T13:17:00.123456789Z",
    "description": "example comment",
    "enabled": true,
    "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "match": "identity.email == \"test@cloudflare.com\"",
    "name": "IPv4 Cloudflare Source IPs",
    "precedence": 100,
    "subnet_id": "b70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "updated_at": "2025-02-14T13:17:00.123456789Z"
  },
  "success": true
}
```

- `errors` (`update-ip-profile.response.200.errors`; array of object, required)
  - `code` (`update-ip-profile.response.200.errors.code`; integer, required)
  - `message` (`update-ip-profile.response.200.errors.message`; string, required)
- `messages` (`update-ip-profile.response.200.messages`; array of object, required)
  - `code` (`update-ip-profile.response.200.messages.code`; integer, required)
  - `message` (`update-ip-profile.response.200.messages.message`; string, required)
- `result` (`update-ip-profile.response.200.result`; object, required)
  - `created_at` (`update-ip-profile.response.200.result.created_at`; string, required) — The RFC3339Nano timestamp when the Device IP profile was created.
    - example: `"2025-02-14T13:17:00.123456789Z"`
  - `description` (`update-ip-profile.response.200.result.description`; string, required, nullable) — An optional description of the Device IP profile.
    - example: `"example comment"`
  - `enabled` (`update-ip-profile.response.200.result.enabled`; boolean, required) — Whether the Device IP profile is enabled.
    - example: `true`
  - `id` (`update-ip-profile.response.200.result.id`; string, required) — The ID of the Device IP profile.
    - example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `match` (`update-ip-profile.response.200.result.match`; string, required) — The wirefilter expression to match registrations. Available values: "identity.name", "identity.email", "identity.groups.id", "identity.groups.name", "identity.groups.email", "identity.saml_attributes".
    - maxLength: `10000` · example: `"identity.email == \"test@cloudflare.com\""`
  - `name` (`update-ip-profile.response.200.result.name`; string, required) — A user-friendly name for the Device IP profile.
    - example: `"IPv4 Cloudflare Source IPs"`
  - `precedence` (`update-ip-profile.response.200.result.precedence`; integer, required) — The precedence of the Device IP profile. Lower values indicate higher precedence. Device IP profile will be evaluated in ascending order of this field.
    - example: `100`
  - `subnet_id` (`update-ip-profile.response.200.result.subnet_id`; string, required) — The ID of the Subnet.
    - example: `"b70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `updated_at` (`update-ip-profile.response.200.result.updated_at`; string, required) — The RFC3339Nano timestamp when the Device IP profile was last updated.
    - example: `"2025-02-14T13:17:00.123456789Z"`
- `success` (`update-ip-profile.response.200.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`update-ip-profile.response.4XX.errors`; array of object, required)
  - `code` (`update-ip-profile.response.4XX.errors.code`; integer, required)
  - `message` (`update-ip-profile.response.4XX.errors.message`; string, required)
- `messages` (`update-ip-profile.response.4XX.messages`; array of object, required)
  - `code` (`update-ip-profile.response.4XX.messages.code`; integer, required)
  - `message` (`update-ip-profile.response.4XX.messages.message`; string, required)
- `result` (`update-ip-profile.response.4XX.result`; object, required, nullable)
- `success` (`update-ip-profile.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/ip-profiles/methods/update/index.md
