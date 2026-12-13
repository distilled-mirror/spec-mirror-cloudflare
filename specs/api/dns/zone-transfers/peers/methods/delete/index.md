---
title: "Delete Peer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Peer

Path: API Reference › DNS › Zone Transfers › Peers

`DELETE /accounts/{account_id}/secondary_dns/peers/{peer_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secondary_dns/peers/{peer_id}`

Delete Peer.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `peer_id` (`secondary-dns-(-peer)-delete-peer.path.peer_id`; string, required)
  - example: `"23ff594956f20c2a721606e94745a8aa"`
- `account_id` (`secondary-dns-(-peer)-delete-peer.path.account_id`; string, required)
  - example: `"01a7362d577a6c3019a474fd6f485823"`

## Code samples

### cf CLI

```cf
cf dns zone-transfers peers delete <peer-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secondary_dns/peers/$PEER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const peer = await client.dns.zoneTransfers.peers.delete('23ff594956f20c2a721606e94745a8aa', {
  account_id: '01a7362d577a6c3019a474fd6f485823',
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
peer = client.dns.zone_transfers.peers.delete(
    peer_id="23ff594956f20c2a721606e94745a8aa",
    account_id="01a7362d577a6c3019a474fd6f485823",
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
  peer, err := client.DNS.ZoneTransfers.Peers.Delete(
    context.TODO(),
    "23ff594956f20c2a721606e94745a8aa",
    dns.ZoneTransferPeerDeleteParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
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

Delete Peer response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "23ff594956f20c2a721606e94745a8aa"
  }
}
```

- `errors` (`secondary-dns-(-peer)-delete-peer.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-peer)-delete-peer.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-peer)-delete-peer.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-peer)-delete-peer.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-peer)-delete-peer.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-peer)-delete-peer.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-peer)-delete-peer.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-peer)-delete-peer.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-peer)-delete-peer.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-peer)-delete-peer.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-peer)-delete-peer.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-peer)-delete-peer.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-peer)-delete-peer.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-peer)-delete-peer.response.200.result`; object, optional)
  - `id` (`secondary-dns-(-peer)-delete-peer.response.200.result.id`; string, optional)
    - example: `"23ff594956f20c2a721606e94745a8aa"`

### 4XX

Delete Peer response failure.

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

- `errors` (`secondary-dns-(-peer)-delete-peer.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-peer)-delete-peer.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-peer)-delete-peer.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-peer)-delete-peer.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/peers/methods/delete/index.md
