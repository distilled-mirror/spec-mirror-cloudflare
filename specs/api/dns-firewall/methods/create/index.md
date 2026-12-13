---
title: "Create DNS Firewall Cluster"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create DNS Firewall Cluster

Path: API Reference › DNS Firewall

`POST /accounts/{account_id}/dns_firewall`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_firewall`

Create a DNS Firewall cluster

Accepted token permissions (at least one required): `DNS Firewall Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dns-firewall-create-dns-firewall-cluster.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`dns-firewall-create-dns-firewall-cluster.name`; string, required) — DNS Firewall cluster name
  - maxLength: `160` · minLength: `1` · example: `"My Awesome DNS Firewall cluster"`
- `upstream_ips` (`dns-firewall-create-dns-firewall-cluster.upstream_ips`; dns-firewall\_upstream\_ips (array), required)
  - minLength: `1` · example: `["192.0.2.1","198.51.100.1","2001:DB8:100::CF"]`
  - any of the following:
    - `string` — Upstream DNS Server IPv4 address
    - `string` — Upstream DNS Server IPv6 address
- `attack_mitigation` (`dns-firewall-create-dns-firewall-cluster.attack_mitigation`; object, optional, nullable) — Attack mitigation settings
  - `enabled` (`dns-firewall-create-dns-firewall-cluster.attack_mitigation.enabled`; boolean, optional) — When enabled, automatically mitigate random-prefix attacks to protect upstream DNS servers
    - example: `true`
  - `only_when_upstream_unhealthy` (`dns-firewall-create-dns-firewall-cluster.attack_mitigation.only_when_upstream_unhealthy`; boolean, optional) — Only mitigate attacks when upstream servers seem unhealthy
    - default: `true` · example: `false`
- `deprecate_any_requests` (`dns-firewall-create-dns-firewall-cluster.deprecate_any_requests`; boolean, optional) — Whether to refuse to answer queries for the ANY type
  - example: `true`
- `ecs_fallback` (`dns-firewall-create-dns-firewall-cluster.ecs_fallback`; boolean, optional) — Whether to forward client IP (resolver) subnet if no EDNS Client Subnet is sent
  - example: `false`
- `maximum_cache_ttl` (`dns-firewall-create-dns-firewall-cluster.maximum_cache_ttl`; number, optional) — By default, Cloudflare attempts to cache responses for as long as indicated by the TTL received from upstream nameservers. This setting sets an upper bound on this duration. For caching purposes, higher TTLs will be decreased to the maximum value defined by this setting. This setting does not affect the TTL value in the DNS response Cloudflare returns to clients. Cloudflare will always forward the TTL value received from upstream nameservers.
  - maximum: `36000` · minimum: `30` · default: `900` · example: `900`
- `minimum_cache_ttl` (`dns-firewall-create-dns-firewall-cluster.minimum_cache_ttl`; number, optional) — By default, Cloudflare attempts to cache responses for as long as indicated by the TTL received from upstream nameservers. This setting sets a lower bound on this duration. For caching purposes, lower TTLs will be increased to the minimum value defined by this setting. This setting does not affect the TTL value in the DNS response Cloudflare returns to clients. Cloudflare will always forward the TTL value received from upstream nameservers. Note that, even with this setting, there is no guarantee that a response will be cached for at least the specified duration. Cached responses may be removed earlier for capacity or other operational reasons.
  - maximum: `36000` · minimum: `30` · default: `60` · example: `60`
- `negative_cache_ttl` (`dns-firewall-create-dns-firewall-cluster.negative_cache_ttl`; number, optional, nullable) — This setting controls how long DNS Firewall should cache negative responses (e.g., NXDOMAIN) from the upstream servers. This setting does not affect the TTL value in the DNS response Cloudflare returns to clients. Cloudflare will always forward the TTL value received from upstream nameservers.
  - maximum: `36000` · minimum: `30` · example: `900`
- `ratelimit` (`dns-firewall-create-dns-firewall-cluster.ratelimit`; number, optional, nullable) — Maximum number of DNS queries per second that will be forwarded to your upstream nameservers. The limit is enforced per server, where each server receives a fraction of the configured value. The actual aggregate rate for a data center may vary depending on how many servers are present. Responses served from cache do not count toward this limit. Set to null to disable rate limiting.
  - maximum: `1000000000` · minimum: `100` · example: `600`
- `retries` (`dns-firewall-create-dns-firewall-cluster.retries`; number, optional) — Number of retries for fetching DNS responses from upstream nameservers (not counting the initial attempt)
  - maximum: `2` · minimum: `0` · default: `2` · example: `2`
