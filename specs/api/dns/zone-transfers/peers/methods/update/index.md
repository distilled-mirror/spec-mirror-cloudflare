---
title: "Update Peer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Peer

Path: API Reference › DNS › Zone Transfers › Peers

`PUT /accounts/{account_id}/secondary_dns/peers/{peer_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secondary_dns/peers/{peer_id}`

Modify Peer.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `peer_id` (`secondary-dns-(-peer)-update-peer.path.peer_id`; string, required)
  - example: `"23ff594956f20c2a721606e94745a8aa"`
- `account_id` (`secondary-dns-(-peer)-update-peer.path.account_id`; string, required)
  - example: `"01a7362d577a6c3019a474fd6f485823"`

## Request body

_Required._

- `name` (`secondary-dns-(-peer)-update-peer.name`; string, required) — The name of the peer.
  - example: `"my-peer-1"`
- `ip` (`secondary-dns-(-peer)-update-peer.ip`; string, optional) — IPv4/IPv6 address of primary or secondary nameserver, depending on what zone this peer is linked to. For primary zones this IP defines the IP of the secondary nameserver Cloudflare will NOTIFY upon zone changes. For secondary zones this IP defines the IP of the primary nameserver Cloudflare will send AXFR/IXFR requests to.
  - example: `"192.0.2.53"`
- `ixfr_enable` (`secondary-dns-(-peer)-update-peer.ixfr_enable`; boolean, optional) — Enable IXFR transfer protocol, default is AXFR. Only applicable to secondary zones.
  - example: `false`
- `port` (`secondary-dns-(-peer)-update-peer.port`; number, optional) — DNS port of primary or secondary nameserver, depending on what zone this peer is linked to.
  - example: `53`
- `tsig_id` (`secondary-dns-(-peer)-update-peer.tsig_id`; string, optional) — TSIG authentication will be used for zone transfer if configured.
  - example: `"69cd1e104af3e6ed3cb344f263fd0d5a"`

## Example request

```json
{
  "ip": "192.0.2.53",
  "ixfr_enable": false,
  "name": "my-peer-1",
  "port": 53,
  "tsig_id": "69cd1e104af3e6ed3cb344f263fd0d5a"
}
```

## Code samples

### cf CLI

```cf
cf dns zone-transfers peers update <peer-id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secondary_dns/peers/$PEER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":"23ff594956f20c2a721606e94745a8aa","name":"my-peer-1"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const peer = await client.dns.zoneTransfers.peers.update('23ff594956f20c2a721606e94745a8aa', {
  account_id: '01a7362d577a6c3019a474fd6f485823',
  name: 'my-peer-1',
});

console.log(peer.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
peer = client.dns.zone_transfers.peers.update(
    peer_id="23ff594956f20c2a721606e94745a8aa",
    account_id="01a7362d577a6c3019a474fd6f485823",
    name="my-peer-1",
)
print(peer.id)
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
  peer, err := client.DNS.ZoneTransfers.Peers.Update(
    context.TODO(),
    "23ff594956f20c2a721606e94745a8aa",
    dns.ZoneTransferPeerUpdateParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      Peer: dns.PeerParam{
        Name: cloudflare.F("my-peer-1"),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", peer.ID)
}

```

### Terraform

```terraform
resource "cloudflare_dns_zone_transfers_peer" "example_dns_zone_transfers_peer" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
  name = "my-peer-1"
}

# Import an existing cloudflare_dns_zone_transfers_peer:
# terraform import cloudflare_dns_zone_transfers_peer.example '<account_id>/<peer_id>'
```

## Responses

### 200

Update Peer response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "23ff594956f20c2a721606e94745a8aa",
    "ip": "192.0.2.53",
    "ixfr_enable": false,
    "name": "my-peer-1",
    "port": 53,
    "tsig_id": "69cd1e104af3e6ed3cb344f263fd0d5a"
  }
}
```

- `errors` (`secondary-dns-(-peer)-update-peer.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-peer)-update-peer.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-peer)-update-peer.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-peer)-update-peer.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-peer)-update-peer.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-peer)-update-peer.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-peer)-update-peer.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-peer)-update-peer.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-peer)-update-peer.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-peer)-update-peer.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-peer)-update-peer.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-peer)-update-peer.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-peer)-update-peer.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-peer)-update-peer.response.200.result`; object, optional)
  - `id` (`secondary-dns-(-peer)-update-peer.response.200.result.id`; string, required)
    - example: `"23ff594956f20c2a721606e94745a8aa"`
  - `name` (`secondary-dns-(-peer)-update-peer.response.200.result.name`; string, required) — The name of the peer.
    - example: `"my-peer-1"`
  - `ip` (`secondary-dns-(-peer)-update-peer.response.200.result.ip`; string, optional) — IPv4/IPv6 address of primary or secondary nameserver, depending on what zone this peer is linked to. For primary zones this IP defines the IP of the secondary nameserver Cloudflare will NOTIFY upon zone changes. For secondary zones this IP defines the IP of the primary nameserver Cloudflare will send AXFR/IXFR requests to.
    - example: `"192.0.2.53"`
  - `ixfr_enable` (`secondary-dns-(-peer)-update-peer.response.200.result.ixfr_enable`; boolean, optional) — Enable IXFR transfer protocol, default is AXFR. Only applicable to secondary zones.
    - example: `false`
  - `port` (`secondary-dns-(-peer)-update-peer.response.200.result.port`; number, optional) — DNS port of primary or secondary nameserver, depending on what zone this peer is linked to.
    - example: `53`
  - `tsig_id` (`secondary-dns-(-peer)-update-peer.response.200.result.tsig_id`; string, optional) — TSIG authentication will be used for zone transfer if configured.
    - example: `"69cd1e104af3e6ed3cb344f263fd0d5a"`

### 4XX

Update Peer response failure.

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

- `errors` (`secondary-dns-(-peer)-update-peer.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-peer)-update-peer.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-peer)-update-peer.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-peer)-update-peer.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/peers/methods/update/index.md
