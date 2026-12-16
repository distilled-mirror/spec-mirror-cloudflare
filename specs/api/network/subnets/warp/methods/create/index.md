---
title: "Create WARP IP subnet"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create WARP IP subnet

Path: API Reference › Network › Subnets › WARP

`POST /accounts/{account_id}/zerotrust/subnets/warp`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/subnets/warp`

Create a WARP IP assignment subnet. Currently, only IPv4 subnets can be created.

**Network constraints:**
- The network must be within one of the following private IP ranges:
  - `10.0.0.0/8` (RFC 1918)
  - `172.16.0.0/12` (RFC 1918)
  - `192.168.0.0/16` (RFC 1918)
  - `100.64.0.0/10` (RFC 6598 - CGNAT)
- The subnet must have a prefix length of `/24` or larger (e.g., `/16`, `/20`, `/24` are valid; `/25`, `/28` are not)

Accepted token permissions (at least one required): `Cloudflare One Networks Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-networks-subnet-create-warp.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `name` (`zero-trust-networks-subnet-create-warp.name`; string, required) — A user-friendly name for the subnet.
  - example: `"IPv4 Cloudflare Source IPs"`
- `network` (`zero-trust-networks-subnet-create-warp.network`; string, required) — The private IPv4 or IPv6 range defining the subnet, in CIDR notation.
  - example: `"100.64.0.0/12"`
- `comment` (`zero-trust-networks-subnet-create-warp.comment`; string, optional) — An optional description of the subnet.
  - default: `""` · example: `"example comment"`
- `is_default_network` (`zero-trust-networks-subnet-create-warp.is_default_network`; boolean, optional) — If `true`, this is the default subnet for the account. There can only be one default subnet per account.
  - default: `false`

## Example request

```json
{
  "comment": "example comment",
  "is_default_network": false,
  "name": "IPv4 Cloudflare Source IPs",
  "network": "100.64.0.0/12"
}
```

## Code samples

### cf CLI

```cf
cf network subnets warp create \
    --name <name> \
    --network <network>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/subnets/warp \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"IPv4 Cloudflare Source IPs","network":"100.64.0.0/12"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subnet = await client.zeroTrust.networks.subnets.warp.create({
  account_id: '699d98642c564d2e855e9661899b7252',
  name: 'IPv4 Cloudflare Source IPs',
  network: '100.64.0.0/12',
});

console.log(subnet.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subnet = client.zero_trust.networks.subnets.warp.create(
    account_id="699d98642c564d2e855e9661899b7252",
    name="IPv4 Cloudflare Source IPs",
    network="100.64.0.0/12",
)
print(subnet.id)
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
  subnet, err := client.ZeroTrust.Networks.Subnets.WARP.New(context.TODO(), zero_trust.NetworkSubnetWARPNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Name: cloudflare.F("IPv4 Cloudflare Source IPs"),
    Network: cloudflare.F("100.64.0.0/12"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subnet.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_subnet" "example_zero_trust_device_subnet" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "IPv4 Cloudflare Source IPs"
  network = "100.64.0.0/12"
  comment = "example comment"
  is_default_network = true
}

# Import an existing cloudflare_zero_trust_device_subnet:
# terraform import cloudflare_zero_trust_device_subnet.example '<account_id>/<subnet_id>'
```

## Responses

### 200

Create subnet response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "capacity": {
      "total": 254,
      "used": 42
    },
    "comment": "example comment",
    "created_at": "2021-01-25T18:22:34.317854Z",
    "deleted_at": "2009-11-10T23:00:00.000000Z",
    "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "is_default_network": false,
    "name": "IPv4 Cloudflare Source IPs",
    "network": "100.64.0.0/12",
    "subnet_type": "cloudflare_source"
  },
  "success": true
}
```

- `errors` (`zero-trust-networks-subnet-create-warp.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-subnet-create-warp.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-subnet-create-warp.response.200.errors.message`; string, required)
  - `context` (`zero-trust-networks-subnet-create-warp.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-networks-subnet-create-warp.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-subnet-create-warp.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-subnet-create-warp.response.200.messages.message`; string, required)
  - `context` (`zero-trust-networks-subnet-create-warp.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-networks-subnet-create-warp.response.200.result`; object, required)
  - `capacity` (`zero-trust-networks-subnet-create-warp.response.200.result.capacity`; object, optional) — IP capacity information for the subnet.
    - `total` (`zero-trust-networks-subnet-create-warp.response.200.result.capacity.total`; integer, optional) — Total number of assignable IPs in the subnet.
      - example: `254`
    - `used` (`zero-trust-networks-subnet-create-warp.response.200.result.capacity.used`; integer, optional) — Number of assigned IPs in the subnet.
      - example: `42`
  - `comment` (`zero-trust-networks-subnet-create-warp.response.200.result.comment`; string, optional) — An optional description of the subnet.
    - default: `""` · example: `"example comment"`
  - `created_at` (`zero-trust-networks-subnet-create-warp.response.200.result.created_at`; string, optional) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `deleted_at` (`zero-trust-networks-subnet-create-warp.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00.000000Z"`
  - `id` (`zero-trust-networks-subnet-create-warp.response.200.result.id`; string, optional) — The UUID of the subnet.
    - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `is_default_network` (`zero-trust-networks-subnet-create-warp.response.200.result.is_default_network`; boolean, optional) — If `true`, this is the default subnet for the account. There can only be one default subnet per account.
    - default: `false`
  - `name` (`zero-trust-networks-subnet-create-warp.response.200.result.name`; string, optional) — A user-friendly name for the subnet.
    - example: `"IPv4 Cloudflare Source IPs"`
  - `network` (`zero-trust-networks-subnet-create-warp.response.200.result.network`; string, optional) — The private IPv4 or IPv6 range defining the subnet, in CIDR notation.
    - example: `"100.64.0.0/12"`
  - `subnet_type` (`zero-trust-networks-subnet-create-warp.response.200.result.subnet_type`; string, optional) — The type of subnet.
    - one of `"cloudflare_source"`, `"initial_resolved_ip"`, `"warp"` · example: `"cloudflare_source"`
- `success` (`zero-trust-networks-subnet-create-warp.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create subnet response failure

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

- `errors` (`zero-trust-networks-subnet-create-warp.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-networks-subnet-create-warp.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-networks-subnet-create-warp.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-networks-subnet-create-warp.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/network/subnets/warp/methods/create/index.md
