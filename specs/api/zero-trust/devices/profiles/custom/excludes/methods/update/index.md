---
title: "Set the Split Tunnel exclude list for a device settings profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set the Split Tunnel exclude list for a device settings profile

Path: API Reference › Zero Trust › Devices › Profiles › Custom › Excludes

`PUT /accounts/{account_id}/devices/policy/{policy_id}/exclude`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/policy/{policy_id}/exclude`

Sets the list of routes excluded from the WARP client's tunnel for a specific device settings profile.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `policy_id` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.path.policy_id`; string, required)
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `address` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.address`; string, optional) — The address in CIDR format to exclude from the tunnel. If `address` is present, `host` must not be present.
  - example: `"192.0.2.0/24"`
- `description` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.description`; string, optional, nullable) — A description of the Split Tunnel item, displayed in the client UI. Null is treated as an empty description.
  - maxLength: `100` · example: `"Exclude testing domains from the tunnel"`
- `host` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.host`; string, optional) — The domain name to exclude from the tunnel. If `host` is present, `address` must not be present.
  - example: `"*.example.com"`

## Example request

```json
[
  {
    "address": "192.0.2.0/24",
    "description": "Exclude testing domains from the tunnel",
    "host": "*.example.com"
  }
]
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/policy/$POLICY_ID/exclude \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const splitTunnelExclude of client.zeroTrust.devices.policies.custom.excludes.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252', body: [{ address: '192.0.2.0/24' }] },
)) {
  console.log(splitTunnelExclude);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.policies.custom.excludes.update(
    policy_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
    body=[{
        "address": "192.0.2.0/24"
    }],
)
page = page.result[0]
print(page)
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
  page, err := client.ZeroTrust.Devices.Policies.Custom.Excludes.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DevicePolicyCustomExcludeUpdateParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      Body: []zero_trust.DevicePolicyCustomExcludeUpdateParamsBodyUnion{zero_trust.DevicePolicyCustomExcludeUpdateParamsBodyTeamsDevicesExcludeSplitTunnelWithAddressRequest{
        Address: cloudflare.F("192.0.2.0/24"),
      }},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Set the Split Tunnel exclude list for a device settings profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "address": "192.0.2.0/24",
      "description": "Exclude testing domains from the tunnel"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.errors.message`; string, required)
- `messages` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.messages.message`; string, required)
- `result` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result`; array of teams-devices\_split\_tunnel, required)
  - every option has:
    - `description` (`<option>.description`; string, optional) — A description of the Split Tunnel item, displayed in the client UI.
      - maxLength: `100` · example: `"Exclude testing domains from the tunnel"`
  - one of the following, each adding:
    - `teams-devices_exclude_split_tunnel_with_address`
      - `address` (`teams-devices_exclude_split_tunnel_with_address.address`; string, required) — The address in CIDR format to exclude from the tunnel. If `address` is present, `host` must not be present.
        - example: `"192.0.2.0/24"`
    - `teams-devices_exclude_split_tunnel_with_host`
      - `host` (`teams-devices_exclude_split_tunnel_with_host.host`; string, required) — The domain name to exclude from the tunnel. If `host` is present, `address` must not be present.
        - example: `"*.example.com"`
- `success` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info`; object, optional)
  - `count` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Set the Split Tunnel exclude list for a device settings profile response failure.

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

- `errors` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-set-split-tunnel-exclude-list-for-a-device-settings-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/custom/excludes/methods/update/index.md
