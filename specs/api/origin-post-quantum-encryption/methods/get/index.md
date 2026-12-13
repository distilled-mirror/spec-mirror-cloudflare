---
title: "Get Origin Post-Quantum Encryption setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Origin Post-Quantum Encryption setting

> **Deprecated.**

Path: API Reference › Origin Post Quantum Encryption

`GET /zones/{zone_id}/cache/origin_post_quantum_encryption`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/origin_post_quantum_encryption`

Instructs Cloudflare to use Post-Quantum (PQ) key agreement algorithms when connecting to your origin. Preferred instructs Cloudflare to opportunistically send a Post-Quantum keyshare in the first message to the origin (for fastest connections when the origin supports and prefers PQ), supported means that PQ algorithms are advertised but only used when requested by the origin, and off means that PQ algorithms are not advertised.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/origin_post_quantum_encryption \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const originPostQuantumEncryption = await client.originPostQuantumEncryption.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(originPostQuantumEncryption.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
origin_post_quantum_encryption = client.origin_post_quantum_encryption.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(origin_post_quantum_encryption.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/origin_post_quantum_encryption"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  originPostQuantumEncryption, err := client.OriginPostQuantumEncryption.Get(context.TODO(), origin_post_quantum_encryption.OriginPostQuantumEncryptionGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", originPostQuantumEncryption.ID)
}

```

## Responses

### 200

Get Origin Post-Quantum Encryption setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "origin_pqe",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": "preferred"
  }
}
```

- `errors` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.result`; object, optional) — Instructs Cloudflare to use Post-Quantum (PQ) key agreement algorithms when connecting to your origin. Preferred instructs Cloudflare to opportunistically send a Post-Quantum keyshare in the first message to the origin (for fastest connections when the origin supports and prefers PQ), supported means that PQ algorithms are advertised but only used when requested by the origin, and off means that PQ algorithms are not advertised.
  - `id` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.result.id`; string, required) — Value of the zone setting.
    - one of `"origin_pqe"` · example: `"origin_pqe"`
  - `value` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.result.value`; string, required) — Value of the Origin Post Quantum Encryption Setting.
    - one of `"preferred"`, `"supported"`, `"off"` · default: `"supported"`
  - `modified_on` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Get Origin Post-Quantum Encryption setting response failure.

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

- `errors` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-get-origin-post-quantum-encryption-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/origin-post-quantum-encryption/methods/get/index.md
