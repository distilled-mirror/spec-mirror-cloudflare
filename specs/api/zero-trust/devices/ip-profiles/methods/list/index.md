---
title: "List IP profiles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List IP profiles

Path: API Reference › Zero Trust › Devices › IP Profiles

`GET /accounts/{account_id}/devices/ip-profiles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/ip-profiles`

Lists WARP Device IP profiles.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-ip-profiles.path.account_id`; string, required)

## Query parameters

- `page` (`list-ip-profiles.query.page`; integer, optional) — The page number to return.
  - minimum: `1` · default: `1`
- `per_page` (`list-ip-profiles.query.per_page`; integer, optional) — The number of IP profiles to return per page.
  - maximum: `100` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf zero-trust devices ip-profiles list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/ip-profiles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ipProfile of client.zeroTrust.devices.ipProfiles.list({
  account_id: 'account_id',
})) {
  console.log(ipProfile.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.ip_profiles.list(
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
  page, err := client.ZeroTrust.Devices.IPProfiles.List(context.TODO(), zero_trust.DeviceIPProfileListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_device_ip_profile" "example_zero_trust_device_ip_profile" {
  account_id = "account_id"
  profile_id = "profile_id"
}

data "cloudflare_zero_trust_device_ip_profiles" "example_zero_trust_device_ip_profiles" {
  account_id = "account_id"
}
```

## Responses

### 200

List Device IP profiles response.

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
  "result": [
    {
      "created_at": "2025-02-14T13:17:00.123456789Z",
      "description": "example comment",
      "enabled": true,
      "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "match": "identity.email == \"test@cloudflare.com\"",
      "name": "IPv4 Cloudflare Source IPs",
      "precedence": 100,
      "subnet_id": "b70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "updated_at": "2025-02-14T13:17:00.123456789Z"
    }
  ],
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 10,
    "total_count": 10,
    "total_pages": 1
  },
  "success": true
}
```

- `errors` (`list-ip-profiles.response.200.errors`; array of object, required)
  - `code` (`list-ip-profiles.response.200.errors.code`; integer, required)
  - `message` (`list-ip-profiles.response.200.errors.message`; string, required)
- `messages` (`list-ip-profiles.response.200.messages`; array of object, required)
  - `code` (`list-ip-profiles.response.200.messages.code`; integer, required)
  - `message` (`list-ip-profiles.response.200.messages.message`; string, required)
- `result` (`list-ip-profiles.response.200.result`; array of object, required)
  - `created_at` (`list-ip-profiles.response.200.result.created_at`; string, required) — The RFC3339Nano timestamp when the Device IP profile was created.
    - example: `"2025-02-14T13:17:00.123456789Z"`
  - `description` (`list-ip-profiles.response.200.result.description`; string, required, nullable) — An optional description of the Device IP profile.
    - example: `"example comment"`
  - `enabled` (`list-ip-profiles.response.200.result.enabled`; boolean, required) — Whether the Device IP profile is enabled.
    - example: `true`
  - `id` (`list-ip-profiles.response.200.result.id`; string, required) — The ID of the Device IP profile.
    - example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `match` (`list-ip-profiles.response.200.result.match`; string, required) — The wirefilter expression to match registrations. Available values: "identity.name", "identity.email", "identity.groups.id", "identity.groups.name", "identity.groups.email", "identity.saml_attributes".
    - maxLength: `10000` · example: `"identity.email == \"test@cloudflare.com\""`
  - `name` (`list-ip-profiles.response.200.result.name`; string, required) — A user-friendly name for the Device IP profile.
    - example: `"IPv4 Cloudflare Source IPs"`
  - `precedence` (`list-ip-profiles.response.200.result.precedence`; integer, required) — The precedence of the Device IP profile. Lower values indicate higher precedence. Device IP profile will be evaluated in ascending order of this field.
    - example: `100`
  - `subnet_id` (`list-ip-profiles.response.200.result.subnet_id`; string, required) — The ID of the Subnet.
    - example: `"b70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `updated_at` (`list-ip-profiles.response.200.result.updated_at`; string, required) — The RFC3339Nano timestamp when the Device IP profile was last updated.
    - example: `"2025-02-14T13:17:00.123456789Z"`
- `success` (`list-ip-profiles.response.200.success`; boolean, required) — Whether the API call was successful.
- `result_info` (`list-ip-profiles.response.200.result_info`; object, optional)
  - example: `{"count":1,"page":1,"per_page":10,"total_count":10,"total_pages":1}`
  - `count` (`list-ip-profiles.response.200.result_info.count`; integer, required) — Number of records in the response.
  - `page` (`list-ip-profiles.response.200.result_info.page`; integer, required) — The page size number of the response.
  - `per_page` (`list-ip-profiles.response.200.result_info.per_page`; integer, required) — The limit for the number of records in the response.
  - `total_count` (`list-ip-profiles.response.200.result_info.total_count`; integer, required) — Total number of records available.
  - `total_pages` (`list-ip-profiles.response.200.result_info.total_pages`; integer, optional) — Total number of pages available.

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

- `errors` (`list-ip-profiles.response.4XX.errors`; array of object, required)
  - `code` (`list-ip-profiles.response.4XX.errors.code`; integer, required)
  - `message` (`list-ip-profiles.response.4XX.errors.message`; string, required)
- `messages` (`list-ip-profiles.response.4XX.messages`; array of object, required)
  - `code` (`list-ip-profiles.response.4XX.messages.code`; integer, required)
  - `message` (`list-ip-profiles.response.4XX.messages.message`; string, required)
- `result` (`list-ip-profiles.response.4XX.result`; object, required, nullable)
- `success` (`list-ip-profiles.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/ip-profiles/methods/list/index.md
