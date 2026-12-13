---
title: "Generate Pre-Shared Key (PSK) for IPsec tunnels"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate Pre-Shared Key (PSK) for IPsec tunnels

Path: API Reference › Magic Transit › Ipsec Tunnels › Psk

`POST /accounts/{account_id}/magic/ipsec_tunnels/{ipsec_tunnel_id}/psk_generate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/ipsec_tunnels/{ipsec_tunnel_id}/psk_generate`

Generates a Pre-Shared Key for a specific IPsec tunnel used in the IKE session. Use `?validate_only=true` as an optional query parameter to only run validation without persisting changes. After a PSK is generated, the PSK is immediately persisted to Cloudflare's edge and cannot be retrieved later. Store the PSK in a safe place.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `ipsec_tunnel_id` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.path.ipsec_tunnel_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit ipsec-tunnels psk generate <ipsec-tunnel-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/ipsec_tunnels/$IPSEC_TUNNEL_ID/psk_generate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.magicTransit.ipsecTunnels.pskGenerate(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.ipsec_tunnel_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.magic_transit.ipsec_tunnels.psk_generate(
    ipsec_tunnel_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.ipsec_tunnel_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.MagicTransit.IPSECTunnels.PSKGenerate(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.IPSECTunnelPSKGenerateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.IPSECTunnelID)
}

```

## Responses

### 200

Generate Pre-Shared Key (PSK) for IPsec tunnels response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "ipsec_tunnel_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "psk": "O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy",
    "psk_metadata": {
      "last_generated_on": "2017-06-14T05:20:00Z"
    }
  },
  "success": true
}
```

- `errors` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.errors.message`; string, required)
- `messages` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.messages.message`; string, required)
- `result` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.result`; object, required)
  - `ipsec_tunnel_id` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.result.ipsec_tunnel_id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `psk` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.result.psk`; string, optional) — A randomly generated or provided string for use in the IPsec tunnel.
    - example: `"O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy"`
  - `psk_metadata` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.result.psk_metadata`; object, optional) — The PSK metadata that includes when the PSK was generated.
    - `last_generated_on` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.result.psk_metadata.last_generated_on`; string, optional) — The date and time the tunnel was last modified.
      - format: `date-time` · example: `"2017-06-14T05:20:00Z"`
- `success` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Generate Pre-Shared Key (PSK) for IPsec tunnels response failure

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

- `errors` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-ipsec-tunnels-generate-pre-shared-key-(-psk)-for-ipsec-tunnels.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/ipsec-tunnels/psk/methods/generate/index.md
