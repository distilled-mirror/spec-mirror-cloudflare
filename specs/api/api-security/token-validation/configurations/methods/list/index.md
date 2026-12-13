---
title: "List token validation configurations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List token validation configurations

Path: API Reference › API Security › Token Validation › Configurations

`GET /zones/{zone_id}/token_validation/config`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/config`

Lists the JWT validation configurations defined for the zone.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-config-list.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `page` (`token-validation-config-list.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`token-validation-config-list.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`

## Code samples

### cf CLI

```cf
cf api-security token-validation configurations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tokenConfig of client.tokenValidation.configuration.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(tokenConfig.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.token_validation.configuration.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.TokenValidation.Configuration.List(context.TODO(), token_validation.ConfigurationListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_token_validation_configs" "example_token_validation_configs" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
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
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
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
  ]
}
```

- `errors` (`token-validation-config-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-config-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-config-list.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-config-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-config-list.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-config-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-config-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-config-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-config-list.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-config-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-config-list.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-config-list.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-config-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-config-list.response.200.result`; array of object, required)
  - `created_at` (`token-validation-config-list.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `credentials` (`token-validation-config-list.response.200.result.credentials`; object, required)
    - `keys` (`token-validation-config-list.response.200.result.credentials.keys`; array of api-shield\_credentials-JWT-Key-response, required)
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
  - `description` (`token-validation-config-list.response.200.result.description`; string, required)
    - maxLength: `500` · example: `"Long description for Token Validation Configuration"`
  - `id` (`token-validation-config-list.response.200.result.id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_updated` (`token-validation-config-list.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `title` (`token-validation-config-list.response.200.result.title`; string, required)
    - maxLength: `50` · example: `"Example Token Validation Configuration"`
  - `token_sources` (`token-validation-config-list.response.200.result.token_sources`; api-shield\_token\_sources (array), required)
    - example: `["http.request.headers[\"x-auth\"][0]","http.request.cookies[\"Authorization\"][0]"]`
    - any of the following: `api-shield_header`, `api-shield_cookie`
  - `token_type` (`token-validation-config-list.response.200.result.token_type`; string, required)
    - one of `"JWT"` · example: `"JWT"`
- `result_info` (`token-validation-config-list.response.200.result_info`; object, optional)
  - `count` (`token-validation-config-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`token-validation-config-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`token-validation-config-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`token-validation-config-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`token-validation-config-list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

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

- `errors` (`token-validation-config-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-config-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-config-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-config-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/configurations/methods/list/index.md
