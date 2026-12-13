---
title: "Delete Membership"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Membership

Path: API Reference › User › Memberships

`DELETE /memberships/{membership_id}`

URL: `https://api.cloudflare.com/client/v4/memberships/{membership_id}`

Remove the associated member from an account.

Accepted token permissions (at least one required): `Memberships Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `membership_id` (`user'-s-account-memberships-delete-membership.path.membership_id`; string, required) — Membership identifier tag.
  - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`

## Code samples

### cf CLI

```cf
cf user memberships delete <membership-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/memberships/$MEMBERSHIP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const membership = await client.memberships.delete('4536bcfad5faccb111b47003c79917fa');

console.log(membership.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
membership = client.memberships.delete(
    "4536bcfad5faccb111b47003c79917fa",
)
print(membership.id)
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
  membership, err := client.Memberships.Delete(context.TODO(), "4536bcfad5faccb111b47003c79917fa")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", membership.ID)
}

```

## Responses

### 200

Delete Membership response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "4536bcfad5faccb111b47003c79917fa"
  }
}
```

- `errors` (`user'-s-account-memberships-delete-membership.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-account-memberships-delete-membership.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-account-memberships-delete-membership.response.200.errors.message`; string, required)
  - `documentation_url` (`user'-s-account-memberships-delete-membership.response.200.errors.documentation_url`; string, optional)
  - `source` (`user'-s-account-memberships-delete-membership.response.200.errors.source`; object, optional)
    - `pointer` (`user'-s-account-memberships-delete-membership.response.200.errors.source.pointer`; string, optional)
- `messages` (`user'-s-account-memberships-delete-membership.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-account-memberships-delete-membership.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-account-memberships-delete-membership.response.200.messages.message`; string, required)
  - `documentation_url` (`user'-s-account-memberships-delete-membership.response.200.messages.documentation_url`; string, optional)
  - `source` (`user'-s-account-memberships-delete-membership.response.200.messages.source`; object, optional)
    - `pointer` (`user'-s-account-memberships-delete-membership.response.200.messages.source.pointer`; string, optional)
- `success` (`user'-s-account-memberships-delete-membership.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user'-s-account-memberships-delete-membership.response.200.result`; object, optional)
  - `id` (`user'-s-account-memberships-delete-membership.response.200.result.id`; string, optional) — Membership identifier tag.
    - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`

### 4XX

Delete Membership response failure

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

- `errors` (`user'-s-account-memberships-delete-membership.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user'-s-account-memberships-delete-membership.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user'-s-account-memberships-delete-membership.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user'-s-account-memberships-delete-membership.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/memberships/methods/delete/index.md
