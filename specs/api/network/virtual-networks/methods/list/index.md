---
title: "List virtual networks"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List virtual networks

Path: API Reference › Network › Virtual Networks

`GET /accounts/{account_id}/teamnet/virtual_networks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/teamnet/virtual_networks`

Lists and filters virtual networks in an account.

Accepted token permissions (at least one required): `Cloudflare One Networks Write`, `Cloudflare One Networks Read`, `Cloudflare Tunnel Write`, `Cloudflare Tunnel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`tunnel-virtual-network-list-virtual-networks.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `page` (`tunnel-virtual-network-list-virtual-networks.query.page`; integer, optional) — Page number of paginated results, starting at 1. Defaults to 1.
  - minimum: `1`
- `per_page` (`tunnel-virtual-network-list-virtual-networks.query.per_page`; integer, optional) — Number of virtual networks per page, up to 1000. Defaults to 1000.
  - maximum: `1000` · minimum: `1`
- `id` (`tunnel-virtual-network-list-virtual-networks.query.id`; string, optional) — UUID of the virtual network.
  - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `name` (`tunnel-virtual-network-list-virtual-networks.query.name`; string, optional) — A user-friendly name for the virtual network.
  - maxLength: `256` · example: `"us-east-1-vpc"`
- `is_default` (`tunnel-virtual-network-list-virtual-networks.query.is_default`; boolean, optional, deprecated) — If `true`, only include the default virtual network. If `false`, exclude the default virtual network. If empty, all virtual networks will be included.
- `is_default_network` (`tunnel-virtual-network-list-virtual-networks.query.is_default_network`; boolean, optional) — If `true`, only include the default virtual network. If `false`, exclude the default virtual network. If empty, all virtual networks will be included.
- `is_deleted` (`tunnel-virtual-network-list-virtual-networks.query.is_deleted`; boolean, optional) — If `true`, only include deleted virtual networks. If `false`, exclude deleted virtual networks. If empty, all virtual networks will be included.

## Code samples

### cf CLI

```cf
cf network virtual-networks list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/teamnet/virtual_networks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const virtualNetwork of client.zeroTrust.networks.virtualNetworks.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(virtualNetwork.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.networks.virtual_networks.list(
    account_id="699d98642c564d2e855e9661899b7252",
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
  page, err := client.ZeroTrust.Networks.VirtualNetworks.List(context.TODO(), zero_trust.NetworkVirtualNetworkListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_tunnel_cloudflared_virtual_network" "example_zero_trust_tunnel_cloudflared_virtual_network" {
  account_id = "699d98642c564d2e855e9661899b7252"
  virtual_network_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_zero_trust_tunnel_cloudflared_virtual_networks" "example_zero_trust_tunnel_cloudflared_virtual_networks" {
  account_id = "699d98642c564d2e855e9661899b7252"
  id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  is_default = true
  is_default_network = true
  is_deleted = true
  name = "us-east-1-vpc"
}
```

## Responses

### 200

List virtual networks response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "comment": "Staging VPC for data science",
      "created_at": "2021-01-25T18:22:34.317854Z",
      "deleted_at": "2009-11-10T23:00:00Z",
      "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "is_default_network": true,
      "name": "us-east-1-vpc"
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

- `errors` (`tunnel-virtual-network-list-virtual-networks.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tunnel-virtual-network-list-virtual-networks.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tunnel-virtual-network-list-virtual-networks.response.200.errors.message`; string, required)
  - `context` (`tunnel-virtual-network-list-virtual-networks.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`tunnel-virtual-network-list-virtual-networks.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tunnel-virtual-network-list-virtual-networks.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tunnel-virtual-network-list-virtual-networks.response.200.messages.message`; string, required)
  - `context` (`tunnel-virtual-network-list-virtual-networks.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`tunnel-virtual-network-list-virtual-networks.response.200.result`; array of object, required)
  - `comment` (`tunnel-virtual-network-list-virtual-networks.response.200.result.comment`; string, required) — Optional remark describing the virtual network.
    - maxLength: `256` · default: `""` · example: `"Staging VPC for data science"`
  - `created_at` (`tunnel-virtual-network-list-virtual-networks.response.200.result.created_at`; string, required) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `id` (`tunnel-virtual-network-list-virtual-networks.response.200.result.id`; string, required) — UUID of the virtual network.
    - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `is_default_network` (`tunnel-virtual-network-list-virtual-networks.response.200.result.is_default_network`; boolean, required) — If `true`, this virtual network is the default for the account.
    - example: `true`
  - `name` (`tunnel-virtual-network-list-virtual-networks.response.200.result.name`; string, required) — A user-friendly name for the virtual network.
    - maxLength: `256` · example: `"us-east-1-vpc"`
  - `deleted_at` (`tunnel-virtual-network-list-virtual-networks.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
- `success` (`tunnel-virtual-network-list-virtual-networks.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`tunnel-virtual-network-list-virtual-networks.response.200.result_info`; object, optional)
  - `count` (`tunnel-virtual-network-list-virtual-networks.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`tunnel-virtual-network-list-virtual-networks.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`tunnel-virtual-network-list-virtual-networks.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`tunnel-virtual-network-list-virtual-networks.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List virtual networks response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`tunnel-virtual-network-list-virtual-networks.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tunnel-virtual-network-list-virtual-networks.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tunnel-virtual-network-list-virtual-networks.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tunnel-virtual-network-list-virtual-networks.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result_info` (`tunnel-virtual-network-list-virtual-networks.response.4XX.result_info`; object, optional)
  - `count` (`tunnel-virtual-network-list-virtual-networks.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`tunnel-virtual-network-list-virtual-networks.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`tunnel-virtual-network-list-virtual-networks.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`tunnel-virtual-network-list-virtual-networks.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/network/virtual-networks/methods/list/index.md
