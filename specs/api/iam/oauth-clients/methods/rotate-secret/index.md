---
title: "Rotate OAuth Client Secret"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Rotate OAuth Client Secret

Path: API Reference › IAM › Oauth Clients

`POST /accounts/{account_id}/oauth_clients/{oauth_client_id}/rotate_secret`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/oauth_clients/{oauth_client_id}/rotate_secret`

Creates a second client secret so you can update your client configuration before deleting the old one. The `has_rotated_secret` field on the client will be set to `true`.

Accepted token permissions (at least one required): `OAuth Client Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`oauth-clients-rotate-secret.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `oauth_client_id` (`oauth-clients-rotate-secret.path.oauth_client_id`; string, required) — The unique identifier for an OAuth client.
  - example: `"a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4"`

## Code samples

### cf CLI

```cf
cf iam oauth-clients rotate-secret <oauth-client-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/oauth_clients/$OAUTH_CLIENT_ID/rotate_secret \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.iam.oauthClients.rotateSecret('a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.client_secret);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.iam.oauth_clients.rotate_secret(
    oauth_client_id="a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.client_secret)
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
  response, err := client.IAM.OAuthClients.RotateSecret(
    context.TODO(),
    "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    iam.OAuthClientRotateSecretParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ClientSecret)
}

```

## Responses

### 200

Rotate OAuth Client Secret response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "client_secret": "cf-oauth-secret-new-example"
  }
}
```

- `errors` (`oauth-clients-rotate-secret.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`oauth-clients-rotate-secret.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-clients-rotate-secret.response.200.errors.message`; string, required)
  - `documentation_url` (`oauth-clients-rotate-secret.response.200.errors.documentation_url`; string, optional)
  - `source` (`oauth-clients-rotate-secret.response.200.errors.source`; object, optional)
    - `pointer` (`oauth-clients-rotate-secret.response.200.errors.source.pointer`; string, optional)
- `messages` (`oauth-clients-rotate-secret.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`oauth-clients-rotate-secret.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-clients-rotate-secret.response.200.messages.message`; string, required)
  - `documentation_url` (`oauth-clients-rotate-secret.response.200.messages.documentation_url`; string, optional)
  - `source` (`oauth-clients-rotate-secret.response.200.messages.source`; object, optional)
    - `pointer` (`oauth-clients-rotate-secret.response.200.messages.source.pointer`; string, optional)
- `success` (`oauth-clients-rotate-secret.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`oauth-clients-rotate-secret.response.200.result`; object, optional)
  - `client_secret` (`oauth-clients-rotate-secret.response.200.result.client_secret`; string, optional) — The new client secret.
    - example: `"cf-oauth-secret-new-example"`

### 4XX

Rotate OAuth Client Secret response failure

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

- `errors` (`oauth-clients-rotate-secret.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`oauth-clients-rotate-secret.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`oauth-clients-rotate-secret.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`oauth-clients-rotate-secret.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/oauth-clients/methods/rotate-secret/index.md
