---
title: "Edit token validation credentials"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit token validation credentials

Path: API Reference › API Security › Token Validation › Configurations › Credentials

`PATCH /zones/{zone_id}/token_validation/config/{config_id}/credentials`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/config/{config_id}/credentials`

Updates the configuration's complete key set while allowing omitted fields on existing keys to retain stored values. Omitted key identities are removed.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-config-credentials-edit.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `config_id` (`token-validation-config-credentials-edit.path.config_id`; string, required) — Token Configuration ID
  - maxLength: `36` · minLength: `36` · example: `"4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7"`

## Request body

_Required._

- `keys` (`token-validation-config-credentials-edit.keys`; array of api-shield\_credentials-JWT-Key-patch-request, required)
  - every option has:
    - `kid` (`<option>.kid`; string, required) — Key ID
  - one of the following, each adding:
    - `api-shield_credentials-JWT-Key-RSA`
      - `alg` (`api-shield_credentials-JWT-Key-RSA.alg`; string, required) — Algorithm
        - one of `"RS256"`, `"RS384"`, `"RS512"`, `"PS256"`, `"PS384"`, `"PS512"`
      - `e` (`api-shield_credentials-JWT-Key-RSA.e`; string, required) — RSA exponent
      - `kty` (`api-shield_credentials-JWT-Key-RSA.kty`; string, required) — Key Type
        - one of `"RSA"`
      - `n` (`api-shield_credentials-JWT-Key-RSA.n`; string, required) — RSA modulus
    - `api-shield_credentials-JWT-Key-EC-ES256`
      - `kty` (`api-shield_credentials-JWT-Key-EC-ES256.kty`; string, required) — Key Type
        - one of `"EC"`
      - `x` (`api-shield_credentials-JWT-Key-EC-ES256.x`; string, required) — X EC coordinate
      - `y` (`api-shield_credentials-JWT-Key-EC-ES256.y`; string, required) — Y EC coordinate
      - `alg` (`api-shield_credentials-JWT-Key-EC-ES256.alg`; string, required) — Algorithm
        - one of `"ES256"`
      - `crv` (`api-shield_credentials-JWT-Key-EC-ES256.crv`; string, required) — Curve
        - one of `"P-256"`
    - `api-shield_credentials-JWT-Key-EC-ES384`
      - `kty` (`api-shield_credentials-JWT-Key-EC-ES384.kty`; string, required) — Key Type
        - one of `"EC"`
      - `x` (`api-shield_credentials-JWT-Key-EC-ES384.x`; string, required) — X EC coordinate
      - `y` (`api-shield_credentials-JWT-Key-EC-ES384.y`; string, required) — Y EC coordinate
      - `alg` (`api-shield_credentials-JWT-Key-EC-ES384.alg`; string, required) — Algorithm
        - one of `"ES384"`
      - `crv` (`api-shield_credentials-JWT-Key-EC-ES384.crv`; string, required) — Curve
        - one of `"P-384"`
    - `api-shield_credentials-JWT-Key-oct-patch-request`
      - `alg` (`api-shield_credentials-JWT-Key-oct-patch-request.alg`; string, required) — Algorithm
        - one of `"HS256"`, `"HS384"`, `"HS512"`
      - `kty` (`api-shield_credentials-JWT-Key-oct-patch-request.kty`; string, required) — Key Type
        - one of `"oct"`
      - `k` (`api-shield_credentials-JWT-Key-oct-patch-request.k`; string, optional) — Symmetric key material. Optional for PATCH: omit to preserve existing secret for matching `{alg,kid}`; send a string to rotate. `k: null` is invalid.

## Example request

```json
{
  "keys": [
    {
      "kid": "string",
      "alg": "RS256",
      "e": "string",
      "kty": "RSA",
      "n": "string"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf api-security token-validation configurations credentials edit <config-id> \
    --keys <keys>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/config/$CONFIG_ID/credentials \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"keys":[{"kid":"<kid>","alg":"RS256","e":"<e>","kty":"RSA","n":"<n>"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.tokenValidation.configuration.credentials.edit(
  '4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7',
  {
    zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
    keys: [
      {
        alg: 'RS256',
        e: 'e',
        kid: 'kid',
        kty: 'RSA',
        n: 'n',
      },
    ],
  },
);

console.log(response.keys);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.token_validation.configuration.credentials.edit(
    config_id="4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    keys=[{
        "alg": "RS256",
        "e": "e",
        "kid": "kid",
        "kty": "RSA",
        "n": "n",
    }],
)
print(response.keys)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/token_validation"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.TokenValidation.Configuration.Credentials.Edit(
    context.TODO(),
    "4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7",
    token_validation.ConfigurationCredentialEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Keys: cloudflare.F([]token_validation.ConfigurationCredentialEditParamsKeyUnion{token_validation.ConfigurationCredentialEditParamsKeysAPIShieldCredentialsJWTKeyRSA{
        Alg: cloudflare.F(token_validation.ConfigurationCredentialEditParamsKeysAPIShieldCredentialsJWTKeyRSAAlgRs256),
        E: cloudflare.F("e"),
        Kid: cloudflare.F("kid"),
        Kty: cloudflare.F(token_validation.ConfigurationCredentialEditParamsKeysAPIShieldCredentialsJWTKeyRSAKtyRSA),
        N: cloudflare.F("n"),
      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Keys)
}

```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "keys": [
      {
        "alg": "ES256",
        "crv": "P-256",
        "kid": "38013f13-c266-4eec-a72a-92ec92779f21",
        "kty": "EC",
        "x": "KN53JRwN3wCjm2o39bvZUX2VdrsHzS8pxOAGjm8m7EQ",
        "y": "lnkkzIxaveggz-HFhcMWW15nxvOj0Z_uQsXbpK0GFcY"
      }
    ]
  }
}
```

- `errors` (`token-validation-config-credentials-edit.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-config-credentials-edit.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-config-credentials-edit.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-config-credentials-edit.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-config-credentials-edit.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-config-credentials-edit.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-config-credentials-edit.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-config-credentials-edit.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-config-credentials-edit.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-config-credentials-edit.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-config-credentials-edit.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-config-credentials-edit.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-config-credentials-edit.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-config-credentials-edit.response.200.result`; object, required)
  - `keys` (`token-validation-config-credentials-edit.response.200.result.keys`; array of api-shield\_credentials-JWT-Key-response, required)
    - every option has:
      - `kid` (`<option>.kid`; string, required) — Key ID
    - one of the following, each adding:
      - `api-shield_credentials-JWT-Key-RSA`
        - `alg` (`api-shield_credentials-JWT-Key-RSA.alg`; string, required) — Algorithm
          - one of `"RS256"`, `"RS384"`, `"RS512"`, `"PS256"`, `"PS384"`, `"PS512"`
        - `e` (`api-shield_credentials-JWT-Key-RSA.e`; string, required) — RSA exponent
        - `kty` (`api-shield_credentials-JWT-Key-RSA.kty`; string, required) — Key Type
          - one of `"RSA"`
        - `n` (`api-shield_credentials-JWT-Key-RSA.n`; string, required) — RSA modulus
      - `api-shield_credentials-JWT-Key-EC-ES256`
        - `kty` (`api-shield_credentials-JWT-Key-EC-ES256.kty`; string, required) — Key Type
          - one of `"EC"`
        - `x` (`api-shield_credentials-JWT-Key-EC-ES256.x`; string, required) — X EC coordinate
        - `y` (`api-shield_credentials-JWT-Key-EC-ES256.y`; string, required) — Y EC coordinate
        - `alg` (`api-shield_credentials-JWT-Key-EC-ES256.alg`; string, required) — Algorithm
          - one of `"ES256"`
        - `crv` (`api-shield_credentials-JWT-Key-EC-ES256.crv`; string, required) — Curve
          - one of `"P-256"`
      - `api-shield_credentials-JWT-Key-EC-ES384`
        - `kty` (`api-shield_credentials-JWT-Key-EC-ES384.kty`; string, required) — Key Type
          - one of `"EC"`
        - `x` (`api-shield_credentials-JWT-Key-EC-ES384.x`; string, required) — X EC coordinate
        - `y` (`api-shield_credentials-JWT-Key-EC-ES384.y`; string, required) — Y EC coordinate
        - `alg` (`api-shield_credentials-JWT-Key-EC-ES384.alg`; string, required) — Algorithm
          - one of `"ES384"`
        - `crv` (`api-shield_credentials-JWT-Key-EC-ES384.crv`; string, required) — Curve
          - one of `"P-384"`
      - `api-shield_credentials-JWT-Key-oct-response`
        - `alg` (`api-shield_credentials-JWT-Key-oct-response.alg`; string, required) — Algorithm
          - one of `"HS256"`, `"HS384"`, `"HS512"`
        - `kty` (`api-shield_credentials-JWT-Key-oct-response.kty`; string, required) — Key Type
          - one of `"oct"`

### 4XX

Failure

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

- `errors` (`token-validation-config-credentials-edit.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-config-credentials-edit.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-config-credentials-edit.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-config-credentials-edit.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/configurations/credentials/methods/edit/index.md
