---
title: "List registrations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List registrations

Path: API Reference › Zero Trust › Devices › Registrations

`GET /accounts/{account_id}/devices/registrations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/registrations`

Lists WARP registrations.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-registrations.path.account_id`; string, required)

## Query parameters

- `user.id` (`list-registrations.query.user.id`; array of string, optional) — Filter by user ID.
- `seen_after` (`list-registrations.query.seen_after`; string, optional) — Filter by the last_seen timestamp - returns only registrations last seen after this timestamp.
- `seen_before` (`list-registrations.query.seen_before`; string, optional) — Filter by the last_seen timestamp - returns only registrations last seen before this timestamp.
- `status` (`list-registrations.query.status`; string, optional) — Filter by registration status. Defaults to 'active'.
  - one of `"active"`, `"all"`, `"revoked"`
- `registration_type` (`list-registrations.query.registration_type`; string, optional) — Filter by registration client type.
  - one of `"warp"`, `"browser_extension"` · example: `"warp"`
- `per_page` (`list-registrations.query.per_page`; integer, optional) — The maximum number of devices to return in a single response.
  - format: `uint64` · minimum: `1`
- `search` (`list-registrations.query.search`; string, optional) — Filter by registration details.
- `sort_by` (`list-registrations.query.sort_by`; string, optional) — The registration field to order results by.
  - one of `"id"`, `"user.name"`, `"user.email"`, `"last_seen_at"`, `"created_at"`
- `sort_order` (`list-registrations.query.sort_order`; string, optional) — Sort direction.
  - one of `"asc"`, `"desc"`
- `cursor` (`list-registrations.query.cursor`; string, optional) — Opaque token indicating the starting position when requesting the next set of records. A cursor value can be obtained from the result_info.cursor field in the response.
- `id` (`list-registrations.query.id`; array of string, optional) — Filter by registration ID.
- `device.id` (`list-registrations.query.device.id`; string, optional) — Filter by WARP device ID.
- `policy.id` (`list-registrations.query.policy.id`; string, optional) — Filter by the ID of the device settings profile assigned to the registration.
  - format: `uuid` · example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
- `include` (`list-registrations.query.include`; string, optional) — Comma-separated list of additional information that should be included in the registration response. Supported values are: "policy".

## Code samples

### cf CLI

```cf
cf zero-trust devices registrations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/registrations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const registrationListResponse of client.zeroTrust.devices.registrations.list({
  account_id: 'account_id',
})) {
  console.log(registrationListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.registrations.list(
    account_id="account_id",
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
  page, err := client.ZeroTrust.Devices.Registrations.List(context.TODO(), zero_trust.DeviceRegistrationListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of registrations response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "created_at": "2025-02-14T13:17:00Z",
      "deleted_at": null,
      "device": {
        "client_version": "1.0.0",
        "id": "32aa0404-78f1-49a4-99e0-97f575081356",
        "name": "My Device"
      },
      "id": "11ffb86f-3f0c-4306-b4a2-e62f872b166a",
      "key": "U+QTP50RsWfeLGHF4tlGDnmGeuwtsz46KCHr5OyhWq00Rsdfl45mgnQAuEJ6CO0YrkyTl9FUf5iB0bwYR3g4EEFEHhtu6jFaqfMrBMBSz6itv9HQXkaR9OieKQ==",
      "key_type": "secp256r1",
      "last_seen_at": "2025-02-14T13:17:00Z",
      "registration_type": "warp",
      "revoked_at": null,
      "tunnel_type": "masque",
      "updated_at": "2025-02-14T13:17:00Z",
      "user": {
        "email": "alice@example.org",
        "id": "30323c1f-318d-4ec9-92c7-5a8c4d25c4fc",
        "name": "Alice"
      }
    },
    {
      "created_at": "2025-02-15T10:20:00Z",
      "deleted_at": null,
      "device": {
        "client_version": "1.0.1",
        "id": "43bb1515-8902-50b5-aa01-a88686192467",
        "name": "Bob's Laptop"
      },
      "id": "22eedc7a-4a1d-5417-c5b3-f73a983c277b",
      "key": "V/RSP61StXgfmLHJG5umHEonHfvxtz57LDIs6PziXr11Stegm56nhrRBvFK7DP1ZsLzUm0GVg6jC1cxZS4h5FFGFJiju7kGbrgNsCNCT77juw0IRYlS0QpjgLR==",
      "key_type": "secp256r1",
      "last_seen_at": "2025-02-15T10:25:00Z",
      "registration_type": "browser_extension",
      "revoked_at": null,
      "tunnel_type": "masque",
      "updated_at": "2025-02-15T10:25:00Z",
      "user": {
        "email": "bob@example.com",
        "id": "41434d2a-429e-5fd0-a3d8-6b9d5e36d5ad",
        "name": "Bob"
      }
    }
  ],
  "result_info": {
    "count": 2,
    "cursor": "ais86dftf.asdf7ba8",
    "per_page": 10,
    "total_count": null
  },
  "success": true
}
```

- `errors` (`list-registrations.response.200.errors`; array of object, required)
  - `code` (`list-registrations.response.200.errors.code`; integer, required)
  - `message` (`list-registrations.response.200.errors.message`; string, required)
- `messages` (`list-registrations.response.200.messages`; array of object, required)
  - `code` (`list-registrations.response.200.messages.code`; integer, required)
  - `message` (`list-registrations.response.200.messages.message`; string, required)
- `result` (`list-registrations.response.200.result`; array of object, required)
  - `created_at` (`list-registrations.response.200.result.created_at`; string, required) — The RFC3339 timestamp when the registration was created.
    - example: `"2025-02-14T13:17:00Z"`
  - `device` (`list-registrations.response.200.result.device`; object, required) — Device details embedded inside of a registration.
    - `id` (`list-registrations.response.200.result.device.id`; string, required) — The ID of the device.
      - example: `"32aa0404-78f1-49a4-99e0-97f575081356"`
    - `name` (`list-registrations.response.200.result.device.name`; string, required) — The name of the device.
      - example: `"My Device"`
    - `client_version` (`list-registrations.response.200.result.device.client_version`; string, optional) — Version of the WARP client.
      - example: `"1.0.0"`
  - `id` (`list-registrations.response.200.result.id`; string, required) — The ID of the registration.
    - example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
  - `key` (`list-registrations.response.200.result.key`; string, required) — The public key used to connect to the Cloudflare network.
    - example: `"U+QTP50RsWfeLGHF4tlGDnmGeuwtsz46KCHr5OyhWq00Rsdfl45mgnQAuEJ6CO0YrkyTl9FUf5iB0bwYR3g4EEFEHhtu6jFaqfMrBMBSz6itv9HQXkaR9OieKQ=="`
  - `last_seen_at` (`list-registrations.response.200.result.last_seen_at`; string, required) — The RFC3339 timestamp when the registration was last seen.
    - example: `"2025-02-14T13:17:00Z"`
  - `registration_type` (`list-registrations.response.200.result.registration_type`; string, required) — The registration client type, derived from device_type.
    - one of `"warp"`, `"browser_extension"` · example: `"warp"`
  - `updated_at` (`list-registrations.response.200.result.updated_at`; string, required) — The RFC3339 timestamp when the registration was last updated.
    - example: `"2025-02-14T13:17:00Z"`
  - `deleted_at` (`list-registrations.response.200.result.deleted_at`; string, optional, nullable) — The RFC3339 timestamp when the registration was deleted.
    - example: `"2025-02-14T13:17:00Z"`
  - `key_type` (`list-registrations.response.200.result.key_type`; string, optional, nullable) — The type of encryption key used by the WARP client for the active key. Currently 'curve25519' for WireGuard and 'secp256r1' for MASQUE.
    - example: `"secp256r1"`
  - `policy` (`list-registrations.response.200.result.policy`; object, optional) — The device settings profile assigned to this registration.
    - `default` (`list-registrations.response.200.result.policy.default`; boolean, required) — Whether the device settings profile is the default profile for the account.
    - `deleted` (`list-registrations.response.200.result.policy.deleted`; boolean, required) — Whether the device settings profile was deleted.
    - `id` (`list-registrations.response.200.result.policy.id`; string, required) — The ID of the device settings profile.
      - example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
    - `name` (`list-registrations.response.200.result.policy.name`; string, required) — The name of the device settings profile.
    - `updated_at` (`list-registrations.response.200.result.policy.updated_at`; string, required) — The RFC3339 timestamp of when the device settings profile last changed for the registration.
      - example: `"2025-02-14T13:17:00Z"`
  - `revoked_at` (`list-registrations.response.200.result.revoked_at`; string, optional, nullable) — The RFC3339 timestamp when the registration was revoked.
    - example: `"2025-02-14T13:17:00Z"`
  - `tunnel_type` (`list-registrations.response.200.result.tunnel_type`; string, optional, nullable) — Type of the tunnel - wireguard or masque.
    - example: `"masque"`
  - `user` (`list-registrations.response.200.result.user`; object, optional)
    - `email` (`list-registrations.response.200.result.user.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `id` (`list-registrations.response.200.result.user.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`list-registrations.response.200.result.user.name`; string, optional) — The enrolled device user's name.
      - example: `"John Appleseed"`
  - `virtual_ipv4` (`list-registrations.response.200.result.virtual_ipv4`; string, optional, nullable) — The virtual IPv4 address assigned to the network interface of the tunnel for this registration.
    - example: `"100.96.0.1"`
  - `virtual_ipv6` (`list-registrations.response.200.result.virtual_ipv6`; string, optional, nullable) — The virtual IPv6 address assigned to the network interface of the tunnel for this registration.
    - example: `"2606:4700:0cf1:1000::1"`
- `success` (`list-registrations.response.200.success`; boolean, required) — Whether the API call was successful.
- `result_info` (`list-registrations.response.200.result_info`; object, optional) — V4 public API Pagination/Cursor info.
  - example: `{"count":1,"cursor":"ais86dftf.asdf7ba8","per_page":10,"total_count":null}`
  - `count` (`list-registrations.response.200.result_info.count`; integer, required) — Number of records in the response.
  - `cursor` (`list-registrations.response.200.result_info.cursor`; string, required) — Opaque token to request the next set of records.
  - `per_page` (`list-registrations.response.200.result_info.per_page`; integer, required) — The limit for the number of records in the response.
  - `total_count` (`list-registrations.response.200.result_info.total_count`; integer, optional, nullable) — Total number of records available.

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

- `errors` (`list-registrations.response.4XX.errors`; array of object, required)
  - `code` (`list-registrations.response.4XX.errors.code`; integer, required)
  - `message` (`list-registrations.response.4XX.errors.message`; string, required)
- `messages` (`list-registrations.response.4XX.messages`; array of object, required)
  - `code` (`list-registrations.response.4XX.messages.code`; integer, required)
  - `message` (`list-registrations.response.4XX.messages.message`; string, required)
- `result` (`list-registrations.response.4XX.result`; object, required, nullable)
- `success` (`list-registrations.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/registrations/methods/list/index.md
