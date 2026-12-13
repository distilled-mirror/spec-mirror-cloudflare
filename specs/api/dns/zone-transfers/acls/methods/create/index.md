---
title: "Create ACL"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create ACL

Path: API Reference › DNS › Zone Transfers › ACLs

`POST /accounts/{account_id}/secondary_dns/acls`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secondary_dns/acls`

Create ACL.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secondary-dns-(-acl)-create-acl.path.account_id`; string, required)
  - example: `"01a7362d577a6c3019a474fd6f485823"`

## Request body

_Required._

- `ip_range` (`secondary-dns-(-acl)-create-acl.ip_range`; string, required) — Allowed IPv4/IPv6 address range of primary or secondary nameservers. This will be applied for the entire account. The IP range is used to allow additional NOTIFY IPs for secondary zones and IPs Cloudflare allows AXFR/IXFR requests from for primary zones. CIDRs are limited to a maximum of /24 for IPv4 and /64 for IPv6 respectively.
  - example: `"192.0.2.53/28"`
- `name` (`secondary-dns-(-acl)-create-acl.name`; string, required) — The name of the acl.
  - example: `"my-acl-1"`

## Example request

```json
{
  "ip_range": "192.0.2.53/28",
  "name": "my-acl-1"
}
```

## Code samples

### cf CLI

```cf
cf dns zone-transfers acls create \
    --ip-range <ip-range> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secondary_dns/acls \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ip_range":"192.0.2.53/28","name":"my-acl-1"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const acl = await client.dns.zoneTransfers.acls.create({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  ip_range: '192.0.2.53/28',
  name: 'my-acl-1',
});

console.log(acl.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
acl = client.dns.zone_transfers.acls.create(
    account_id="01a7362d577a6c3019a474fd6f485823",
    ip_range="192.0.2.53/28",
    name="my-acl-1",
)
print(acl.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  acl, err := client.DNS.ZoneTransfers.ACLs.New(context.TODO(), dns.ZoneTransferACLNewParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    IPRange: cloudflare.F("192.0.2.53/28"),
    Name: cloudflare.F("my-acl-1"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", acl.ID)
}

```

### Terraform

```terraform
resource "cloudflare_dns_zone_transfers_acl" "example_dns_zone_transfers_acl" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
  ip_range = "192.0.2.53/28"
  name = "my-acl-1"
}

# Import an existing cloudflare_dns_zone_transfers_acl:
# terraform import cloudflare_dns_zone_transfers_acl.example '<account_id>/<acl_id>'
```

## Responses

### 200

Create ACL response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "23ff594956f20c2a721606e94745a8aa",
    "ip_range": "192.0.2.53/28",
    "name": "my-acl-1"
  }
}
```

- `errors` (`secondary-dns-(-acl)-create-acl.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-acl)-create-acl.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-acl)-create-acl.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-acl)-create-acl.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-acl)-create-acl.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-acl)-create-acl.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-acl)-create-acl.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-acl)-create-acl.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-acl)-create-acl.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-acl)-create-acl.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-acl)-create-acl.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-acl)-create-acl.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-acl)-create-acl.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-acl)-create-acl.response.200.result`; object, optional)
  - `id` (`secondary-dns-(-acl)-create-acl.response.200.result.id`; string, required)
    - example: `"23ff594956f20c2a721606e94745a8aa"`
  - `ip_range` (`secondary-dns-(-acl)-create-acl.response.200.result.ip_range`; string, required) — Allowed IPv4/IPv6 address range of primary or secondary nameservers. This will be applied for the entire account. The IP range is used to allow additional NOTIFY IPs for secondary zones and IPs Cloudflare allows AXFR/IXFR requests from for primary zones. CIDRs are limited to a maximum of /24 for IPv4 and /64 for IPv6 respectively.
    - example: `"192.0.2.53/28"`
  - `name` (`secondary-dns-(-acl)-create-acl.response.200.result.name`; string, required) — The name of the acl.
    - example: `"my-acl-1"`

### 4XX

Create ACL response failure.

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
  "success": false,
  "result": null
}
```

- `errors` (`secondary-dns-(-acl)-create-acl.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-acl)-create-acl.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-acl)-create-acl.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-acl)-create-acl.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/acls/methods/create/index.md