- `dns_firewall_ip_count` (`dns-firewall-create-dns-firewall-cluster.dns_firewall_ip_count`; integer, optional) — Number of IPv4 addresses to assign to the DNS Firewall cluster. Only used during cluster creation and cannot be changed later.
  - maximum: `10` · minimum: `1` · default: `2` · example: `2`

## Example request

```json
{
  "attack_mitigation": {
    "enabled": true,
    "only_when_upstream_unhealthy": false
  },
  "deprecate_any_requests": true,
  "ecs_fallback": false,
  "maximum_cache_ttl": 900,
  "minimum_cache_ttl": 60,
  "name": "My Awesome DNS Firewall cluster",
  "negative_cache_ttl": 900,
  "ratelimit": 600,
  "retries": 2,
  "upstream_ips": [
    "192.0.2.1",
    "198.51.100.1",
    "2001:DB8:100::CF"
  ],
  "dns_firewall_ip_count": 2
}
```

## Code samples

### cf CLI

```cf
cf dns-firewall create \
    --name <name> \
    --upstream-ips <upstream-ips>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_firewall \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"My Awesome DNS Firewall cluster","upstream_ips":["192.0.2.1","198.51.100.1","2001:DB8:100::CF"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dnsFirewall = await client.dnsFirewall.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'My Awesome DNS Firewall cluster',
  upstream_ips: ['192.0.2.1', '198.51.100.1', '2001:DB8:100::CF'],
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
dns_firewall = client.dns_firewall.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="My Awesome DNS Firewall cluster",
    upstream_ips=["192.0.2.1", "198.51.100.1", "2001:DB8:100::CF"],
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
  dnsFirewall, err := client.DNSFirewall.New(context.TODO(), dns_firewall.DNSFirewallNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("My Awesome DNS Firewall cluster"),
    UpstreamIPs: cloudflare.F([]dns_firewall.UpstreamIPsParam{"192.0.2.1", "198.51.100.1", "2001:DB8:100::CF"}),
  })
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

Create DNS Firewall Cluster response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "attack_mitigation": {
      "enabled": true,
      "only_when_upstream_unhealthy": false
    },
    "deprecate_any_requests": true,
    "ecs_fallback": false,
    "maximum_cache_ttl": 900,
    "minimum_cache_ttl": 60,
    "name": "My Awesome DNS Firewall cluster",
    "negative_cache_ttl": 900,
    "ratelimit": 600,
    "retries": 2,
    "upstream_ips": [
      "192.0.2.1",
      "198.51.100.1",
      "2001:DB8:100::CF"
    ],
    "dns_firewall_ips": [
      "203.0.113.1",
      "203.0.113.254",
      "2001:DB8:AB::CF",
      "2001:DB8:CD::CF"
    ],
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "modified_on": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`dns-firewall-create-dns-firewall-cluster.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-create-dns-firewall-cluster.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-create-dns-firewall-cluster.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-firewall-create-dns-firewall-cluster.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-firewall-create-dns-firewall-cluster.response.200.errors.source`; object, optional)
    - `pointer` (`dns-firewall-create-dns-firewall-cluster.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-firewall-create-dns-firewall-cluster.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-firewall-create-dns-firewall-cluster.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-firewall-create-dns-firewall-cluster.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-firewall-create-dns-firewall-cluster.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-firewall-create-dns-firewall-cluster.response.200.messages.source`; object, optional)
    - `pointer` (`dns-firewall-create-dns-firewall-cluster.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-firewall-create-dns-firewall-cluster.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-firewall-create-dns-firewall-cluster.response.200.result`; object, optional)
  - `deprecate_any_requests` (`dns-firewall-create-dns-firewall-cluster.response.200.result.deprecate_any_requests`; boolean, required) — Whether to refuse to answer queries for the ANY type
    - example: `true`
  - `ecs_fallback` (`dns-firewall-create-dns-firewall-cluster.response.200.result.ecs_fallback`; boolean, required) — Whether to forward client IP (resolver) subnet if no EDNS Client Subnet is sent
    - example: `false`
  - `maximum_cache_ttl` (`dns-firewall-create-dns-firewall-cluster.response.200.result.maximum_cache_ttl`; number, required) — By default, Cloudflare attempts to cache responses for as long as indicated by the TTL received from upstream nameservers. This setting sets an upper bound on this duration. For caching purposes, higher TTLs will be decreased to the maximum value defined by this setting. This setting does not affect the TTL value in the DNS response Cloudflare returns to clients. Cloudflare will always forward the TTL value received from upstream nameservers.
    - maximum: `36000` · minimum: `30` · default: `900` · example: `900`
  - `minimum_cache_ttl` (`dns-firewall-create-dns-firewall-cluster.response.200.result.minimum_cache_ttl`; number, required) — By default, Cloudflare attempts to cache responses for as long as indicated by the TTL received from upstream nameservers. This setting sets a lower bound on this duration. For caching purposes, lower TTLs will be increased to the minimum value defined by this setting. This setting does not affect the TTL value in the DNS response Cloudflare returns to clients. Cloudflare will always forward the TTL value received from upstream nameservers. Note that, even with this setting, there is no guarantee that a response will be cached for at least the specified duration. Cached responses may be removed earlier for capacity or other operational reasons.
    - maximum: `36000` · minimum: `30` · default: `60` · example: `60`
  - `name` (`dns-firewall-create-dns-firewall-cluster.response.200.result.name`; string, required) — DNS Firewall cluster name
    - maxLength: `160` · minLength: `1` · example: `"My Awesome DNS Firewall cluster"`
  - `negative_cache_ttl` (`dns-firewall-create-dns-firewall-cluster.response.200.result.negative_cache_ttl`; number, required, nullable) — This setting controls how long DNS Firewall should cache negative responses (e.g., NXDOMAIN) from the upstream servers. This setting does not affect the TTL value in the DNS response Cloudflare returns to clients. Cloudflare will always forward the TTL value received from upstream nameservers.
    - maximum: `36000` · minimum: `30` · example: `900`
  - `ratelimit` (`dns-firewall-create-dns-firewall-cluster.response.200.result.ratelimit`; number, required, nullable) — Maximum number of DNS queries per second that will be forwarded to your upstream nameservers. The limit is enforced per server, where each server receives a fraction of the configured value. The actual aggregate rate for a data center may vary depending on how many servers are present. Responses served from cache do not count toward this limit. Set to null to disable rate limiting.
    - maximum: `1000000000` · minimum: `100` · example: `600`
  - `retries` (`dns-firewall-create-dns-firewall-cluster.response.200.result.retries`; number, required) — Number of retries for fetching DNS responses from upstream nameservers (not counting the initial attempt)
    - maximum: `2` · minimum: `0` · default: `2` · example: `2`
  - `upstream_ips` (`dns-firewall-create-dns-firewall-cluster.response.200.result.upstream_ips`; dns-firewall\_upstream\_ips (array), required)
    - minLength: `1` · example: `["192.0.2.1","198.51.100.1","2001:DB8:100::CF"]`
    - any of the following:
      - `string` — Upstream DNS Server IPv4 address
      - `string` — Upstream DNS Server IPv6 address
  - `dns_firewall_ips` (`dns-firewall-create-dns-firewall-cluster.response.200.result.dns_firewall_ips`; dns-firewall\_dns\_firewall\_ips (array), required)
    - example: `["203.0.113.1","203.0.113.254","2001:DB8:AB::CF","2001:DB8:CD::CF"]`
    - any of the following:
      - `string` — Cloudflare-assigned DNS IPv4 address
      - `string` — Cloudflare-assigned DNS IPv6 address
  - `id` (`dns-firewall-create-dns-firewall-cluster.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_on` (`dns-firewall-create-dns-firewall-cluster.response.200.result.modified_on`; string, required) — Last modification of DNS Firewall cluster
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `attack_mitigation` (`dns-firewall-create-dns-firewall-cluster.response.200.result.attack_mitigation`; object, optional, nullable) — Attack mitigation settings
    - `enabled` (`dns-firewall-create-dns-firewall-cluster.response.200.result.attack_mitigation.enabled`; boolean, optional) — When enabled, automatically mitigate random-prefix attacks to protect upstream DNS servers
      - example: `true`
    - `only_when_upstream_unhealthy` (`dns-firewall-create-dns-firewall-cluster.response.200.result.attack_mitigation.only_when_upstream_unhealthy`; boolean, optional) — Only mitigate attacks when upstream servers seem unhealthy
      - default: `true` · example: `false`

### 4XX

Create DNS Firewall Cluster response failure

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

- `errors` (`dns-firewall-create-dns-firewall-cluster.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-firewall-create-dns-firewall-cluster.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-firewall-create-dns-firewall-cluster.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-firewall-create-dns-firewall-cluster.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns-firewall/methods/create/index.md
