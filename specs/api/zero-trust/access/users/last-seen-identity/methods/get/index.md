---
title: "Get last seen identity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get last seen identity

Path: API Reference › Zero Trust › Access › Users › Last Seen Identity

`GET /accounts/{account_id}/access/users/{user_id}/last_seen_identity`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/users/{user_id}/last_seen_identity`

Get last seen identity for a single user.

Accepted token permissions (at least one required): `Access: Users Write`, `Access: Users Read`, `Access: Audit Logs Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `user_id` (`zero-trust-users-get-last-seen-identity.path.user_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-users-get-last-seen-identity.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access users last-seen-identity get <user-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/users/$USER_ID/last_seen_identity \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const lastSeenIdentity = await client.zeroTrust.access.users.lastSeenIdentity.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(lastSeenIdentity.account_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
last_seen_identity = client.zero_trust.access.users.last_seen_identity.get(
    user_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(last_seen_identity.account_id)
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
  lastSeenIdentity, err := client.ZeroTrust.Access.Users.LastSeenIdentity.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessUserLastSeenIdentityGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", lastSeenIdentity.AccountID)
}

```

## Responses

### 200

Get active session response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "1234567890",
    "auth_status": "NONE",
    "common_name": "",
    "devicePosture": {
      "property1": {
        "check": {
          "exists": true,
          "path": "string"
        },
        "data": {},
        "description": "string",
        "error": "string",
        "id": "string",
        "rule_name": "string",
        "success": true,
        "timestamp": "string",
        "type": "string"
      },
      "property2": {
        "check": {
          "exists": true,
          "path": "string"
        },
        "data": {},
        "description": "string",
        "error": "string",
        "id": "string",
        "rule_name": "string",
        "success": true,
        "timestamp": "string",
        "type": "string"
      }
    },
    "device_id": "",
    "device_sessions": {
      "property1": {
        "last_authenticated": 1638832687
      },
      "property2": {
        "last_authenticated": 1638832687
      }
    },
    "email": "test@cloudflare.com",
    "geo": {
      "country": "US"
    },
    "iat": 1694791905,
    "idp": {
      "id": "string",
      "type": "string"
    },
    "ip": "127.0.0.0",
    "is_gateway": false,
    "is_warp": false,
    "mtls_auth": {
      "auth_status": "string",
      "cert_issuer_dn": "string",
      "cert_issuer_ski": "string",
      "cert_presented": true,
      "cert_serial": "string"
    },
    "service_token_id": "",
    "service_token_status": false,
    "user_uuid": "57cf8cf2-f55a-4588-9ac9-f5e41e9f09b4",
    "version": 2,
    "passkeys": [
      {
        "created_at": "2019-08-24T14:15:22Z",
        "id": "string",
        "last_used_at": "2019-08-24T14:15:22Z",
        "name": "string"
      }
    ]
  }
}
```

- `errors` (`zero-trust-users-get-last-seen-identity.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-get-last-seen-identity.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-get-last-seen-identity.response.200.errors.message`; string, required)
  - `documentation_url` (`zero-trust-users-get-last-seen-identity.response.200.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-users-get-last-seen-identity.response.200.errors.source`; object, optional)
    - `pointer` (`zero-trust-users-get-last-seen-identity.response.200.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-users-get-last-seen-identity.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-get-last-seen-identity.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-get-last-seen-identity.response.200.messages.message`; string, required)
  - `documentation_url` (`zero-trust-users-get-last-seen-identity.response.200.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-users-get-last-seen-identity.response.200.messages.source`; object, optional)
    - `pointer` (`zero-trust-users-get-last-seen-identity.response.200.messages.source.pointer`; string, optional)
- `success` (`zero-trust-users-get-last-seen-identity.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-users-get-last-seen-identity.response.200.result`; object, optional)
  - `account_id` (`zero-trust-users-get-last-seen-identity.response.200.result.account_id`; string, optional)
    - example: `"1234567890"`
  - `auth_status` (`zero-trust-users-get-last-seen-identity.response.200.result.auth_status`; string, optional)
    - example: `"NONE"`
  - `common_name` (`zero-trust-users-get-last-seen-identity.response.200.result.common_name`; string, optional)
    - example: `""`
  - `devicePosture` (`zero-trust-users-get-last-seen-identity.response.200.result.devicePosture`; map of access\_device\_posture\_rule-2, optional)
  - `device_id` (`zero-trust-users-get-last-seen-identity.response.200.result.device_id`; string, optional)
    - example: `""`
  - `device_sessions` (`zero-trust-users-get-last-seen-identity.response.200.result.device_sessions`; map of access\_device\_session, optional)
  - `email` (`zero-trust-users-get-last-seen-identity.response.200.result.email`; string, optional)
    - example: `"test@cloudflare.com"`
  - `geo` (`zero-trust-users-get-last-seen-identity.response.200.result.geo`; object, optional)
    - example: `{"country":"US"}`
    - `country` (`zero-trust-users-get-last-seen-identity.response.200.result.geo.country`; string, optional)
  - `iat` (`zero-trust-users-get-last-seen-identity.response.200.result.iat`; number, optional)
    - example: `1694791905`
  - `idp` (`zero-trust-users-get-last-seen-identity.response.200.result.idp`; object, optional)
    - `id` (`zero-trust-users-get-last-seen-identity.response.200.result.idp.id`; string, optional)
    - `type` (`zero-trust-users-get-last-seen-identity.response.200.result.idp.type`; string, optional)
  - `ip` (`zero-trust-users-get-last-seen-identity.response.200.result.ip`; string, optional)
    - example: `"127.0.0.0"`
  - `is_gateway` (`zero-trust-users-get-last-seen-identity.response.200.result.is_gateway`; boolean, optional)
    - example: `false`
  - `is_warp` (`zero-trust-users-get-last-seen-identity.response.200.result.is_warp`; boolean, optional)
    - example: `false`
  - `mtls_auth` (`zero-trust-users-get-last-seen-identity.response.200.result.mtls_auth`; object, optional)
    - `auth_status` (`zero-trust-users-get-last-seen-identity.response.200.result.mtls_auth.auth_status`; string, optional)
    - `cert_issuer_dn` (`zero-trust-users-get-last-seen-identity.response.200.result.mtls_auth.cert_issuer_dn`; string, optional)
    - `cert_issuer_ski` (`zero-trust-users-get-last-seen-identity.response.200.result.mtls_auth.cert_issuer_ski`; string, optional)
    - `cert_presented` (`zero-trust-users-get-last-seen-identity.response.200.result.mtls_auth.cert_presented`; boolean, optional)
    - `cert_serial` (`zero-trust-users-get-last-seen-identity.response.200.result.mtls_auth.cert_serial`; string, optional)
  - `service_token_id` (`zero-trust-users-get-last-seen-identity.response.200.result.service_token_id`; string, optional)
    - example: `""`
  - `service_token_status` (`zero-trust-users-get-last-seen-identity.response.200.result.service_token_status`; boolean, optional)
    - example: `false`
  - `user_uuid` (`zero-trust-users-get-last-seen-identity.response.200.result.user_uuid`; string, optional)
    - example: `"57cf8cf2-f55a-4588-9ac9-f5e41e9f09b4"`
  - `version` (`zero-trust-users-get-last-seen-identity.response.200.result.version`; number, optional)
    - example: `2`
  - `passkeys` (`zero-trust-users-get-last-seen-identity.response.200.result.passkeys`; array of object, optional) — Active passkey enrollments for the user.
    - `created_at` (`zero-trust-users-get-last-seen-identity.response.200.result.passkeys.created_at`; string, optional)
      - format: `date-time`
    - `id` (`zero-trust-users-get-last-seen-identity.response.200.result.passkeys.id`; string, optional) — Authenticator ID used to delete the passkey.
    - `last_used_at` (`zero-trust-users-get-last-seen-identity.response.200.result.passkeys.last_used_at`; string, optional)
      - format: `date-time`
    - `name` (`zero-trust-users-get-last-seen-identity.response.200.result.passkeys.name`; string, optional)

### 4XX

Get active session response failure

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

- `errors` (`zero-trust-users-get-last-seen-identity.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-users-get-last-seen-identity.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-users-get-last-seen-identity.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-users-get-last-seen-identity.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/users/last-seen-identity/methods/get/index.md
