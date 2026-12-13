---
title: "Delete a device managed network"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a device managed network

Path: API Reference › Zero Trust › Devices › Networks

`DELETE /accounts/{account_id}/devices/networks/{network_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/networks/{network_id}`

Deletes a device managed network and fetches a list of the remaining device managed networks for an account.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `network_id` (`device-managed-networks-delete-device-managed-network.path.network_id`; string, required) — API UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`device-managed-networks-delete-device-managed-network.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust devices networks delete <network-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/networks/$NETWORK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const deviceNetwork of client.zeroTrust.devices.networks.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
)) {
  console.log(deviceNetwork.network_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.networks.delete(
    network_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page.network_id)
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
  page, err := client.ZeroTrust.Devices.Networks.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DeviceNetworkDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_managed_networks" "example_zero_trust_device_managed_networks" {
  account_id = "699d98642c564d2e855e9661899b7252"
  config = {
    tls_sockaddr = "foo.bar:1234"
    sha256 = "b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"
  }
  name = "managed-network-1"
  type = "tls"
}

# Import an existing cloudflare_zero_trust_device_managed_networks:
# terraform import cloudflare_zero_trust_device_managed_networks.example '<account_id>/<network_id>'
```

## Responses

### 200

Delete a device managed network response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "config": {
        "sha256": "b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c",
        "tls_sockaddr": "foo.bar:1234"
      },
      "name": "managed-network-1",
      "network_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "type": "tls"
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

- `errors` (`device-managed-networks-delete-device-managed-network.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-managed-networks-delete-device-managed-network.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-managed-networks-delete-device-managed-network.response.200.errors.message`; string, required)
- `messages` (`device-managed-networks-delete-device-managed-network.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-managed-networks-delete-device-managed-network.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-managed-networks-delete-device-managed-network.response.200.messages.message`; string, required)
- `result` (`device-managed-networks-delete-device-managed-network.response.200.result`; array of object, required)
  - `config` (`device-managed-networks-delete-device-managed-network.response.200.result.config`; teams-devices\_schemas-config\_response, optional) — The configuration object containing information for the WARP client to detect the managed network.
    - example: `{"sha256":"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c","tls_sockaddr":"foo.bar:1234"}`
    - one of the following:
      - `teams-devices_tls_config_response`
        - `tls_sockaddr` (`teams-devices_tls_config_response.tls_sockaddr`; string, required) — A network address of the form "host:port" that the WARP client will use to detect the presence of a TLS host.
          - example: `"foobar:1234"`
        - `sha256` (`teams-devices_tls_config_response.sha256`; string, optional) — The SHA-256 hash of the TLS certificate presented by the host found at tls_sockaddr. If absent, regular certificate verification (trusted roots, valid timestamp, etc) will be used to validate the certificate.
          - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
  - `name` (`device-managed-networks-delete-device-managed-network.response.200.result.name`; string, optional) — The name of the device managed network. This name must be unique.
    - example: `"managed-network-1"`
  - `network_id` (`device-managed-networks-delete-device-managed-network.response.200.result.network_id`; string, optional) — API UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `type` (`device-managed-networks-delete-device-managed-network.response.200.result.type`; string, optional) — The type of device managed network.
    - one of `"tls"` · example: `"tls"`
- `success` (`device-managed-networks-delete-device-managed-network.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`device-managed-networks-delete-device-managed-network.response.200.result_info`; object, optional)
  - `count` (`device-managed-networks-delete-device-managed-network.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`device-managed-networks-delete-device-managed-network.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`device-managed-networks-delete-device-managed-network.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`device-managed-networks-delete-device-managed-network.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Delete a device managed network response failure.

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

- `errors` (`device-managed-networks-delete-device-managed-network.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-managed-networks-delete-device-managed-network.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-managed-networks-delete-device-managed-network.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-managed-networks-delete-device-managed-network.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/networks/methods/delete/index.md
