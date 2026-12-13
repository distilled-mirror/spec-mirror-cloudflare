---
title: "Force DNS NOTIFY"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Force DNS NOTIFY

Path: API Reference › DNS › Zone Transfers › Outgoing

`POST /zones/{zone_id}/secondary_dns/outgoing/force_notify`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/secondary_dns/outgoing/force_notify`

Notifies the secondary nameserver(s) and clears IXFR backlog of primary zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`secondary-dns-(-primary-zone)-force-dns-notify.path.zone_id`; string, required)
  - example: `"269d8f4853475ca241c4e730be286b20"`

## Code samples

### cf CLI

```cf
cf dns zone-transfers outgoing force-notify
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/secondary_dns/outgoing/force_notify \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dns.zoneTransfers.outgoing.forceNotify({
  zone_id: '269d8f4853475ca241c4e730be286b20',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns.zone_transfers.outgoing.force_notify(
    zone_id="269d8f4853475ca241c4e730be286b20",
)
print(response)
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
  response, err := client.DNS.ZoneTransfers.Outgoing.ForceNotify(context.TODO(), dns.ZoneTransferOutgoingForceNotifyParams{
    ZoneID: cloudflare.F("269d8f4853475ca241c4e730be286b20"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Force DNS NOTIFY response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "OK"
}
```

- `errors` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`secondary-dns-(-primary-zone)-force-dns-notify.response.200.result`; string, optional) — When force_notify query parameter is set to true, the response is a simple string.
  - example: `"OK"`

### 4XX

Force DNS NOTIFY response failure.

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

- `errors` (`secondary-dns-(-primary-zone)-force-dns-notify.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-primary-zone)-force-dns-notify.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-primary-zone)-force-dns-notify.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-primary-zone)-force-dns-notify.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/outgoing/methods/force-notify/index.md
