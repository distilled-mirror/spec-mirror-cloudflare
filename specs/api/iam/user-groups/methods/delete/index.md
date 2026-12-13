---
title: "Remove User Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove User Group

Path: API Reference › IAM › User Groups

`DELETE /accounts/{account_id}/iam/user_groups/{user_group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/user_groups/{user_group_id}`

Remove a user group from an account.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-user-group-delete.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `user_group_id` (`account-user-group-delete.path.user_group_id`; string, required) — User Group identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf iam user-groups delete <user-group-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/user_groups/$USER_GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const userGroup = await client.iam.userGroups.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(userGroup.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user_group = client.iam.user_groups.delete(
    user_group_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(user_group.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/iam"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  userGroup, err := client.IAM.UserGroups.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.UserGroupDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", userGroup.ID)
}

```

### Terraform

```terraform
resource "cloudflare_user_group" "example_user_group" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "My New User Group"
  policies = [{
    access = "allow"
    permission_groups = [{
      id = "c8fed203ed3043cba015a93ad1616f1f"
    }, {
      id = "82e64a83756745bbbb1c9c2701bf816b"
    }]
    resource_groups = [{
      id = "6d7f2f5f5b1d4a0e9081fdc98d432fd1"
    }]
  }]
}

# Import an existing cloudflare_user_group:
# terraform import cloudflare_user_group.example '<account_id>/<user_group_id>'
```

## Responses

### 200

Remove User Group response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`account-user-group-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`account-user-group-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-user-group-delete.response.200.errors.source`; object, optional)
    - `pointer` (`account-user-group-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-user-group-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`account-user-group-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-user-group-delete.response.200.messages.source`; object, optional)
    - `pointer` (`account-user-group-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`account-user-group-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-user-group-delete.response.200.result`; object, optional, nullable)
  - `id` (`account-user-group-delete.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Remove User Group response failure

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

- `errors` (`account-user-group-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-user-group-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-user-group-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-user-group-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/user-groups/methods/delete/index.md
