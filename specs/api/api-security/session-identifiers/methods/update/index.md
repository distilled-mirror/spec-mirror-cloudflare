---
title: "Update session identifier settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update session identifier settings

Path: API Reference › API Security › Session Identifiers

`PUT /zones/{zone_id}/api_gateway/configuration`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/configuration`

Replaces the zone's authentication identifier characteristics used to identify distinct API sessions.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`api-shield-settings-set-configuration-properties.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `normalize` (`api-shield-settings-set-configuration-properties.query.normalize`; boolean, optional) — Ensures that the configuration is written or retrieved in normalized fashion

## Request body

_Required._

- `auth_id_characteristics` (`api-shield-settings-set-configuration-properties.auth_id_characteristics`; api-shield\_auth\_id\_characteristics (array), required)
  - any of the following:
    - `api-shield_auth_id_characteristic`
      - `name` (`api-shield_auth_id_characteristic.name`; string, required) — The name of the characteristic field, i.e., the header or cookie name.
        - maxLength: `128` · example: `"authorization"`
      - `type` (`api-shield_auth_id_characteristic.type`; string, required) — The type of characteristic.
        - one of `"header"`, `"cookie"` · example: `"header"`
    - `api-shield_auth_id_characteristic_jwt_claim`
      - `name` (`api-shield_auth_id_characteristic_jwt_claim.name`; string, required) — Claim location expressed as `$(token_config_id):$(json_path)`, where `token_config_id` is the ID of the token configuration used in validating the JWT, and `json_path` is a RFC 9535 JSONPath (https://goessner.net/articles/JsonPath/, https://www.rfc-editor.org/rfc/rfc9535.html). The JSONPath expression may be in dot or bracket notation, may only specify literal keys or array indexes, and must return a singleton value, which will be interpreted as a string.
        - maxLength: `128` · pattern: `^(?<token_config_id>[a-z0-9\-]{32,36}):\$(?<json_path>.*?)$` · example: `"e0de1a3a-8c2c-4f90-98d8-cbdf0a3f2cb5:$.foo.bar[0].baz"`
      - `type` (`api-shield_auth_id_characteristic_jwt_claim.type`; string, required) — The type of characteristic.
        - one of `"jwt"` · example: `"jwt"`

## Example request

```json
{
  "auth_id_characteristics": [
    {
      "name": "authorization",
      "type": "header"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf api-security session-identifiers update \
    --auth-id-characteristics <auth-id-characteristics>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/configuration \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auth_id_characteristics":[{"name":"authorization","type":"header"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const configuration = await client.apiGateway.configurations.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  auth_id_characteristics: [{ name: 'authorization', type: 'header' }],
});

console.log(configuration.auth_id_characteristics);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
configuration = client.api_gateway.configurations.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    auth_id_characteristics=[{
        "name": "authorization",
        "type": "header",
    }],
)
print(configuration.auth_id_characteristics)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/api_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  configuration, err := client.APIGateway.Configurations.Update(context.TODO(), api_gateway.ConfigurationUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Configuration: api_gateway.ConfigurationParam{
      AuthIDCharacteristics: cloudflare.F([]api_gateway.ConfigurationAuthIDCharacteristicsUnionParam{api_gateway.ConfigurationAuthIDCharacteristicsAPIShieldAuthIDCharacteristicParam{
        Name: cloudflare.F("authorization"),
        Type: cloudflare.F(api_gateway.ConfigurationAuthIDCharacteristicsAPIShieldAuthIDCharacteristicTypeHeader),
      }}),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", configuration.AuthIDCharacteristics)
}

```

### Terraform

```terraform
resource "cloudflare_api_shield" "example_api_shield" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  auth_id_characteristics = [{
    name = "authorization"
    type = "header"
  }]
}

# Import an existing cloudflare_api_shield:
# terraform import cloudflare_api_shield.example '<zone_id>'
```

## Responses

### 200

Set configuration properties response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "auth_id_characteristics": [
      {
        "name": "authorization",
        "type": "header"
      }
    ]
  }
}
```

- `errors` (`api-shield-settings-set-configuration-properties.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-settings-set-configuration-properties.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-settings-set-configuration-properties.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-settings-set-configuration-properties.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-settings-set-configuration-properties.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-settings-set-configuration-properties.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-settings-set-configuration-properties.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-settings-set-configuration-properties.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-settings-set-configuration-properties.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-settings-set-configuration-properties.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-settings-set-configuration-properties.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-settings-set-configuration-properties.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-settings-set-configuration-properties.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-settings-set-configuration-properties.response.200.result`; object, required)
  - `auth_id_characteristics` (`api-shield-settings-set-configuration-properties.response.200.result.auth_id_characteristics`; api-shield\_auth\_id\_characteristics (array), required)
    - any of the following:
      - `api-shield_auth_id_characteristic`
        - `name` (`api-shield_auth_id_characteristic.name`; string, required) — The name of the characteristic field, i.e., the header or cookie name.
          - maxLength: `128` · example: `"authorization"`
        - `type` (`api-shield_auth_id_characteristic.type`; string, required) — The type of characteristic.
          - one of `"header"`, `"cookie"` · example: `"header"`
      - `api-shield_auth_id_characteristic_jwt_claim`
        - `name` (`api-shield_auth_id_characteristic_jwt_claim.name`; string, required) — Claim location expressed as `$(token_config_id):$(json_path)`, where `token_config_id` is the ID of the token configuration used in validating the JWT, and `json_path` is a RFC 9535 JSONPath (https://goessner.net/articles/JsonPath/, https://www.rfc-editor.org/rfc/rfc9535.html). The JSONPath expression may be in dot or bracket notation, may only specify literal keys or array indexes, and must return a singleton value, which will be interpreted as a string.
          - maxLength: `128` · pattern: `^(?<token_config_id>[a-z0-9\-]{32,36}):\$(?<json_path>.*?)$` · example: `"e0de1a3a-8c2c-4f90-98d8-cbdf0a3f2cb5:$.foo.bar[0].baz"`
        - `type` (`api-shield_auth_id_characteristic_jwt_claim.type`; string, required) — The type of characteristic.
          - one of `"jwt"` · example: `"jwt"`

### 4XX

Retrieve information about specific configuration properties response failure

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

- `errors` (`api-shield-settings-set-configuration-properties.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-settings-set-configuration-properties.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-settings-set-configuration-properties.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-settings-set-configuration-properties.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/session-identifiers/methods/update/index.md
