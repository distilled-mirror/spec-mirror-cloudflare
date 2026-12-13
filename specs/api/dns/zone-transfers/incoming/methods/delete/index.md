---
title: "Delete Secondary Zone Configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Secondary Zone Configuration

Path: API Reference › DNS › Zone Transfers › Incoming

`DELETE /zones/{zone_id}/secondary_dns/incoming`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/secondary_dns/incoming`

Delete secondary zone configuration for incoming zone transfers.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.path.zone_id`; string, required)
  - example: `"269d8f4853475ca241c4e730be286b20"`

## Code samples

### cf CLI

```cf
cf dns zone-transfers incoming delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/secondary_dns/incoming \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const incoming = await client.dns.zoneTransfers.incoming.delete({
  zone_id: '269d8f4853475ca241c4e730be286b20',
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
incoming = client.dns.zone_transfers.incoming.delete(
    zone_id="269d8f4853475ca241c4e730be286b20",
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
  incoming, err := client.DNS.ZoneTransfers.Incoming.Delete(context.TODO(), dns.ZoneTransferIncomingDeleteParams{
    ZoneID: cloudflare.F("269d8f4853475ca241c4e730be286b20"),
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

Delete Secondary Zone Configuration response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "269d8f4853475ca241c4e730be286b20"
  }
}
```

- `errors` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.result`; object, optional)
  - `id` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.200.result.id`; string, optional)
    - example: `"269d8f4853475ca241c4e730be286b20"`

### 4XX

Delete Secondary Zone Configuration response failure.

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

- `errors` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-secondary-zone)-delete-secondary-zone-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/incoming/methods/delete/index.md
