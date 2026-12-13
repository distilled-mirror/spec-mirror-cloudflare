---
title: "Remove Member"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove Member

Path: API Reference › Accounts › Members

`DELETE /accounts/{account_id}/members/{member_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/members/{member_id}`

Remove a member from an account.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `member_id` (`account-members-remove-member.path.member_id`; string, required) — Membership identifier tag.
  - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
- `account_id` (`account-members-remove-member.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf accounts members delete <member-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/members/$MEMBER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const member = await client.accounts.members.delete('4536bcfad5faccb111b47003c79917fa', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(member.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
member = client.accounts.members.delete(
    member_id="4536bcfad5faccb111b47003c79917fa",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(member.id)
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
  member, err := client.Accounts.Members.Delete(
    context.TODO(),
    "4536bcfad5faccb111b47003c79917fa",
    accounts.MemberDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", member.ID)
}

```

### Terraform

```terraform
resource "cloudflare_account_member" "example_account_member" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  email = "user@example.com"
  roles = ["3536bcfad5faccb999b47003c79917fb"]
  status = "accepted"
}

# Import an existing cloudflare_account_member:
# terraform import cloudflare_account_member.example '<account_id>/<member_id>'
```

## Responses

### 200

Remove Member response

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

- `errors` (`account-members-remove-member.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-members-remove-member.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-members-remove-member.response.200.errors.message`; string, required)
  - `documentation_url` (`account-members-remove-member.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-members-remove-member.response.200.errors.source`; object, optional)
    - `pointer` (`account-members-remove-member.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-members-remove-member.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-members-remove-member.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-members-remove-member.response.200.messages.message`; string, required)
  - `documentation_url` (`account-members-remove-member.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-members-remove-member.response.200.messages.source`; object, optional)
    - `pointer` (`account-members-remove-member.response.200.messages.source.pointer`; string, optional)
- `success` (`account-members-remove-member.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-members-remove-member.response.200.result`; object, optional, nullable)
  - `id` (`account-members-remove-member.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Remove Member response failure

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

- `errors` (`account-members-remove-member.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-members-remove-member.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-members-remove-member.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-members-remove-member.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/members/methods/delete/index.md
