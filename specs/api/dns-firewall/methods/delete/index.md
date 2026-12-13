---
title: "Delete DNS Firewall Cluster"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete DNS Firewall Cluster

Path: API Reference › DNS Firewall

`DELETE /accounts/{account_id}/dns_firewall/{dns_firewall_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_firewall/{dns_firewall_id}`

Delete a DNS Firewall cluster

Accepted token permissions (at least one required): `DNS Firewall Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dns_firewall_id` (`dns-firewall-delete-dns-firewall-cluster.path.dns_firewall_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`dns-firewall-delete-dns-firewall-cluster.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf dns-firewall delete <dns-firewall-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_firewall/$DNS_FIREWALL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dnsFirewall = await client.dnsFirewall.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(dnsFirewall.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dns_firewall = client.dns_firewall.delete(
    dns_firewall_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(dns_firewall.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/dns_firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  dnsFirewall, err := client.DNSFirewall.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    dns_firewall.DNSFirewallDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dnsFirewall.ID)
}

```

### Terraform

```terraform
resource "cloudflare_dns_firewall" "example_dns_firewall" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "My Awesome DNS Firewall cluster"
  upstream_ips = ["192.0.2.1", "198.51.100.1", "2001:DB8:100::CF"]
  attack_mitigation = {
    enabled = true
    only_when_upstream_unhealthy = false
  }
  deprecate_any_requests = true
  dns_firewall_ip_count = 2
  ecs_fallback = false
  maximum_cache_ttl = 900
  minimum_cache_ttl = 60
  negative_cache_ttl = 900
  ratelimit = 600
  retries = 2
}

# Import an existing cloudflare_dns_firewall:
# terraform import cloudflare_dns_firewall.example '<account_id>/<dns_firewall_id>'
```

## Responses

### 200

Delete DNS Firewall Cluster response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`dns-firewall-delete-dns-firewall-cluster.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-delete-dns-firewall-cluster.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-delete-dns-firewall-cluster.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-firewall-delete-dns-firewall-cluster.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-firewall-delete-dns-firewall-cluster.response.200.errors.source`; object, optional)
    - `pointer` (`dns-firewall-delete-dns-firewall-cluster.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-firewall-delete-dns-firewall-cluster.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-delete-dns-firewall-cluster.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-delete-dns-firewall-cluster.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-firewall-delete-dns-firewall-cluster.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-firewall-delete-dns-firewall-cluster.response.200.messages.source`; object, optional)
    - `pointer` (`dns-firewall-delete-dns-firewall-cluster.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-firewall-delete-dns-firewall-cluster.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-firewall-delete-dns-firewall-cluster.response.200.result`; object, optional)
  - `id` (`dns-firewall-delete-dns-firewall-cluster.response.200.result.id`; string, optional) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete DNS Firewall Cluster response failure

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

- `errors` (`dns-firewall-delete-dns-firewall-cluster.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-firewall-delete-dns-firewall-cluster.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-firewall-delete-dns-firewall-cluster.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-firewall-delete-dns-firewall-cluster.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns-firewall/methods/delete/index.md
