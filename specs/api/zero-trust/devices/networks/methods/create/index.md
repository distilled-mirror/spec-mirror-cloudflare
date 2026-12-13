---
title: "Create a device managed network"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a device managed network

Path: API Reference › Zero Trust › Devices › Networks

`POST /accounts/{account_id}/devices/networks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/networks`

Creates a new device managed network.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`device-managed-networks-create-device-managed-network.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `config` (`device-managed-networks-create-device-managed-network.config`; one of, required) — The configuration object containing information for the WARP client to detect the managed network.
  - example: `{"sha256":"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c","tls_sockaddr":"foo.bar:1234"}`
  - one of the following:
    - `teams-devices_tls_config_request`
      - `tls_sockaddr` (`teams-devices_tls_config_request.tls_sockaddr`; string, required) — A network address of the form "host:port" that the WARP client will use to detect the presence of a TLS host.
        - example: `"foobar:1234"`
      - `sha256` (`teams-devices_tls_config_request.sha256`; string, optional) — The SHA-256 hash of the TLS certificate presented by the host found at tls_sockaddr. If absent, regular certificate verification (trusted roots, valid timestamp, etc) will be used to validate the certificate.
        - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
- `name` (`device-managed-networks-create-device-managed-network.name`; string, required) — The name of the device managed network. This name must be unique.
  - example: `"managed-network-1"`
- `type` (`device-managed-networks-create-device-managed-network.type`; string, required) — The type of device managed network.
  - one of `"tls"` · example: `"tls"`

## Example request

```json
{
  "config": {
    "sha256": "b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c",
    "tls_sockaddr": "foo.bar:1234"
  },
  "name": "managed-network-1",
  "type": "tls"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust devices networks create \
    --network-config-tls-sockaddr <network-config-tls-sockaddr> \
    --name <name> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/networks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"config":{"sha256":"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c","tls_sockaddr":"foo.bar:1234"},"name":"managed-network-1","type":"tls"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deviceNetwork = await client.zeroTrust.devices.networks.create({
  account_id: '699d98642c564d2e855e9661899b7252',
  config: { tls_sockaddr: 'foo.bar:1234' },
  name: 'managed-network-1',
  type: 'tls',
});

console.log(deviceNetwork.network_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
device_network = client.zero_trust.devices.networks.create(
    account_id="699d98642c564d2e855e9661899b7252",
    config={
        "tls_sockaddr": "foo.bar:1234"
    },
    name="managed-network-1",
    type="tls",
)
print(device_network.network_id)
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
  deviceNetwork, err := client.ZeroTrust.Devices.Networks.New(context.TODO(), zero_trust.DeviceNetworkNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Config: cloudflare.F(zero_trust.DeviceNetworkNewParamsConfig{
      TLSSockaddr: cloudflare.F("foo.bar:1234"),
    }),
    Name: cloudflare.F("managed-network-1"),
    Type: cloudflare.F(zero_trust.DeviceNetworkNewParamsTypeTLS),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", deviceNetwork.NetworkID)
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

Create a device managed networks response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "config": {
      "sha256": "b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c",
      "tls_sockaddr": "foo.bar:1234"
    },
    "name": "managed-network-1",
    "network_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "type": "tls"
  },
  "success": true
}
```

- `errors` (`device-managed-networks-create-device-managed-network.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`device-managed-networks-create-device-managed-network.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-managed-networks-create-device-managed-network.response.200.errors.message`; string, required)
- `messages` (`device-managed-networks-create-device-managed-network.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`device-managed-networks-create-device-managed-network.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`device-managed-networks-create-device-managed-network.response.200.messages.message`; string, required)
- `result` (`device-managed-networks-create-device-managed-network.response.200.result`; object, required)
  - `config` (`device-managed-networks-create-device-managed-network.response.200.result.config`; teams-devices\_schemas-config\_response, optional) — The configuration object containing information for the WARP client to detect the managed network.
    - example: `{"sha256":"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c","tls_sockaddr":"foo.bar:1234"}`
    - one of the following:
      - `teams-devices_tls_config_response`
        - `tls_sockaddr` (`teams-devices_tls_config_response.tls_sockaddr`; string, required) — A network address of the form "host:port" that the WARP client will use to detect the presence of a TLS host.
          - example: `"foobar:1234"`
        - `sha256` (`teams-devices_tls_config_response.sha256`; string, optional) — The SHA-256 hash of the TLS certificate presented by the host found at tls_sockaddr. If absent, regular certificate verification (trusted roots, valid timestamp, etc) will be used to validate the certificate.
          - example: `"b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"`
  - `name` (`device-managed-networks-create-device-managed-network.response.200.result.name`; string, optional) — The name of the device managed network. This name must be unique.
    - example: `"managed-network-1"`
  - `network_id` (`device-managed-networks-create-device-managed-network.response.200.result.network_id`; string, optional) — API UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `type` (`device-managed-networks-create-device-managed-network.response.200.result.type`; string, optional) — The type of device managed network.
    - one of `"tls"` · example: `"tls"`
- `success` (`device-managed-networks-create-device-managed-network.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create a device managed networks response failure.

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

- `errors` (`device-managed-networks-create-device-managed-network.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`device-managed-networks-create-device-managed-network.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`device-managed-networks-create-device-managed-network.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`device-managed-networks-create-device-managed-network.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/networks/methods/create/index.md
