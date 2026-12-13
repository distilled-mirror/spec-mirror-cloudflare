---
title: "Create a token validation configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a token validation configuration

Path: API Reference › API Security › Token Validation › Configurations

`POST /zones/{zone_id}/token_validation/config`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/config`

Creates a JWT validation configuration for the zone.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-config-create.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

- `credentials` (`token-validation-config-create.credentials`; object, required) — Request payload for create and PUT credentials operations. Provided keys define the complete stored key set. Key identities (`{alg,kid}`) must be unique.
  - `keys` (`token-validation-config-create.credentials.keys`; array of api-shield\_credentials-JWT-Key-request, required)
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
      - `api-shield_credentials-JWT-Key-oct-request`
        - `alg` (`api-shield_credentials-JWT-Key-oct-request.alg`; string, required) — Algorithm
          - one of `"HS256"`, `"HS384"`, `"HS512"`
        - `k` (`api-shield_credentials-JWT-Key-oct-request.k`; string, required) — Symmetric key material. Required for create and PUT update requests.
        - `kty` (`api-shield_credentials-JWT-Key-oct-request.kty`; string, required) — Key Type
          - one of `"oct"`
- `description` (`token-validation-config-create.description`; string, required)
  - maxLength: `500` · example: `"Long description for Token Validation Configuration"`
- `title` (`token-validation-config-create.title`; string, required)
  - maxLength: `50` · example: `"Example Token Validation Configuration"`
- `token_sources` (`token-validation-config-create.token_sources`; api-shield\_token\_sources (array), required)
  - example: `["http.request.headers[\"x-auth\"][0]","http.request.cookies[\"Authorization\"][0]"]`
  - any of the following: `api-shield_header`, `api-shield_cookie`
- `token_type` (`token-validation-config-create.token_type`; string, required)
  - one of `"JWT"` · example: `"JWT"`

## Example request

```json
{
  "credentials": {
    "keys": [
      {
        "kid": "string",
        "alg": "RS256",
        "e": "string",
        "kty": "RSA",
        "n": "string"
      }
    ]
  },
  "description": "Long description for Token Validation Configuration",
  "title": "Example Token Validation Configuration",
  "token_sources": [
    "http.request.headers[\"x-auth\"][0]",
    "http.request.cookies[\"Authorization\"][0]"
  ],
  "token_type": "JWT"
}
```

## Code samples

### cf CLI

```cf
cf api-security token-validation configurations create \
    --credentials-keys <credentials-keys> \
    --description <description> \
    --title <title> \
    --token-type <token-type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"credentials":{"keys":[{"kid":"<kid>","alg":"RS256","e":"<e>","kty":"RSA","n":"<n>"}]},"description":"Long description for Token Validation Configuration","title":"Example Token Validation Configuration","token_sources":["http.request.headers[\"x-auth\"][0]","http.request.cookies[\"Authorization\"][0]"],"token_type":"JWT"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tokenConfig = await client.tokenValidation.configuration.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  credentials: {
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
  description: 'Long description for Token Validation Configuration',
  title: 'Example Token Validation Configuration',
  token_sources: ['http.request.headers["x-auth"][0]', 'http.request.cookies["Authorization"][0]'],
  token_type: 'JWT',
});

console.log(tokenConfig.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token_config = client.token_validation.configuration.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    credentials={
        "keys": [{
            "alg": "RS256",
            "e": "e",
            "kid": "kid",
            "kty": "RSA",
            "n": "n",
        }]
    },
    description="Long description for Token Validation Configuration",
    title="Example Token Validation Configuration",
    token_sources=["http.request.headers[\"x-auth\"][0]", "http.request.cookies[\"Authorization\"][0]"],
    token_type="JWT",
)
print(token_config.id)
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
  tokenConfig, err := client.TokenValidation.Configuration.New(context.TODO(), token_validation.ConfigurationNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Credentials: cloudflare.F(token_validation.ConfigurationNewParamsCredentials{
      Keys: cloudflare.F([]token_validation.ConfigurationNewParamsCredentialsKeyUnion{token_validation.ConfigurationNewParamsCredentialsKeysAPIShieldCredentialsJWTKeyRSA{
        Alg: cloudflare.F(token_validation.ConfigurationNewParamsCredentialsKeysAPIShieldCredentialsJWTKeyRSAAlgRs256),
        E: cloudflare.F("e"),
        Kid: cloudflare.F("kid"),
        Kty: cloudflare.F(token_validation.ConfigurationNewParamsCredentialsKeysAPIShieldCredentialsJWTKeyRSAKtyRSA),
        N: cloudflare.F("n"),
      }}),
    }),
    Description: cloudflare.F("Long description for Token Validation Configuration"),
    Title: cloudflare.F("Example Token Validation Configuration"),
    TokenSources: cloudflare.F([]string{`http.request.headers["x-auth"][0]`, `http.request.cookies["Authorization"][0]`}),
    TokenType: cloudflare.F(token_validation.ConfigurationNewParamsTokenTypeJWT),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tokenConfig.ID)
}

```

### Terraform

```terraform
resource "cloudflare_token_validation_config" "example_token_validation_config" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  credentials = {
    keys = [{
      alg = "RS256"
      e = "e"
      kid = "kid"
      kty = "RSA"
      n = "n"
    }]
  }
  description = "Long description for Token Validation Configuration"
  title = "Example Token Validation Configuration"
  token_sources = ["http.request.headers[\"x-auth\"][0]", "http.request.cookies[\"Authorization\"][0]"]
  token_type = "JWT"
}

# Import an existing cloudflare_token_validation_config:
# terraform import cloudflare_token_validation_config.example '<zone_id>/<config_id>'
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
    "created_at": "string",
    "credentials": {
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
    },
    "description": "Long description for Token Validation Configuration",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "last_updated": "string",
    "title": "Example Token Validation Configuration",
    "token_sources": [
      "http.request.headers[\"x-auth\"][0]",
      "http.request.cookies[\"Authorization\"][0]"
    ],
    "token_type": "JWT"
  }
}
```

- `errors` (`token-validation-config-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-config-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-config-create.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-config-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-config-create.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-config-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-config-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-config-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-config-create.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-config-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-config-create.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-config-create.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-config-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-config-create.response.200.result`; object, required)
  - `created_at` (`token-validation-config-create.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `credentials` (`token-validation-config-create.response.200.result.credentials`; object, required)
    - `keys` (`token-validation-config-create.response.200.result.credentials.keys`; array of api-shield\_credentials-JWT-Key-response, required)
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
  - `description` (`token-validation-config-create.response.200.result.description`; string, required)
    - maxLength: `500` · example: `"Long description for Token Validation Configuration"`
  - `id` (`token-validation-config-create.response.200.result.id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_updated` (`token-validation-config-create.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `title` (`token-validation-config-create.response.200.result.title`; string, required)
    - maxLength: `50` · example: `"Example Token Validation Configuration"`
  - `token_sources` (`token-validation-config-create.response.200.result.token_sources`; api-shield\_token\_sources (array), required)
    - example: `["http.request.headers[\"x-auth\"][0]","http.request.cookies[\"Authorization\"][0]"]`
    - any of the following: `api-shield_header`, `api-shield_cookie`
  - `token_type` (`token-validation-config-create.response.200.result.token_type`; string, required)
    - one of `"JWT"` · example: `"JWT"`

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

- `errors` (`token-validation-config-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-config-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-config-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-config-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/configurations/methods/create/index.md
