---
title: "Delete Primary Zone Configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Primary Zone Configuration

Path: API Reference › DNS › Zone Transfers › Outgoing

`DELETE /zones/{zone_id}/secondary_dns/outgoing`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/secondary_dns/outgoing`

Delete primary zone configuration for outgoing zone transfers.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.path.zone_id`; string, required)
  - example: `"269d8f4853475ca241c4e730be286b20"`

## Code samples

### cf CLI

```cf
cf dns zone-transfers outgoing delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/secondary_dns/outgoing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const outgoing = await client.dns.zoneTransfers.outgoing.delete({
  zone_id: '269d8f4853475ca241c4e730be286b20',
});

console.log(outgoing.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
outgoing = client.dns.zone_transfers.outgoing.delete(
    zone_id="269d8f4853475ca241c4e730be286b20",
)
print(outgoing.id)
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
  outgoing, err := client.DNS.ZoneTransfers.Outgoing.Delete(context.TODO(), dns.ZoneTransferOutgoingDeleteParams{
    ZoneID: cloudflare.F("269d8f4853475ca241c4e730be286b20"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", outgoing.ID)
}

```

### Terraform

```terraform
resource "cloudflare_dns_zone_transfers_outgoing" "example_dns_zone_transfers_outgoing" {
  zone_id = "269d8f4853475ca241c4e730be286b20"
  name = "www.example.com."
  peers = ["23ff594956f20c2a721606e94745a8aa", "00920f38ce07c2e2f4df50b1f61d4194"]
}

# Import an existing cloudflare_dns_zone_transfers_outgoing:
# terraform import cloudflare_dns_zone_transfers_outgoing.example '<zone_id>'
```

## Responses

### 200

Delete Primary Zone Configuration response.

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

- `errors` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.result`; object, optional)
  - `id` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.200.result.id`; string, optional)
    - example: `"269d8f4853475ca241c4e730be286b20"`

### 4XX

Delete Primary Zone Configuration response failure.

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

- `errors` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-primary-zone)-delete-primary-zone-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/outgoing/methods/delete/index.md
