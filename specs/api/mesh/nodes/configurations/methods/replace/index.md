---
title: "Update Mesh node configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Mesh node configuration

Path: API Reference › Mesh › Nodes › Configurations

`PUT /accounts/{account_id}/warp_connector/{tunnel_id}/configurations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/warp_connector/{tunnel_id}/configurations`

Adds or updates the configuration for a Mesh node.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: WARP Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `tunnel_id` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `ha_mode` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.ha_mode`; string, required) — High-availability mode for the Mesh node. `none` means HA is enabled but no provider is configured yet (newly created nodes default to this). `disabled` means HA is explicitly turned off. `aws` uses AWS ENI move for failover. `local` uses virtual IPs (VIPs) on the local interface.
  - one of `"none"`, `"disabled"`, `"aws"`, `"local"` · example: `"aws"`
- `config` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.config`; one of, optional, nullable) — Provider-specific configuration. Required shape depends on ha_mode. For `aws`, must contain `fnr_id`. For `local`, must contain `vips`. For `none` and `disabled`, must be empty or omitted.
  - one of the following:
    - `tunnel_mesh_aws_config`
      - `fnr_id` (`tunnel_mesh_aws_config.fnr_id`; string, required) — Floating Network Resource ID — the secondary ENI that is moved between nodes on failover.
        - example: `"eni-0123456789abcdef0"`
    - `tunnel_mesh_local_config`
      - `vips` (`tunnel_mesh_local_config.vips`; array of object, required) — VIPs to assign on the CloudflareWARP interface.
        - `address` (`tunnel_mesh_local_config.vips.address`; string, required) — Virtual IP address (IPv4 or IPv6).
          - example: `"10.0.0.1"`
      - `vips_previous` (`tunnel_mesh_local_config.vips_previous`; array of object, optional) — VIPs to clean up on demotion or version drift.
        - `address` (`tunnel_mesh_local_config.vips_previous.address`; string, required) — Virtual IP address (IPv4 or IPv6).
          - example: `"10.0.0.1"`
    - `object` — Empty object for none/disabled modes.
- `nat_mode` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.nat_mode`; boolean, optional) — Whether source NAT is enabled. If omitted, the existing value is left unchanged.

## Example request

```json
{
  "config": {
    "fnr_id": "eni-0123456789abcdef0"
  },
  "ha_mode": "aws",
  "nat_mode": true
}
```

## Code samples

### cf CLI

```cf
cf mesh nodes configurations replace <tunnel-id> \
    --ha-mode <ha-mode>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/warp_connector/$TUNNEL_ID/configurations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ha_mode":"aws"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const configuration = await client.zeroTrust.tunnels.warpConnector.configurations.update(
  'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', ha_mode: 'aws' },
);

console.log(configuration.tunnel_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
configuration = client.zero_trust.tunnels.warp_connector.configurations.update(
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    ha_mode="aws",
)
print(configuration.tunnel_id)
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
  configuration, err := client.ZeroTrust.Tunnels.WARPConnector.Configurations.Update(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    zero_trust.TunnelWARPConnectorConfigurationUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      HaMode: cloudflare.F(zero_trust.TunnelWARPConnectorConfigurationUpdateParamsHaModeAws),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", configuration.TunnelID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_tunnel_warp_connector_config" "example_zero_trust_tunnel_warp_connector_config" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  tunnel_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  ha_mode = "aws"
  config = {
    fnr_id = "eni-0123456789abcdef0"
  }
}

# Import an existing cloudflare_zero_trust_tunnel_warp_connector_config:
# terraform import cloudflare_zero_trust_tunnel_warp_connector_config.example '<account_id>/<tunnel_id>'
```

## Responses

### 200

Update Mesh node configuration response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "config": {
      "fnr_id": "eni-0123456789abcdef0"
    },
    "configuration_version": 0,
    "created_at": "2021-01-25T18:22:34.317854Z",
    "ha_mode": "aws",
    "nat_mode": true,
    "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "updated_at": "2021-01-25T18:22:34.317854Z"
  }
}
```

- `errors` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.errors.source`; object, optional)
    - `pointer` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.messages.source`; object, optional)
    - `pointer` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.result`; object, optional)
  - `configuration_version` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.result.configuration_version`; integer, required) — Monotonically increasing configuration version, incremented on each PUT.
  - `created_at` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.result.created_at`; string, required) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `ha_mode` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.result.ha_mode`; string, required) — High-availability mode for the Mesh node. `none` means HA is enabled but no provider is configured yet (newly created nodes default to this). `disabled` means HA is explicitly turned off. `aws` uses AWS ENI move for failover. `local` uses virtual IPs (VIPs) on the local interface.
    - one of `"none"`, `"disabled"`, `"aws"`, `"local"` · example: `"aws"`
  - `nat_mode` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.result.nat_mode`; boolean, required) — Whether source NAT is enabled.
  - `tunnel_id` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.result.tunnel_id`; string, required) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `config` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.result.config`; one of, optional, nullable) — Provider-specific configuration. Present for `aws` and `local` modes.
    - one of the following:
      - `tunnel_mesh_aws_config`
        - `fnr_id` (`tunnel_mesh_aws_config.fnr_id`; string, required) — Floating Network Resource ID — the secondary ENI that is moved between nodes on failover.
          - example: `"eni-0123456789abcdef0"`
      - `tunnel_mesh_local_config`
        - `vips` (`tunnel_mesh_local_config.vips`; array of object, required) — VIPs to assign on the CloudflareWARP interface.
          - `address` (`tunnel_mesh_local_config.vips.address`; string, required) — Virtual IP address (IPv4 or IPv6).
            - example: `"10.0.0.1"`
        - `vips_previous` (`tunnel_mesh_local_config.vips_previous`; array of object, optional) — VIPs to clean up on demotion or version drift.
          - `address` (`tunnel_mesh_local_config.vips_previous.address`; string, required) — Virtual IP address (IPv4 or IPv6).
            - example: `"10.0.0.1"`
  - `updated_at` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.200.result.updated_at`; string, optional, nullable) — Timestamp of the last update. Null if never updated.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`

### 4XX

Update Mesh node configuration response failure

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

- `errors` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-configuration-update-warp-connector-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/mesh/nodes/configurations/methods/replace/index.md
