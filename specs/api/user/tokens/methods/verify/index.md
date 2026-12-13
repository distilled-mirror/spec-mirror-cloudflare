---
title: "Verify Token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Verify Token

Path: API Reference › User › Tokens

`GET /user/tokens/verify`

URL: `https://api.cloudflare.com/client/v4/user/tokens/verify`

Test whether a token works.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Code samples

### cf CLI

```cf
cf user tokens verify
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/tokens/verify \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.user.tokens.verify();

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.user.tokens.verify()
print(response.id)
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
  response, err := client.User.Tokens.Verify(context.TODO())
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

- `errors` (`user-api-tokens-verify-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-api-tokens-verify-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-api-tokens-verify-token.response.200.errors.message`; string, required)
  - `documentation_url` (`user-api-tokens-verify-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`user-api-tokens-verify-token.response.200.errors.source`; object, optional)
    - `pointer` (`user-api-tokens-verify-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`user-api-tokens-verify-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-api-tokens-verify-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-api-tokens-verify-token.response.200.messages.message`; string, required)
  - `documentation_url` (`user-api-tokens-verify-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`user-api-tokens-verify-token.response.200.messages.source`; object, optional)
    - `pointer` (`user-api-tokens-verify-token.response.200.messages.source.pointer`; string, optional)
- `success` (`user-api-tokens-verify-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user-api-tokens-verify-token.response.200.result`; object, optional)
  - `id` (`user-api-tokens-verify-token.response.200.result.id`; string, required) — Token identifier tag.
    - maxLength: `32` · example: `"ed17574386854bf78a67040be0a770b0"`
  - `status` (`user-api-tokens-verify-token.response.200.result.status`; string, required) — Status of the token.
    - one of `"active"`, `"disabled"`, `"expired"` · example: `"active"`
  - `expires_on` (`user-api-tokens-verify-token.response.200.result.expires_on`; string, optional) — The expiration time on or after which the JWT MUST NOT be accepted for processing.
    - format: `date-time` · example: `"2020-01-01T00:00:00Z"`
  - `not_before` (`user-api-tokens-verify-token.response.200.result.not_before`; string, optional) — The time before which the token MUST NOT be accepted for processing.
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

- `errors` (`user-api-tokens-verify-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-api-tokens-verify-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-api-tokens-verify-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-api-tokens-verify-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/tokens/methods/verify/index.md
