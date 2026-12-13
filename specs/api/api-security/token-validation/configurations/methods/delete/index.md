---
title: "Delete a token validation configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a token validation configuration

Path: API Reference › API Security › Token Validation › Configurations

`DELETE /zones/{zone_id}/token_validation/config/{config_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/config/{config_id}`

Deletes a JWT validation configuration from the zone.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-config-delete.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `config_id` (`token-validation-config-delete.path.config_id`; string, required) — Token Configuration ID
  - maxLength: `36` · minLength: `36` · example: `"4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7"`

## Code samples

### cf CLI

```cf
cf api-security token-validation configurations delete <config-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/config/$CONFIG_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const configuration = await client.tokenValidation.configuration.delete(
  '4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(configuration.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
configuration = client.token_validation.configuration.delete(
    config_id="4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(configuration.id)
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
  configuration, err := client.TokenValidation.Configuration.Delete(
    context.TODO(),
    "4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7",
    token_validation.ConfigurationDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", configuration.ID)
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
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`token-validation-config-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-config-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-config-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-config-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-config-delete.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-config-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-config-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-config-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-config-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-config-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-config-delete.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-config-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-config-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-config-delete.response.200.result`; object, required)
  - `id` (`token-validation-config-delete.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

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

- `errors` (`token-validation-config-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-config-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-config-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-config-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/configurations/methods/delete/index.md
