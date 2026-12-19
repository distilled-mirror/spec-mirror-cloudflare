---
title: "Check Post-Quantum TLS support"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check Post-Quantum TLS support

Path: API Reference › Radar › Post Quantum › TLS

`GET /radar/post_quantum/tls/support`

URL: `https://api.cloudflare.com/client/v4/radar/post_quantum/tls/support`

Tests whether a hostname or IP address supports Post-Quantum (PQ) TLS key exchange. Returns information about the negotiated key exchange algorithm, whether it uses PQ cryptography, and any detected TLS implementation bugs (Split ClientHello, HRR failure, etc.).

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `host` (`radar-get-post-quantum-tls-support.query.host`; string, required) — Hostname or IP address to test for Post-Quantum TLS support, optionally with port (defaults to 443).
  - minLength: `1` · example: `"cloudflare.com"`

## Code samples

### cf CLI

```cf
cf radar post-quantum tls support \
    --host <host>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/post_quantum/tls/support \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "host=$HOST"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.postQuantum.tls.support({ host: 'cloudflare.com' });

console.log(response.bugs);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.post_quantum.tls.support(
    host="cloudflare.com",
)
print(response.bugs)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Radar.PostQuantum.TLS.Support(context.TODO(), radar.PostQuantumTLSSupportParams{
    Host: cloudflare.F("cloudflare.com"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Bugs)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "bugs": {
      "hrrFailure": true,
      "splitClientHello": true,
      "unknownKeyshare": true
    },
    "host": "string",
    "kex": 0,
    "kexName": "string",
    "pq": true
  },
  "success": true
}
```

- `result` (`radar-get-post-quantum-tls-support.response.200.result`; object, required)
  - `bugs` (`radar-get-post-quantum-tls-support.response.200.result.bugs`; object, required)
    - `hrrFailure` (`radar-get-post-quantum-tls-support.response.200.result.bugs.hrrFailure`; boolean, required) — Server sends a HelloRetryRequest but fails to complete the handshake after the client sends the second ClientHello. Often caused by non-compliant TLS 1.3 implementations on shared hosting providers.
    - `splitClientHello` (`radar-get-post-quantum-tls-support.response.200.result.bugs.splitClientHello`; boolean, required) — Server rejects fragmented ClientHello caused by large PQ keyshare, but accepts classical (non-PQ) handshakes. Typically caused by middleboxes or firewalls that cannot reassemble split TLS ClientHello messages.
    - `unknownKeyshare` (`radar-get-post-quantum-tls-support.response.200.result.bugs.unknownKeyshare`; boolean, required) — Server cannot handle an unknown key exchange algorithm in the ClientHello keyshare extension. Compliant servers should respond with HelloRetryRequest for a supported algorithm.
  - `host` (`radar-get-post-quantum-tls-support.response.200.result.host`; string, required) — The host that was tested
  - `kex` (`radar-get-post-quantum-tls-support.response.200.result.kex`; number, required) — TLS CurveID of the negotiated key exchange
  - `kexName` (`radar-get-post-quantum-tls-support.response.200.result.kexName`; string, required) — Human-readable name of the key exchange algorithm
  - `pq` (`radar-get-post-quantum-tls-support.response.200.result.pq`; boolean, required) — Whether the negotiated key exchange uses Post-Quantum cryptography (specifically X25519MLKEM768)
- `success` (`radar-get-post-quantum-tls-support.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-post-quantum-tls-support.response.400.errors`; array of object, required)
  - `message` (`radar-get-post-quantum-tls-support.response.400.errors.message`; string, required)
- `result` (`radar-get-post-quantum-tls-support.response.400.result`; object, required)
- `success` (`radar-get-post-quantum-tls-support.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/post-quantum/tls/methods/support/index.md
