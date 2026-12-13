---
title: "Revoke all Access tokens for a user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke all Access tokens for a user

Path: API Reference › Zero Trust › Access › Users

`POST /{account_or_zone}/{account_or_zone_id}/access/organizations/revoke_user`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/organizations/revoke_user`

Revokes a user's access across all applications.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `email` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.email`; string, required) — The email of the user to revoke.
  - example: `"test@example.com"`
- `devices` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.devices`; boolean, optional) — When set to `true`, all devices associated with the user will be revoked.
  - example: `true`
- `user_uid` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.user_uid`; string, optional) — The uuid of the user to revoke.
  - example: `"699d98642c564d2e855e9661899b7252"`
- `warp_session_reauth` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.warp_session_reauth`; boolean, optional) — When set to `true`, the user will be required to re-authenticate to WARP for all Gateway policies that enforce a WARP client session duration. When `false`, the user’s WARP session will remain active
  - example: `true`

## Example request

```json
{
  "devices": true,
  "email": "test@example.com",
  "user_uid": "699d98642c564d2e855e9661899b7252",
  "warp_session_reauth": true
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access users revoke \
    --email <email>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/organizations/revoke_user \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"email":"test@example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.organizations.revokeUsers({
  email: 'test@example.com',
  account_id: 'account_id',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.organizations.revoke_users(
    email="test@example.com",
    account_id="account_id",
)
print(response)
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
  response, err := client.ZeroTrust.Organizations.RevokeUsers(context.TODO(), zero_trust.OrganizationRevokeUsersParams{
    Email: cloudflare.F("test@example.com"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Revoke all Access tokens for a user response

#### Example

```json
{
  "result": true,
  "success": true
}
```

- `result` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.response.200.result`; boolean, optional)
  - one of `true`, `false` · example: `true`
- `success` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.response.200.success`; boolean, optional)
  - one of `true`, `false` · example: `true`

### 4XX

Revoke all Access tokens for a user response failure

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

- `errors` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-organization-revoke-all-access-tokens-for-a-user.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/users/methods/revoke/index.md
