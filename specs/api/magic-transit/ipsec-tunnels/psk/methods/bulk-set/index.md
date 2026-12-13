---
title: "Set Pre-Shared Keys (PSK) for IPsec tunnels"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Pre-Shared Keys (PSK) for IPsec tunnels

Path: API Reference › Magic Transit › Ipsec Tunnels › Psk

`POST /accounts/{account_id}/magic/ipsec_tunnels/psk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/ipsec_tunnels/psk`

Sets Pre-Shared Keys for multiple IPsec tunnels associated with an account. Use `?validate_only=true` as an optional query parameter to only run validation without persisting changes. After PSKs are applied, they are immediately persisted to Cloudflare's edge and cannot be retrieved later. Store the PSKs in a safe place.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `validate_only` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.query.validate_only`; boolean, optional) — If `true`, only run validation without persisting changes.

## Request body

_Required._

- `psks` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.psks`; array of object, required) — List of tunnel ID and PSK pairs.
  - `psk` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.psks.psk`; string, required) — A randomly generated or provided string for use in the IPsec tunnel.
    - example: `"O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy"`

## Example request

```json
{
  "psks": [
    {
      "psk": "O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf magic-transit ipsec-tunnels psk bulk-set \
    --psks <psks>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/ipsec_tunnels/psk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"psks":[{"id":"023e105f4ecef8ad9ca31a8372d0c353","psk":"O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.magicTransit.ipsecTunnels.pskSet({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  psks: [{ id: '023e105f4ecef8ad9ca31a8372d0c353', psk: 'O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy' }],
});

console.log(response.successfully_applied_psks);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.magic_transit.ipsec_tunnels.psk_set(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    psks=[{
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "psk": "O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy",
    }],
)
print(response.successfully_applied_psks)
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
  response, err := client.MagicTransit.IPSECTunnels.PSKSet(context.TODO(), magic_transit.IPSECTunnelPSKSetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    PSKs: cloudflare.F([]magic_transit.IPSECTunnelPSKSetParamsPSK{magic_transit.IPSECTunnelPSKSetParamsPSK{
      ID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      PSK: cloudflare.F("O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.SuccessfullyAppliedPSKs)
}

```

## Responses

### 200

Set Pre-Shared Keys (PSK) for IPsec tunnels response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "successfully_applied_psks": {
      "property1": {
        "ipsec_id": "12345_abc123def4567890abcdef1234567890",
        "ipsec_tunnel_id": "023e105f4ecef8ad9ca31a8372d0c353",
        "psk": "O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy",
        "psk_metadata": {
          "last_generated_on": "2017-06-14T05:20:00Z"
        }
      },
      "property2": {
        "ipsec_id": "12345_abc123def4567890abcdef1234567890",
        "ipsec_tunnel_id": "023e105f4ecef8ad9ca31a8372d0c353",
        "psk": "O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy",
        "psk_metadata": {
          "last_generated_on": "2017-06-14T05:20:00Z"
        }
      }
    },
    "unapplied_psks": {
      "property1": "string",
      "property2": "string"
    }
  },
  "success": true
}
```

- `errors` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.errors.message`; string, required)
- `messages` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.messages.message`; string, required)
- `result` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.result`; object, required)
  - `successfully_applied_psks` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.result.successfully_applied_psks`; map of magic\_ipsec\_tunnel\_applied\_psk, optional) — Map of tunnel IDs to successfully applied PSK details.
  - `unapplied_psks` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.result.unapplied_psks`; map of string, optional) — Map of tunnel IDs to failure reasons for PSKs that could not be applied.
- `success` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Set Pre-Shared Keys (PSK) for IPsec tunnels response failure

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

- `errors` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-ipsec-tunnels-set-pre-shared-keys-for-ipsec-tunnels.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/ipsec-tunnels/psk/methods/bulk-set/index.md
