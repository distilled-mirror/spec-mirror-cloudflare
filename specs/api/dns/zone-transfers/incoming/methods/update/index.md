---
title: "Update Secondary Zone Configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Secondary Zone Configuration

Path: API Reference › DNS › Zone Transfers › Incoming

`PUT /zones/{zone_id}/secondary_dns/incoming`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/secondary_dns/incoming`

Update secondary zone configuration for incoming zone transfers.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.path.zone_id`; string, required)
  - example: `"269d8f4853475ca241c4e730be286b20"`

## Request body

_Required._

- `auto_refresh_seconds` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.auto_refresh_seconds`; number, required) — How often should a secondary zone auto refresh regardless of DNS NOTIFY. Not applicable for primary zones.
  - minimum: `300` · default: `86400` · example: `86400`
- `name` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.name`; string, required) — Zone name.
  - example: `"www.example.com."`
- `peers` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.peers`; array of string, required) — A list of peer tags.
  - example: `["23ff594956f20c2a721606e94745a8aa","00920f38ce07c2e2f4df50b1f61d4194"]`

## Example request

```json
{
  "auto_refresh_seconds": 86400,
  "name": "www.example.com.",
  "peers": [
    "23ff594956f20c2a721606e94745a8aa",
    "00920f38ce07c2e2f4df50b1f61d4194"
  ]
}
```

## Code samples

### cf CLI

```cf
cf dns zone-transfers incoming update \
    --auto-refresh-seconds <auto-refresh-seconds> \
    --name <name> \
    --peers <peers>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/secondary_dns/incoming \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auto_refresh_seconds":86400,"id":"269d8f4853475ca241c4e730be286b20","name":"www.example.com.","peers":["23ff594956f20c2a721606e94745a8aa","00920f38ce07c2e2f4df50b1f61d4194"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const incoming = await client.dns.zoneTransfers.incoming.update({
  zone_id: '269d8f4853475ca241c4e730be286b20',
  auto_refresh_seconds: 86400,
  name: 'www.example.com.',
  peers: ['23ff594956f20c2a721606e94745a8aa', '00920f38ce07c2e2f4df50b1f61d4194'],
});

console.log(incoming.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
incoming = client.dns.zone_transfers.incoming.update(
    zone_id="269d8f4853475ca241c4e730be286b20",
    auto_refresh_seconds=86400,
    name="www.example.com.",
    peers=["23ff594956f20c2a721606e94745a8aa", "00920f38ce07c2e2f4df50b1f61d4194"],
)
print(incoming.id)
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
  incoming, err := client.DNS.ZoneTransfers.Incoming.Update(context.TODO(), dns.ZoneTransferIncomingUpdateParams{
    ZoneID: cloudflare.F("269d8f4853475ca241c4e730be286b20"),
    AutoRefreshSeconds: cloudflare.F(86400.000000),
    Name: cloudflare.F("www.example.com."),
    Peers: cloudflare.F([]string{"23ff594956f20c2a721606e94745a8aa", "00920f38ce07c2e2f4df50b1f61d4194"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", incoming.ID)
}

```

### Terraform

```terraform
resource "cloudflare_dns_zone_transfers_incoming" "example_dns_zone_transfers_incoming" {
  zone_id = "269d8f4853475ca241c4e730be286b20"
  auto_refresh_seconds = 86400
  name = "www.example.com."
  peers = ["23ff594956f20c2a721606e94745a8aa", "00920f38ce07c2e2f4df50b1f61d4194"]
}

# Import an existing cloudflare_dns_zone_transfers_incoming:
# terraform import cloudflare_dns_zone_transfers_incoming.example '<zone_id>'
```

## Responses

### 200

Update Secondary Zone Configuration response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "auto_refresh_seconds": 86400,
    "checked_time": "2019-10-24T17:09:42.883908+01:00",
    "created_time": "2019-10-24T17:09:42.883908+01:00",
    "id": "269d8f4853475ca241c4e730be286b20",
    "modified_time": "2019-10-24T17:09:42.883908+01:00",
    "name": "www.example.com.",
    "peers": [
      "23ff594956f20c2a721606e94745a8aa",
      "00920f38ce07c2e2f4df50b1f61d4194"
    ],
    "soa_serial": 2019102400
  }
}
```

- `errors` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result`; object, optional)
  - `auto_refresh_seconds` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result.auto_refresh_seconds`; number, optional) — How often should a secondary zone auto refresh regardless of DNS NOTIFY. Not applicable for primary zones.
    - minimum: `300` · default: `86400` · example: `86400`
  - `checked_time` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result.checked_time`; string, optional) — The time for a specific event.
    - example: `"2019-10-24T17:09:42.883908+01:00"`
  - `created_time` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result.created_time`; string, optional) — The time for a specific event.
    - example: `"2019-10-24T17:09:42.883908+01:00"`
  - `id` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result.id`; string, optional)
    - example: `"269d8f4853475ca241c4e730be286b20"`
  - `modified_time` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result.modified_time`; string, optional) — The time for a specific event.
    - example: `"2019-10-24T17:09:42.883908+01:00"`
  - `name` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result.name`; string, optional) — Zone name.
    - example: `"www.example.com."`
  - `peers` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result.peers`; array of string, optional) — A list of peer tags.
    - example: `["23ff594956f20c2a721606e94745a8aa","00920f38ce07c2e2f4df50b1f61d4194"]`
  - `soa_serial` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.200.result.soa_serial`; number, optional) — The serial number of the SOA for the given zone.
    - example: `2019102400`

### 4XX

Update Secondary Zone Configuration response failure.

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

- `errors` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-secondary-zone)-update-secondary-zone-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/incoming/methods/update/index.md
