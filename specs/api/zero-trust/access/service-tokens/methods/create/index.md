---
title: "Create a service token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a service token

Path: API Reference › Zero Trust › Access › Service Tokens

`POST /{account_or_zone}/{account_or_zone_id}/access/service_tokens`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/service_tokens`

Generates a new service token. **Note:** This is the only time you can get the Client Secret. If you lose the Client Secret, you will have to rotate the Client Secret or create a new service token.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-service-tokens-create-a-service-token.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`access-service-tokens-create-a-service-token.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`access-service-tokens-create-a-service-token.name`; string, required) — The name of the service token.
  - example: `"CI/CD token"`
- `client_secret_version` (`access-service-tokens-create-a-service-token.client_secret_version`; number, optional) — A version number identifying the current `client_secret` associated with the service token. Incrementing it triggers a rotation; the previous secret will still be accepted until the time indicated by `previous_client_secret_expires_at`. If the service token was reported as leaked, `previous_client_secret_expires_at` is not required, may not be in the future, and the previous secret is discarded immediately.
  - default: `1`
- `duration` (`access-service-tokens-create-a-service-token.duration`; string, optional) — The duration for how long the service token will be valid. Must be in the format `300ms` or `2h45m`, or the special value `forever` for non-expiring tokens. Valid time units are: ns, us (or µs), ms, s, m, h. The default is 1 year in hours (8760h).
  - default: `"8760h"` · example: `"60m"`
- `enabled` (`access-service-tokens-create-a-service-token.enabled`; boolean, optional) — Whether the service token is enabled. A disabled service token cannot be used to authenticate; both its current and previous `client_secret` stop being accepted, but the token itself is preserved and can be re-enabled. A service token reported as leaked is disabled automatically and cannot be re-enabled until its secret is rotated; attempting to do so returns a 409. Defaults to enabled when omitted on create.
- `previous_client_secret_expires_at` (`access-service-tokens-create-a-service-token.previous_client_secret_expires_at`; string, optional) — The expiration of the previous `client_secret`. This can be modified at any point after a rotation. For example, you may extend it further into the future if you need more time to update services with the new secret; or move it into the past to immediately invalidate the previous token in case of compromise. Rotating a service token that was reported as leaked discards the previous secret entirely, so no grace period can be set.
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `tags` (`access-service-tokens-create-a-service-token.tags`; map of string, optional, nullable) — Tags associated with the service token, as key-value pairs. On update, replaces all existing tags.
  - example: `{"environment":"production"}`

## Example request

```json
{
  "client_secret_version": 1,
  "duration": "60m",
  "enabled": true,
  "name": "CI/CD token",
  "previous_client_secret_expires_at": "2014-01-01T05:20:00.12345Z",
  "tags": {
    "environment": "production"
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access service-tokens create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/service_tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"CI/CD token"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const serviceToken = await client.zeroTrust.access.serviceTokens.create({
  name: 'CI/CD token',
  account_id: 'account_id',
});

console.log(serviceToken.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
service_token = client.zero_trust.access.service_tokens.create(
    name="CI/CD token",
    account_id="account_id",
)
print(service_token.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  serviceToken, err := client.ZeroTrust.Access.ServiceTokens.New(context.TODO(), zero_trust.AccessServiceTokenNewParams{
    Name: cloudflare.F("CI/CD token"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", serviceToken.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_service_token" "example_zero_trust_access_service_token" {
  name = "CI/CD token"
  zone_id = "zone_id"
  client_secret_version = 0
  duration = "60m"
  enabled = true
  previous_client_secret_expires_at = "2014-01-01T05:20:00.12345Z"
  tags = {
    environment = "production"
  }
}

# Import an existing cloudflare_zero_trust_access_service_token:
# terraform import cloudflare_zero_trust_access_service_token.example '<{accounts|zones}/{account_id|zone_id}>/<service_token_id>'
```

## Responses

### 201

Create a service token response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "client_id": "88bf3b6d86161464f6509f7219099e57.access.example.com",
    "client_secret": "bdd31cbc4dec990953e39163fbbb194c93313ca9f0a6e420346af9d326b1d2a5",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "duration": "60m",
    "enabled": true,
    "id": "string",
    "name": "CI/CD token",
    "tags": {
      "environment": "production"
    },
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`access-service-tokens-create-a-service-token.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-service-tokens-create-a-service-token.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-service-tokens-create-a-service-token.response.201.errors.message`; string, required)
  - `documentation_url` (`access-service-tokens-create-a-service-token.response.201.errors.documentation_url`; string, optional)
  - `source` (`access-service-tokens-create-a-service-token.response.201.errors.source`; object, optional)
    - `pointer` (`access-service-tokens-create-a-service-token.response.201.errors.source.pointer`; string, optional)
- `messages` (`access-service-tokens-create-a-service-token.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-service-tokens-create-a-service-token.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-service-tokens-create-a-service-token.response.201.messages.message`; string, required)
  - `documentation_url` (`access-service-tokens-create-a-service-token.response.201.messages.documentation_url`; string, optional)
  - `source` (`access-service-tokens-create-a-service-token.response.201.messages.source`; object, optional)
    - `pointer` (`access-service-tokens-create-a-service-token.response.201.messages.source.pointer`; string, optional)
- `success` (`access-service-tokens-create-a-service-token.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-service-tokens-create-a-service-token.response.201.result`; object, optional)
  - `client_id` (`access-service-tokens-create-a-service-token.response.201.result.client_id`; string, optional) — The Client ID for the service token. Access will check for this value in the `CF-Access-Client-ID` request header.
    - example: `"88bf3b6d86161464f6509f7219099e57.access.example.com"`
  - `client_secret` (`access-service-tokens-create-a-service-token.response.201.result.client_secret`; string, optional) — The Client Secret for the service token. Access will check for this value in the `CF-Access-Client-Secret` request header.
    - example: `"bdd31cbc4dec990953e39163fbbb194c93313ca9f0a6e420346af9d326b1d2a5"`
  - `created_at` (`access-service-tokens-create-a-service-token.response.201.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `duration` (`access-service-tokens-create-a-service-token.response.201.result.duration`; string, optional) — The duration for how long the service token will be valid. Must be in the format `300ms` or `2h45m`, or the special value `forever` for non-expiring tokens. Valid time units are: ns, us (or µs), ms, s, m, h. The default is 1 year in hours (8760h).
    - default: `"8760h"` · example: `"60m"`
  - `enabled` (`access-service-tokens-create-a-service-token.response.201.result.enabled`; boolean, optional) — Whether the service token is enabled. A disabled service token cannot be used to authenticate; both its current and previous `client_secret` stop being accepted, but the token itself is preserved and can be re-enabled. A service token reported as leaked is disabled automatically and cannot be re-enabled until its secret is rotated; attempting to do so returns a 409. Defaults to enabled when omitted on create.
  - `id` (`access-service-tokens-create-a-service-token.response.201.result.id`; string, optional) — The ID of the service token.
  - `name` (`access-service-tokens-create-a-service-token.response.201.result.name`; string, optional) — The name of the service token.
    - example: `"CI/CD token"`
  - `tags` (`access-service-tokens-create-a-service-token.response.201.result.tags`; map of string, optional, nullable) — Tags associated with the service token, as key-value pairs. On update, replaces all existing tags.
    - example: `{"environment":"production"}`
  - `updated_at` (`access-service-tokens-create-a-service-token.response.201.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Create a service token response failure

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

- `errors` (`access-service-tokens-create-a-service-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-service-tokens-create-a-service-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-service-tokens-create-a-service-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-service-tokens-create-a-service-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/service-tokens/methods/create/index.md
