---
title: "Delete Rotated OAuth Client Secret"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Rotated OAuth Client Secret

Path: API Reference › IAM › Oauth Clients

`DELETE /accounts/{account_id}/oauth_clients/{oauth_client_id}/rotate_secret`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/oauth_clients/{oauth_client_id}/rotate_secret`

Removes the old client secret after a rotation, keeping only the new one. Use this after you have updated your client configuration to use the new secret. The `has_rotated_secret` field on the client indicates whether there is an old secret to delete.

Accepted token permissions (at least one required): `OAuth Client Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`oauth-clients-delete-rotated-secret.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `oauth_client_id` (`oauth-clients-delete-rotated-secret.path.oauth_client_id`; string, required) — The unique identifier for an OAuth client.
  - example: `"a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4"`

## Code samples

### cf CLI

```cf
cf iam oauth-clients delete-rotated-secret <oauth-client-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/oauth_clients/$OAUTH_CLIENT_ID/rotate_secret \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.iam.oauthClients.deleteRotatedSecret(
  'a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.iam.oauth_clients.delete_rotated_secret(
    oauth_client_id="a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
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
  response, err := client.IAM.OAuthClients.DeleteRotatedSecret(
    context.TODO(),
    "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    iam.OAuthClientDeleteRotatedSecretParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Delete Rotated OAuth Client Secret response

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

- `errors` (`oauth-clients-delete-rotated-secret.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`oauth-clients-delete-rotated-secret.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-clients-delete-rotated-secret.response.200.errors.message`; string, required)
  - `documentation_url` (`oauth-clients-delete-rotated-secret.response.200.errors.documentation_url`; string, optional)
  - `source` (`oauth-clients-delete-rotated-secret.response.200.errors.source`; object, optional)
    - `pointer` (`oauth-clients-delete-rotated-secret.response.200.errors.source.pointer`; string, optional)
- `messages` (`oauth-clients-delete-rotated-secret.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`oauth-clients-delete-rotated-secret.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-clients-delete-rotated-secret.response.200.messages.message`; string, required)
  - `documentation_url` (`oauth-clients-delete-rotated-secret.response.200.messages.documentation_url`; string, optional)
  - `source` (`oauth-clients-delete-rotated-secret.response.200.messages.source`; object, optional)
    - `pointer` (`oauth-clients-delete-rotated-secret.response.200.messages.source.pointer`; string, optional)
- `success` (`oauth-clients-delete-rotated-secret.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`oauth-clients-delete-rotated-secret.response.200.result`; object, optional, nullable)
  - `id` (`oauth-clients-delete-rotated-secret.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete Rotated OAuth Client Secret response failure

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

- `errors` (`oauth-clients-delete-rotated-secret.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`oauth-clients-delete-rotated-secret.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`oauth-clients-delete-rotated-secret.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`oauth-clients-delete-rotated-secret.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/oauth-clients/methods/delete-rotated-secret/index.md
