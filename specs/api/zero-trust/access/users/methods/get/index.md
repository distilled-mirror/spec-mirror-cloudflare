---
title: "Get a user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a user

Path: API Reference › Zero Trust › Access › Users

`GET /accounts/{account_id}/access/users/{user_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/users/{user_id}`

Gets a specific user for an account.

Accepted token permissions (at least one required): `Access: Users Write`, `Access: Users Read`, `Access: Audit Logs Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `user_id` (`zero-trust-users-get-user.path.user_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-users-get-user.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access users get <user-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/users/$USER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const user = await client.zeroTrust.access.users.get('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(user.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user = client.zero_trust.access.users.get(
    user_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(user.id)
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
  user, err := client.ZeroTrust.Access.Users.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessUserGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", user.ID)
}

```

## Responses

### 200

Get user response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "access_seat": false,
    "active_device_count": 2,
    "created_at": "2014-01-01T05:20:00.12345Z",
    "email": "jdoe@example.com",
    "gateway_seat": false,
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "last_successful_login": "2020-07-01T05:20:00Z",
    "name": "Jane Doe",
    "seat_uid": "string",
    "uid": "string",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-users-get-user.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-get-user.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-get-user.response.200.errors.message`; string, required)
  - `documentation_url` (`zero-trust-users-get-user.response.200.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-users-get-user.response.200.errors.source`; object, optional)
    - `pointer` (`zero-trust-users-get-user.response.200.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-users-get-user.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-get-user.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-get-user.response.200.messages.message`; string, required)
  - `documentation_url` (`zero-trust-users-get-user.response.200.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-users-get-user.response.200.messages.source`; object, optional)
    - `pointer` (`zero-trust-users-get-user.response.200.messages.source.pointer`; string, optional)
- `success` (`zero-trust-users-get-user.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-users-get-user.response.200.result`; object, optional)
  - `access_seat` (`zero-trust-users-get-user.response.200.result.access_seat`; boolean, optional) — True if the user has authenticated with Cloudflare Access.
    - example: `false`
  - `active_device_count` (`zero-trust-users-get-user.response.200.result.active_device_count`; number, optional) — The number of active devices registered to the user.
    - example: `2`
  - `created_at` (`zero-trust-users-get-user.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `email` (`zero-trust-users-get-user.response.200.result.email`; string, optional) — The email of the user.
    - format: `email` · example: `"jdoe@example.com"`
  - `gateway_seat` (`zero-trust-users-get-user.response.200.result.gateway_seat`; boolean, optional) — True if the user has logged into the WARP client.
    - example: `false`
  - `id` (`zero-trust-users-get-user.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_successful_login` (`zero-trust-users-get-user.response.200.result.last_successful_login`; string, optional) — The time at which the user last successfully logged in.
    - format: `date-time` · example: `"2020-07-01T05:20:00Z"`
  - `name` (`zero-trust-users-get-user.response.200.result.name`; string, optional) — The name of the user.
    - example: `"Jane Doe"`
  - `seat_uid` (`zero-trust-users-get-user.response.200.result.seat_uid`; string, optional) — The unique API identifier for the Zero Trust seat.
  - `uid` (`zero-trust-users-get-user.response.200.result.uid`; string, optional) — The unique API identifier for the user.
  - `updated_at` (`zero-trust-users-get-user.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Get user response failure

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

- `errors` (`zero-trust-users-get-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-users-get-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-users-get-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-users-get-user.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/users/methods/get/index.md
