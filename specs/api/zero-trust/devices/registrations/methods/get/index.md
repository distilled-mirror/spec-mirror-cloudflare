---
title: "Get registration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get registration

Path: API Reference › Zero Trust › Devices › Registrations

`GET /accounts/{account_id}/devices/registrations/{registration_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/registrations/{registration_id}`

Fetches a single WARP registration.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `registration_id` (`get-registration.path.registration_id`; string, required)
- `account_id` (`get-registration.path.account_id`; string, required)

## Query parameters

- `include` (`get-registration.query.include`; string, optional) — Comma-separated list of additional information that should be included in the registration response. Supported values are: "policy".

## Code samples

### cf CLI

```cf
cf zero-trust devices registrations get <registration-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/registrations/$REGISTRATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const registration = await client.zeroTrust.devices.registrations.get('registration_id', {
  account_id: 'account_id',
});

console.log(registration.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
registration = client.zero_trust.devices.registrations.get(
    registration_id="registration_id",
    account_id="account_id",
)
print(registration.id)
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
  registration, err := client.ZeroTrust.Devices.Registrations.Get(
    context.TODO(),
    "registration_id",
    zero_trust.DeviceRegistrationGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", registration.ID)
}

```

## Responses

### 200

Returns a Registration.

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
    "created_at": "2025-02-14T13:17:00Z",
    "deleted_at": "2025-02-14T13:17:00Z",
    "device": {
      "client_version": "1.0.0",
      "id": "32aa0404-78f1-49a4-99e0-97f575081356",
      "name": "My Device"
    },
    "id": "11ffb86f-3f0c-4306-b4a2-e62f872b166a",
    "key": "U+QTP50RsWfeLGHF4tlGDnmGeuwtsz46KCHr5OyhWq00Rsdfl45mgnQAuEJ6CO0YrkyTl9FUf5iB0bwYR3g4EEFEHhtu6jFaqfMrBMBSz6itv9HQXkaR9OieKQ==",
    "key_type": "secp256r1",
    "last_seen_at": "2025-02-14T13:17:00Z",
    "policy": {
      "default": true,
      "deleted": true,
      "id": "11ffb86f-3f0c-4306-b4a2-e62f872b166a",
      "name": "string",
      "updated_at": "2025-02-14T13:17:00Z"
    },
    "registration_type": "warp",
    "revoked_at": "2025-02-14T13:17:00Z",
    "tunnel_type": "masque",
    "updated_at": "2025-02-14T13:17:00Z",
    "user": {
      "email": "user@example.com",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "name": "John Appleseed"
    },
    "virtual_ipv4": "100.96.0.1",
    "virtual_ipv6": "2606:4700:0cf1:1000::1"
  },
  "success": true
}
```

- `errors` (`get-registration.response.200.errors`; array of object, required)
  - `code` (`get-registration.response.200.errors.code`; integer, required)
  - `message` (`get-registration.response.200.errors.message`; string, required)
- `messages` (`get-registration.response.200.messages`; array of object, required)
  - `code` (`get-registration.response.200.messages.code`; integer, required)
  - `message` (`get-registration.response.200.messages.message`; string, required)
- `result` (`get-registration.response.200.result`; object, required) — A WARP configuration tied to a single user. Multiple registrations can be created from a single WARP device.
  - `created_at` (`get-registration.response.200.result.created_at`; string, required) — The RFC3339 timestamp when the registration was created.
    - example: `"2025-02-14T13:17:00Z"`
  - `device` (`get-registration.response.200.result.device`; object, required) — Device details embedded inside of a registration.
    - `id` (`get-registration.response.200.result.device.id`; string, required) — The ID of the device.
      - example: `"32aa0404-78f1-49a4-99e0-97f575081356"`
    - `name` (`get-registration.response.200.result.device.name`; string, required) — The name of the device.
      - example: `"My Device"`
    - `client_version` (`get-registration.response.200.result.device.client_version`; string, optional) — Version of the WARP client.
      - example: `"1.0.0"`
  - `id` (`get-registration.response.200.result.id`; string, required) — The ID of the registration.
    - example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
  - `key` (`get-registration.response.200.result.key`; string, required) — The public key used to connect to the Cloudflare network.
    - example: `"U+QTP50RsWfeLGHF4tlGDnmGeuwtsz46KCHr5OyhWq00Rsdfl45mgnQAuEJ6CO0YrkyTl9FUf5iB0bwYR3g4EEFEHhtu6jFaqfMrBMBSz6itv9HQXkaR9OieKQ=="`
  - `last_seen_at` (`get-registration.response.200.result.last_seen_at`; string, required) — The RFC3339 timestamp when the registration was last seen.
    - example: `"2025-02-14T13:17:00Z"`
  - `registration_type` (`get-registration.response.200.result.registration_type`; string, required) — The registration client type, derived from device_type.
    - one of `"warp"`, `"browser_extension"` · example: `"warp"`
  - `updated_at` (`get-registration.response.200.result.updated_at`; string, required) — The RFC3339 timestamp when the registration was last updated.
    - example: `"2025-02-14T13:17:00Z"`
  - `deleted_at` (`get-registration.response.200.result.deleted_at`; string, optional, nullable) — The RFC3339 timestamp when the registration was deleted.
    - example: `"2025-02-14T13:17:00Z"`
  - `key_type` (`get-registration.response.200.result.key_type`; string, optional, nullable) — The type of encryption key used by the WARP client for the active key. Currently 'curve25519' for WireGuard and 'secp256r1' for MASQUE.
    - example: `"secp256r1"`
  - `policy` (`get-registration.response.200.result.policy`; object, optional) — The device settings profile assigned to this registration.
    - `default` (`get-registration.response.200.result.policy.default`; boolean, required) — Whether the device settings profile is the default profile for the account.
    - `deleted` (`get-registration.response.200.result.policy.deleted`; boolean, required) — Whether the device settings profile was deleted.
    - `id` (`get-registration.response.200.result.policy.id`; string, required) — The ID of the device settings profile.
      - example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
    - `name` (`get-registration.response.200.result.policy.name`; string, required) — The name of the device settings profile.
    - `updated_at` (`get-registration.response.200.result.policy.updated_at`; string, required) — The RFC3339 timestamp of when the device settings profile last changed for the registration.
      - example: `"2025-02-14T13:17:00Z"`
  - `revoked_at` (`get-registration.response.200.result.revoked_at`; string, optional, nullable) — The RFC3339 timestamp when the registration was revoked.
    - example: `"2025-02-14T13:17:00Z"`
  - `tunnel_type` (`get-registration.response.200.result.tunnel_type`; string, optional, nullable) — Type of the tunnel - wireguard or masque.
    - example: `"masque"`
  - `user` (`get-registration.response.200.result.user`; object, optional)
    - `email` (`get-registration.response.200.result.user.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `id` (`get-registration.response.200.result.user.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`get-registration.response.200.result.user.name`; string, optional) — The enrolled device user's name.
      - example: `"John Appleseed"`
  - `virtual_ipv4` (`get-registration.response.200.result.virtual_ipv4`; string, optional, nullable) — The virtual IPv4 address assigned to the network interface of the tunnel for this registration.
    - example: `"100.96.0.1"`
  - `virtual_ipv6` (`get-registration.response.200.result.virtual_ipv6`; string, optional, nullable) — The virtual IPv6 address assigned to the network interface of the tunnel for this registration.
    - example: `"2606:4700:0cf1:1000::1"`
- `success` (`get-registration.response.200.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`get-registration.response.4XX.errors`; array of object, required)
  - `code` (`get-registration.response.4XX.errors.code`; integer, required)
  - `message` (`get-registration.response.4XX.errors.message`; string, required)
- `messages` (`get-registration.response.4XX.messages`; array of object, required)
  - `code` (`get-registration.response.4XX.messages.code`; integer, required)
  - `message` (`get-registration.response.4XX.messages.message`; string, required)
- `result` (`get-registration.response.4XX.result`; object, required, nullable)
- `success` (`get-registration.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/registrations/methods/get/index.md
