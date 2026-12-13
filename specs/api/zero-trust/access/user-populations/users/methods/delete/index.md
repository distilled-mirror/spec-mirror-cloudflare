---
title: "Delete a user population user"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a user population user

Path: API Reference › Zero Trust › Access › User Populations › Users

`DELETE /accounts/{account_id}/access/user_populations/{user_population_id}/users/{user_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/user_populations/{user_population_id}/users/{user_id}`

Deletes a SCIM user from a user population.

Accepted token permissions (at least one required): `Access: Organizations Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-user-populations-delete-user.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `user_population_id` (`access-user-populations-delete-user.path.user_population_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `user_id` (`access-user-populations-delete-user.path.user_id`; string, required) — The SCIM user identifier.

## Code samples

### cf CLI

```cf
cf zero-trust access user-populations users delete <user-id> \
    --user-population-id <user-population-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/user_populations/$USER_POPULATION_ID/users/$USER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.zeroTrust.access.userPopulations.users.delete('user_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  user_population_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.zero_trust.access.user_populations.users.delete(
    user_id="user_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    user_population_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.ZeroTrust.Access.UserPopulations.Users.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "user_id",
    zero_trust.AccessUserPopulationUserDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 204

The SCIM user was deleted.

### 4XX

User population request failure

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

- `errors` (`access-user-populations-delete-user.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-user-populations-delete-user.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-user-populations-delete-user.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-user-populations-delete-user.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/user-populations/users/methods/delete/index.md
