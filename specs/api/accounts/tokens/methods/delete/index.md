---
title: "Delete Token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Token

Path: API Reference › Accounts › Tokens

`DELETE /accounts/{account_id}/tokens/{token_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tokens/{token_id}`

Destroy an Account Owned API token.

Accepted token permissions (at least one required): `Account API Tokens Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-api-tokens-delete-token.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `token_id` (`account-api-tokens-delete-token.path.token_id`; string, required) — Token identifier tag.
  - maxLength: `32` · example: `"ed17574386854bf78a67040be0a770b0"`

## Code samples

### cf CLI

```cf
cf accounts tokens delete <token-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tokens/$TOKEN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const token = await client.accounts.tokens.delete('ed17574386854bf78a67040be0a770b0', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(token.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token = client.accounts.tokens.delete(
    token_id="ed17574386854bf78a67040be0a770b0",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(token.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  token, err := client.Accounts.Tokens.Delete(
    context.TODO(),
    "ed17574386854bf78a67040be0a770b0",
    accounts.TokenDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", token.ID)
}

```

### Terraform

```terraform
resource "cloudflare_account_token" "example_account_token" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "readonly token"
  policies = [{
    effect = "allow"
    permission_groups = [{
      id = "c8fed203ed3043cba015a93ad1616f1f"
    }, {
      id = "82e64a83756745bbbb1c9c2701bf816b"
    }]
    resources = jsonencode({
      "com.cloudflare.api.account.zone.22b1de5f1c0e4b3ea97bb1e963b06a43" = "*"
    })
  }]
  condition = {
    request_ip = {
      in = ["123.123.123.0/24", "2606:4700::/32"]
      not_in = ["123.123.123.100/24", "2606:4700:4700::/48"]
    }
  }
  expires_on = "2020-01-01T00:00:00Z"
  not_before = "2018-07-01T05:20:00Z"
}

# Import an existing cloudflare_account_token:
# terraform import cloudflare_account_token.example '<account_id>/<token_id>'
```

## Responses

### 200

Delete Token response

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

- `errors` (`account-api-tokens-delete-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-api-tokens-delete-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-api-tokens-delete-token.response.200.errors.message`; string, required)
  - `documentation_url` (`account-api-tokens-delete-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-api-tokens-delete-token.response.200.errors.source`; object, optional)
    - `pointer` (`account-api-tokens-delete-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-api-tokens-delete-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-api-tokens-delete-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-api-tokens-delete-token.response.200.messages.message`; string, required)
  - `documentation_url` (`account-api-tokens-delete-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-api-tokens-delete-token.response.200.messages.source`; object, optional)
    - `pointer` (`account-api-tokens-delete-token.response.200.messages.source.pointer`; string, optional)
- `success` (`account-api-tokens-delete-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-api-tokens-delete-token.response.200.result`; object, optional, nullable)
  - `id` (`account-api-tokens-delete-token.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete Token response failure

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

- `errors` (`account-api-tokens-delete-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-api-tokens-delete-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-api-tokens-delete-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-api-tokens-delete-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/tokens/methods/delete/index.md
