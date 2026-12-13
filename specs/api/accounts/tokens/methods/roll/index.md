---
title: "Roll Token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Roll Token

Path: API Reference › Accounts › Tokens

`PUT /accounts/{account_id}/tokens/{token_id}/value`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tokens/{token_id}/value`

Roll the Account Owned API token secret.

Accepted token permissions (at least one required): `Account API Tokens Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-api-tokens-roll-token.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `token_id` (`account-api-tokens-roll-token.path.token_id`; string, required) — Token identifier tag.
  - maxLength: `32` · example: `"ed17574386854bf78a67040be0a770b0"`

## Code samples

### cf CLI

```cf
cf accounts tokens roll <token-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tokens/$TOKEN_ID/value \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tokenValue = await client.accounts.tokens.value.update('ed17574386854bf78a67040be0a770b0', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(tokenValue);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token_value = client.accounts.tokens.value.update(
    token_id="ed17574386854bf78a67040be0a770b0",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(token_value)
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
  tokenValue, err := client.Accounts.Tokens.Value.Update(
    context.TODO(),
    "ed17574386854bf78a67040be0a770b0",
    accounts.TokenValueUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tokenValue)
}

```

## Responses

### 200

Roll Token response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "8M7wS6hCpXVc-DoRnPPY_UCWPgy8aea4Wy6kCe5T"
}
```

- `errors` (`account-api-tokens-roll-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-api-tokens-roll-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-api-tokens-roll-token.response.200.errors.message`; string, required)
  - `documentation_url` (`account-api-tokens-roll-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-api-tokens-roll-token.response.200.errors.source`; object, optional)
    - `pointer` (`account-api-tokens-roll-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-api-tokens-roll-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-api-tokens-roll-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-api-tokens-roll-token.response.200.messages.message`; string, required)
  - `documentation_url` (`account-api-tokens-roll-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-api-tokens-roll-token.response.200.messages.source`; object, optional)
    - `pointer` (`account-api-tokens-roll-token.response.200.messages.source.pointer`; string, optional)
- `success` (`account-api-tokens-roll-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-api-tokens-roll-token.response.200.result`; string, optional) — The token value.
  - maxLength: `80` · minLength: `40` · example: `"8M7wS6hCpXVc-DoRnPPY_UCWPgy8aea4Wy6kCe5T"`

### 4XX

Roll Token response failure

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

- `errors` (`account-api-tokens-roll-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-api-tokens-roll-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-api-tokens-roll-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-api-tokens-roll-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/tokens/methods/roll/index.md
