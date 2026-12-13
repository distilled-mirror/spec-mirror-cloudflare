---
title: "Disable Outgoing Zone Transfers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Disable Outgoing Zone Transfers

Path: API Reference › DNS › Zone Transfers › Outgoing

`POST /zones/{zone_id}/secondary_dns/outgoing/disable`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/secondary_dns/outgoing/disable`

Disable outgoing zone transfers for primary zone and clears IXFR backlog of primary zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.path.zone_id`; string, required)
  - example: `"269d8f4853475ca241c4e730be286b20"`

## Code samples

### cf CLI

```cf
cf dns zone-transfers outgoing disable
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/secondary_dns/outgoing/disable \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const disableTransfer = await client.dns.zoneTransfers.outgoing.disable({
  zone_id: '269d8f4853475ca241c4e730be286b20',
});

console.log(disableTransfer);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
disable_transfer = client.dns.zone_transfers.outgoing.disable(
    zone_id="269d8f4853475ca241c4e730be286b20",
)
print(disable_transfer)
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
  disableTransfer, err := client.DNS.ZoneTransfers.Outgoing.Disable(context.TODO(), dns.ZoneTransferOutgoingDisableParams{
    ZoneID: cloudflare.F("269d8f4853475ca241c4e730be286b20"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", disableTransfer)
}

```

## Responses

### 200

Disable Outgoing Zone Transfers response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "Disabled"
}
```

- `errors` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.200.result`; string, optional) — The zone transfer status of a primary zone.
  - example: `"Disabled"`

### 4XX

Disable Outgoing Zone Transfers response failure.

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

- `errors` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-primary-zone)-disable-outgoing-zone-transfers.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/outgoing/methods/disable/index.md
