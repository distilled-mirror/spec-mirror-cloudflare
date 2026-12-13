---
title: "Remove Resource Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove Resource Group

Path: API Reference › IAM › Resource Groups

`DELETE /accounts/{account_id}/iam/resource_groups/{resource_group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/resource_groups/{resource_group_id}`

Remove a resource group from an account.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-resource-group-delete.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `resource_group_id` (`account-resource-group-delete.path.resource_group_id`; string, required) — Resource Group identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf iam resource-groups delete <resource-group-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/resource_groups/$RESOURCE_GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const resourceGroup = await client.iam.resourceGroups.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(resourceGroup.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
resource_group = client.iam.resource_groups.delete(
    resource_group_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(resource_group.id)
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
  resourceGroup, err := client.IAM.ResourceGroups.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.ResourceGroupDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", resourceGroup.ID)
}

```

## Responses

### 200

Remove Resource Group response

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

- `errors` (`account-resource-group-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-resource-group-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-resource-group-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`account-resource-group-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-resource-group-delete.response.200.errors.source`; object, optional)
    - `pointer` (`account-resource-group-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-resource-group-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-resource-group-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-resource-group-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`account-resource-group-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-resource-group-delete.response.200.messages.source`; object, optional)
    - `pointer` (`account-resource-group-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`account-resource-group-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-resource-group-delete.response.200.result`; object, optional, nullable)
  - `id` (`account-resource-group-delete.response.200.result.id`; string, required) — Identifier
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

- `errors` (`account-resource-group-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-resource-group-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-resource-group-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-resource-group-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/resource-groups/methods/delete/index.md
