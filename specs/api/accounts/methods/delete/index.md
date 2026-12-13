---
title: "Delete a specific account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a specific account

Path: API Reference › Accounts

`DELETE /accounts/{account_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}`

Delete a specific account (only available for tenant admins at this time). This is a permanent operation that will delete any zones or other resources under the account

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-deletion.path.account_id`; string, required) — The account ID of the account to be deleted

## Code samples

### cf CLI

```cf
cf accounts delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const account = await client.accounts.delete({ account_id: 'account_id' });

console.log(account.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
account = client.accounts.delete(
    account_id="account_id",
)
print(account.id)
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
  account, err := client.Accounts.Delete(context.TODO(), accounts.AccountDeleteParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", account.ID)
}

```

### Terraform

```terraform
resource "cloudflare_account" "example_account" {
  name = "name"
  standalone = true
  type = "standard"
  unit = {
    id = "f267e341f3dd4697bd3b9f71dd96247f"
  }
}

# Import an existing cloudflare_account:
# terraform import cloudflare_account.example '<account_id>'
```

## Responses

### 200

Account Deletion Success Response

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

- `errors` (`account-deletion.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-deletion.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-deletion.response.200.errors.message`; string, required)
  - `documentation_url` (`account-deletion.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-deletion.response.200.errors.source`; object, optional)
    - `pointer` (`account-deletion.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-deletion.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-deletion.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-deletion.response.200.messages.message`; string, required)
  - `documentation_url` (`account-deletion.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-deletion.response.200.messages.source`; object, optional)
    - `pointer` (`account-deletion.response.200.messages.source.pointer`; string, optional)
- `success` (`account-deletion.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-deletion.response.200.result`; object, optional, nullable)
  - `id` (`account-deletion.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Account Deletion Failure Response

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

- `errors` (`account-deletion.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-deletion.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-deletion.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-deletion.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/methods/delete/index.md
