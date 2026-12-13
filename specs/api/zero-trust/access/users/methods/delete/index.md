---
title: "Delete a user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a user

Path: API Reference › Zero Trust › Access › Users

`DELETE /accounts/{account_id}/access/users/{user_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/users/{user_id}`

Deletes a specific user for an account. This will also revoke any active seats and tokens for the user.

Accepted token permissions (at least one required): `Access: Users Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `user_id` (`zero-trust-users-delete-user.path.user_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-users-delete-user.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access users delete <user-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/users/$USER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const user = await client.zeroTrust.access.users.delete('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(user);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user = client.zero_trust.access.users.delete(
    user_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(user)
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
  user, err := client.ZeroTrust.Access.Users.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessUserDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", user)
}

```

## Responses

### 202

Delete user response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`zero-trust-users-delete-user.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-delete-user.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-delete-user.response.202.errors.message`; string, required)
  - `documentation_url` (`zero-trust-users-delete-user.response.202.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-users-delete-user.response.202.errors.source`; object, optional)
    - `pointer` (`zero-trust-users-delete-user.response.202.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-users-delete-user.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-delete-user.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-delete-user.response.202.messages.message`; string, required)
  - `documentation_url` (`zero-trust-users-delete-user.response.202.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-users-delete-user.response.202.messages.source`; object, optional)
    - `pointer` (`zero-trust-users-delete-user.response.202.messages.source.pointer`; string, optional)
- `success` (`zero-trust-users-delete-user.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-users-delete-user.response.202.result`; object, optional, nullable)

### 4XX

Delete user response failure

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

- `errors` (`zero-trust-users-delete-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-users-delete-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-users-delete-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-users-delete-user.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/users/methods/delete/index.md
