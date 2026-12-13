---
title: "List Site ACLs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Site ACLs

Path: API Reference › Magic Transit › Sites › ACLs

`GET /accounts/{account_id}/magic/sites/{site_id}/acls`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/sites/{site_id}/acls`

Lists Site ACLs associated with an account.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-site-acls-list-acls.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `site_id` (`magic-site-acls-list-acls.path.site_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit sites acls list \
    --site-id <site-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/sites/$SITE_ID/acls \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const acl of client.magicTransit.sites.acls.list('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(acl.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.magic_transit.sites.acls.list(
    site_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.MagicTransit.Sites.ACLs.List(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.SiteACLListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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
data "cloudflare_magic_transit_site_acls" "example_magic_transit_site_acls" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  site_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Site ACLs response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "description": "Allows local traffic between PIN pads and cash register.",
      "forward_locally": true,
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "lan_1": {
        "lan_id": "string",
        "lan_name": "string",
        "port_ranges": [
          "8080-9000"
        ],
        "ports": [
          1
        ],
        "subnets": [
          "192.0.2.1"
        ]
      },
      "lan_2": {
        "lan_id": "string",
        "lan_name": "string",
        "port_ranges": [
          "8080-9000"
        ],
        "ports": [
          1
        ],
        "subnets": [
          "192.0.2.1"
        ]
      },
      "name": "PIN Pad - Cash Register",
      "protocols": [
        "tcp"
      ],
      "unidirectional": true
    }
  ],
  "success": true
}
```

- `errors` (`magic-site-acls-list-acls.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-acls-list-acls.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-acls-list-acls.response.200.errors.message`; string, required)
- `messages` (`magic-site-acls-list-acls.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-acls-list-acls.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-acls-list-acls.response.200.messages.message`; string, required)
- `result` (`magic-site-acls-list-acls.response.200.result`; array of object, required)
  - `description` (`magic-site-acls-list-acls.response.200.result.description`; string, optional) — Description for the ACL.
    - example: `"Allows local traffic between PIN pads and cash register."`
  - `forward_locally` (`magic-site-acls-list-acls.response.200.result.forward_locally`; boolean, optional) — The desired forwarding action for this ACL policy. If set to "false", the policy will forward traffic to Cloudflare. If set to "true", the policy will forward traffic locally on the Magic Connector. If not included in request, will default to false.
  - `id` (`magic-site-acls-list-acls.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `lan_1` (`magic-site-acls-list-acls.response.200.result.lan_1`; object, optional)
    - `lan_id` (`magic-site-acls-list-acls.response.200.result.lan_1.lan_id`; string, required) — The identifier for the LAN you want to create an ACL policy with.
    - `lan_name` (`magic-site-acls-list-acls.response.200.result.lan_1.lan_name`; string, optional) — The name of the LAN based on the provided lan_id.
    - `port_ranges` (`magic-site-acls-list-acls.response.200.result.lan_1.port_ranges`; array of string, optional) — Array of port ranges on the provided LAN that will be included in the ACL. If no ports or port rangess are provided, communication on any port on this LAN is allowed.
    - `ports` (`magic-site-acls-list-acls.response.200.result.lan_1.ports`; array of integer, optional) — Array of ports on the provided LAN that will be included in the ACL. If no ports or port ranges are provided, communication on any port on this LAN is allowed.
    - `subnets` (`magic-site-acls-list-acls.response.200.result.lan_1.subnets`; array of magic\_acl-subnet, optional) — Array of subnet IPs within the LAN that will be included in the ACL. If no subnets are provided, communication on any subnets on this LAN are allowed.
      - one of the following: `magic_ip-address`, `magic_cidr`
  - `lan_2` (`magic-site-acls-list-acls.response.200.result.lan_2`; object, optional)
    - `lan_id` (`magic-site-acls-list-acls.response.200.result.lan_2.lan_id`; string, required) — The identifier for the LAN you want to create an ACL policy with.
    - `lan_name` (`magic-site-acls-list-acls.response.200.result.lan_2.lan_name`; string, optional) — The name of the LAN based on the provided lan_id.
    - `port_ranges` (`magic-site-acls-list-acls.response.200.result.lan_2.port_ranges`; array of string, optional) — Array of port ranges on the provided LAN that will be included in the ACL. If no ports or port rangess are provided, communication on any port on this LAN is allowed.
    - `ports` (`magic-site-acls-list-acls.response.200.result.lan_2.ports`; array of integer, optional) — Array of ports on the provided LAN that will be included in the ACL. If no ports or port ranges are provided, communication on any port on this LAN is allowed.
    - `subnets` (`magic-site-acls-list-acls.response.200.result.lan_2.subnets`; array of magic\_acl-subnet, optional) — Array of subnet IPs within the LAN that will be included in the ACL. If no subnets are provided, communication on any subnets on this LAN are allowed.
      - one of the following: `magic_ip-address`, `magic_cidr`
  - `name` (`magic-site-acls-list-acls.response.200.result.name`; string, optional) — The name of the ACL.
    - example: `"PIN Pad - Cash Register"`
  - `protocols` (`magic-site-acls-list-acls.response.200.result.protocols`; array of string, optional)
    - one of `"tcp"`, `"udp"`, `"icmp"`
  - `unidirectional` (`magic-site-acls-list-acls.response.200.result.unidirectional`; boolean, optional) — The desired traffic direction for this ACL policy. If set to "false", the policy will allow bidirectional traffic. If set to "true", the policy will only allow traffic in one direction. If not included in request, will default to false.
- `success` (`magic-site-acls-list-acls.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List Site ACLs response failure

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

- `errors` (`magic-site-acls-list-acls.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-site-acls-list-acls.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-site-acls-list-acls.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-site-acls-list-acls.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/sites/acls/methods/list/index.md
