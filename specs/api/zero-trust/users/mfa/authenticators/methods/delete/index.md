---
title: "Delete a user's authenticator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a user's authenticator

Path: API Reference › Zero Trust › Users › MFA › Authenticators

`DELETE /accounts/{account_id}/access/users/{user_id}/mfa_authenticators/{authenticator_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/users/{user_id}/mfa_authenticators/{authenticator_id}`

Deletes a specific MFA device or passkey, including a PIV key or FIDO2 key enrollment, for a user. Admin deletion remains available when MFA is disabled. Successful deletion revokes the enrollment and returns a null result.

Accepted token permissions (at least one required): `Access: Users Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `user_id` (`zero-trust-users-delete-mfa-authenticator.path.user_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-users-delete-mfa-authenticator.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `authenticator_id` (`zero-trust-users-delete-mfa-authenticator.path.authenticator_id`; string, required) — The unique identifier for the MFA device.
  - example: `"test-authenticator-id-123"`

## Code samples

### cf CLI

```cf
cf zero-trust users mfa authenticators delete <authenticator-id> \
    --user-id <user-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/users/$USER_ID/mfa_authenticators/$AUTHENTICATOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const mfaAuthenticator = await client.zeroTrust.access.users.mfaAuthenticators.delete(
  'test-authenticator-id-123',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    user_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  },
);

console.log(mfaAuthenticator);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
mfa_authenticator = client.zero_trust.access.users.mfa_authenticators.delete(
    authenticator_id="test-authenticator-id-123",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    user_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
)
print(mfa_authenticator)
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
  mfaAuthenticator, err := client.ZeroTrust.Access.Users.MfaAuthenticators.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "test-authenticator-id-123",
    zero_trust.AccessUserMfaAuthenticatorDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", mfaAuthenticator)
}

```

## Responses

### 200

Delete authenticator response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`zero-trust-users-delete-mfa-authenticator.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-delete-mfa-authenticator.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-delete-mfa-authenticator.response.200.errors.message`; string, required)
  - `documentation_url` (`zero-trust-users-delete-mfa-authenticator.response.200.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-users-delete-mfa-authenticator.response.200.errors.source`; object, optional)
    - `pointer` (`zero-trust-users-delete-mfa-authenticator.response.200.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-users-delete-mfa-authenticator.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-delete-mfa-authenticator.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-delete-mfa-authenticator.response.200.messages.message`; string, required)
  - `documentation_url` (`zero-trust-users-delete-mfa-authenticator.response.200.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-users-delete-mfa-authenticator.response.200.messages.source`; object, optional)
    - `pointer` (`zero-trust-users-delete-mfa-authenticator.response.200.messages.source.pointer`; string, optional)
- `success` (`zero-trust-users-delete-mfa-authenticator.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-users-delete-mfa-authenticator.response.200.result`; object, optional, nullable)

### 4XX

Delete authenticator response failure.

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

- `errors` (`zero-trust-users-delete-mfa-authenticator.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-users-delete-mfa-authenticator.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-users-delete-mfa-authenticator.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-users-delete-mfa-authenticator.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/users/mfa/authenticators/methods/delete/index.md
