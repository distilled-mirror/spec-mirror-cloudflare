---
title: "Verify Token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Verify Token

Path: API Reference › Accounts › Tokens

`GET /accounts/{account_id}/tokens/verify`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tokens/verify`

Test whether a token works.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-api-tokens-verify-token.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf accounts tokens verify
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tokens/verify \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.accounts.tokens.verify({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.accounts.tokens.verify(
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
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Accounts.Tokens.Verify(context.TODO(), accounts.TokenVerifyParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Verify Token response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "expires_on": "2020-01-01T00:00:00Z",
    "id": "ed17574386854bf78a67040be0a770b0",
    "not_before": "2018-07-01T05:20:00Z",
    "status": "active"
  }
}
```

- `errors` (`account-api-tokens-verify-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-api-tokens-verify-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-api-tokens-verify-token.response.200.errors.message`; string, required)
  - `documentation_url` (`account-api-tokens-verify-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-api-tokens-verify-token.response.200.errors.source`; object, optional)
    - `pointer` (`account-api-tokens-verify-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-api-tokens-verify-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-api-tokens-verify-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-api-tokens-verify-token.response.200.messages.message`; string, required)
  - `documentation_url` (`account-api-tokens-verify-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-api-tokens-verify-token.response.200.messages.source`; object, optional)
    - `pointer` (`account-api-tokens-verify-token.response.200.messages.source.pointer`; string, optional)
- `success` (`account-api-tokens-verify-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-api-tokens-verify-token.response.200.result`; object, optional)
  - `id` (`account-api-tokens-verify-token.response.200.result.id`; string, required) — Token identifier tag.
    - maxLength: `32` · example: `"ed17574386854bf78a67040be0a770b0"`
  - `status` (`account-api-tokens-verify-token.response.200.result.status`; string, required) — Status of the token.
    - one of `"active"`, `"disabled"`, `"expired"` · example: `"active"`
  - `expires_on` (`account-api-tokens-verify-token.response.200.result.expires_on`; string, optional) — The expiration time on or after which the JWT MUST NOT be accepted for processing.
    - format: `date-time` · example: `"2020-01-01T00:00:00Z"`
  - `not_before` (`account-api-tokens-verify-token.response.200.result.not_before`; string, optional) — The time before which the token MUST NOT be accepted for processing.
    - format: `date-time` · example: `"2018-07-01T05:20:00Z"`

### 4XX

Verify Token response failure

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

- `errors` (`account-api-tokens-verify-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-api-tokens-verify-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-api-tokens-verify-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-api-tokens-verify-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/tokens/methods/verify/index.md
