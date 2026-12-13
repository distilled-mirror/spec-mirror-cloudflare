---
title: "Stop full PCAP"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Stop full PCAP

Path: API Reference › Magic Transit › PCAPs

`PUT /accounts/{account_id}/pcaps/{pcap_id}/stop`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pcaps/{pcap_id}/stop`

Stop full PCAP.

Accepted token permissions (at least one required): `Magic Firewall Packet Captures - Write PCAPs API`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `pcap_id` (`magic-pcap-collection-stop-full-pcap.path.pcap_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`magic-pcap-collection-stop-full-pcap.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit pcaps stop <pcap-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pcaps/$PCAP_ID/stop \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.magicTransit.pcaps.stop('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.magic_transit.pcaps.stop(
    pcap_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.MagicTransit.PCAPs.Stop(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.PCAPStopParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 204

Stop full PCAP response.

### 4XX

Stop full PCAP response failure (client error).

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

- `errors` (`magic-pcap-collection-stop-full-pcap.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`magic-pcap-collection-stop-full-pcap.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-pcap-collection-stop-full-pcap.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`magic-pcap-collection-stop-full-pcap.response.4XX.messages`; array of object, optional)
  - example: `[]`

### 5XX

Stop full PCAP response failure (server error).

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

- `errors` (`magic-pcap-collection-stop-full-pcap.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`magic-pcap-collection-stop-full-pcap.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-pcap-collection-stop-full-pcap.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`magic-pcap-collection-stop-full-pcap.response.5XX.messages`; array of object, optional)
  - example: `[]`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/pcaps/methods/stop/index.md
