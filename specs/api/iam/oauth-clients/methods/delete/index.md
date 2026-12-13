---
title: "Delete OAuth Client"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete OAuth Client

Path: API Reference › IAM › Oauth Clients

`DELETE /accounts/{account_id}/oauth_clients/{oauth_client_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/oauth_clients/{oauth_client_id}`

Delete an OAuth client.

Accepted token permissions (at least one required): `OAuth Client Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`oauth-clients-delete.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `oauth_client_id` (`oauth-clients-delete.path.oauth_client_id`; string, required) — The unique identifier for an OAuth client.
  - example: `"a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4"`

## Code samples

### cf CLI

```cf
cf iam oauth-clients delete <oauth-client-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/oauth_clients/$OAUTH_CLIENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const oauthClient = await client.iam.oauthClients.delete('a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(oauthClient.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
oauth_client = client.iam.oauth_clients.delete(
    oauth_client_id="a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(oauth_client.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/iam"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  oauthClient, err := client.IAM.OAuthClients.Delete(
    context.TODO(),
    "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    iam.OAuthClientDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", oauthClient.ID)
}

```

### Terraform

```terraform
resource "cloudflare_oauth_client" "example_oauth_client" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  client_name = "My OAuth App"
  grant_types = ["authorization_code", "refresh_token"]
  redirect_uris = ["https://example.com/callback"]
  response_types = ["code"]
  scopes = ["account.read"]
  token_endpoint_auth_method = "client_secret_post"
  allowed_cors_origins = ["https://example.com"]
  client_uri = "https://example.com"
  logo_uri = "https://example.com/logo.png"
  optional_scopes = ["account.write"]
  policy_uri = "https://example.com/privacy"
  post_logout_redirect_uris = ["https://example.com/logout"]
  tos_uri = "https://example.com/tos"
}
```

## Responses

### 200

Delete OAuth Client response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`oauth-clients-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`oauth-clients-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-clients-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`oauth-clients-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`oauth-clients-delete.response.200.errors.source`; object, optional)
    - `pointer` (`oauth-clients-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`oauth-clients-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`oauth-clients-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-clients-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`oauth-clients-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`oauth-clients-delete.response.200.messages.source`; object, optional)
    - `pointer` (`oauth-clients-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`oauth-clients-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`oauth-clients-delete.response.200.result`; object, optional, nullable)
  - `id` (`oauth-clients-delete.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete OAuth Client response failure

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

- `errors` (`oauth-clients-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`oauth-clients-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`oauth-clients-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`oauth-clients-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/oauth-clients/methods/delete/index.md
