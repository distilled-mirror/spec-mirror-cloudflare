---
title: "Create a virtual network"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a virtual network

Path: API Reference › Network › Virtual Networks

`POST /accounts/{account_id}/teamnet/virtual_networks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/teamnet/virtual_networks`

Adds a new virtual network to an account.

Accepted token permissions (at least one required): `Cloudflare One Networks Write`, `Cloudflare Tunnel Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`tunnel-virtual-network-create-a-virtual-network.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `name` (`tunnel-virtual-network-create-a-virtual-network.name`; string, required) — A user-friendly name for the virtual network.
  - maxLength: `256` · example: `"us-east-1-vpc"`
- `comment` (`tunnel-virtual-network-create-a-virtual-network.comment`; string, optional) — Optional remark describing the virtual network.
  - maxLength: `256` · default: `""` · example: `"Staging VPC for data science"`
- `is_default` (`tunnel-virtual-network-create-a-virtual-network.is_default`; boolean, optional, deprecated) — If `true`, this virtual network is the default for the account.
  - example: `true`
- `is_default_network` (`tunnel-virtual-network-create-a-virtual-network.is_default_network`; boolean, optional) — If `true`, this virtual network is the default for the account.
  - default: `false` · example: `false`

## Example request

```json
{
  "comment": "Staging VPC for data science",
  "is_default": true,
  "is_default_network": false,
  "name": "us-east-1-vpc"
}
```

## Code samples

### cf CLI

```cf
cf network virtual-networks create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/teamnet/virtual_networks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"us-east-1-vpc"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const virtualNetwork = await client.zeroTrust.networks.virtualNetworks.create({
  account_id: '699d98642c564d2e855e9661899b7252',
  name: 'us-east-1-vpc',
});

console.log(virtualNetwork.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
virtual_network = client.zero_trust.networks.virtual_networks.create(
    account_id="699d98642c564d2e855e9661899b7252",
    name="us-east-1-vpc",
)
print(virtual_network.id)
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
  virtualNetwork, err := client.ZeroTrust.Networks.VirtualNetworks.New(context.TODO(), zero_trust.NetworkVirtualNetworkNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Name: cloudflare.F("us-east-1-vpc"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", virtualNetwork.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_tunnel_cloudflared_virtual_network" "example_zero_trust_tunnel_cloudflared_virtual_network" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "us-east-1-vpc"
  comment = "Staging VPC for data science"
  is_default = true
  is_default_network = false
}

# Import an existing cloudflare_zero_trust_tunnel_cloudflared_virtual_network:
# terraform import cloudflare_zero_trust_tunnel_cloudflared_virtual_network.example '<account_id>/<virtual_network_id>'
```

## Responses

### 200

Create a virtual network response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "comment": "Staging VPC for data science",
    "created_at": "2021-01-25T18:22:34.317854Z",
    "deleted_at": "2009-11-10T23:00:00.000000Z",
    "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "is_default_network": true,
    "name": "us-east-1-vpc"
  },
  "success": true
}
```

- `errors` (`tunnel-virtual-network-create-a-virtual-network.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tunnel-virtual-network-create-a-virtual-network.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tunnel-virtual-network-create-a-virtual-network.response.200.errors.message`; string, required)
  - `context` (`tunnel-virtual-network-create-a-virtual-network.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`tunnel-virtual-network-create-a-virtual-network.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tunnel-virtual-network-create-a-virtual-network.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tunnel-virtual-network-create-a-virtual-network.response.200.messages.message`; string, required)
  - `context` (`tunnel-virtual-network-create-a-virtual-network.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`tunnel-virtual-network-create-a-virtual-network.response.200.result`; object, required)
  - `comment` (`tunnel-virtual-network-create-a-virtual-network.response.200.result.comment`; string, required) — Optional remark describing the virtual network.
    - maxLength: `256` · default: `""` · example: `"Staging VPC for data science"`
  - `created_at` (`tunnel-virtual-network-create-a-virtual-network.response.200.result.created_at`; string, required) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `id` (`tunnel-virtual-network-create-a-virtual-network.response.200.result.id`; string, required) — UUID of the virtual network.
    - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `is_default_network` (`tunnel-virtual-network-create-a-virtual-network.response.200.result.is_default_network`; boolean, required) — If `true`, this virtual network is the default for the account.
    - example: `true`
  - `name` (`tunnel-virtual-network-create-a-virtual-network.response.200.result.name`; string, required) — A user-friendly name for the virtual network.
    - maxLength: `256` · example: `"us-east-1-vpc"`
  - `deleted_at` (`tunnel-virtual-network-create-a-virtual-network.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00.000000Z"`
- `success` (`tunnel-virtual-network-create-a-virtual-network.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create a virtual network response failure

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

- `errors` (`tunnel-virtual-network-create-a-virtual-network.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tunnel-virtual-network-create-a-virtual-network.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tunnel-virtual-network-create-a-virtual-network.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tunnel-virtual-network-create-a-virtual-network.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/network/virtual-networks/methods/create/index.md
