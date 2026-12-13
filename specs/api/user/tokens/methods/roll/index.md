---
title: "Roll Token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Roll Token

Path: API Reference › User › Tokens

`PUT /user/tokens/{token_id}/value`

URL: `https://api.cloudflare.com/client/v4/user/tokens/{token_id}/value`

Roll the token secret.

Accepted token permissions (at least one required): `API Tokens Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `token_id` (`user-api-tokens-roll-token.path.token_id`; string, required) — Token identifier tag.
  - maxLength: `32` · example: `"ed17574386854bf78a67040be0a770b0"`

## Code samples

### cf CLI

```cf
cf user tokens roll <token-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/user/tokens/$TOKEN_ID/value \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tokenValue = await client.user.tokens.value.update('ed17574386854bf78a67040be0a770b0');

console.log(tokenValue);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token_value = client.user.tokens.value.update(
    "ed17574386854bf78a67040be0a770b0",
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
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  tokenValue, err := client.User.Tokens.Value.Update(context.TODO(), "ed17574386854bf78a67040be0a770b0")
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

- `errors` (`user-api-tokens-roll-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-api-tokens-roll-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-api-tokens-roll-token.response.200.errors.message`; string, required)
  - `documentation_url` (`user-api-tokens-roll-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`user-api-tokens-roll-token.response.200.errors.source`; object, optional)
    - `pointer` (`user-api-tokens-roll-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`user-api-tokens-roll-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-api-tokens-roll-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-api-tokens-roll-token.response.200.messages.message`; string, required)
  - `documentation_url` (`user-api-tokens-roll-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`user-api-tokens-roll-token.response.200.messages.source`; object, optional)
    - `pointer` (`user-api-tokens-roll-token.response.200.messages.source.pointer`; string, optional)
- `success` (`user-api-tokens-roll-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user-api-tokens-roll-token.response.200.result`; string, optional) — The token value.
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

- `errors` (`user-api-tokens-roll-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-api-tokens-roll-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-api-tokens-roll-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-api-tokens-roll-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/tokens/methods/roll/index.md
