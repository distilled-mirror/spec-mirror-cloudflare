---
title: "Update Resource Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Resource Group

Path: API Reference › IAM › Resource Groups

`PUT /accounts/{account_id}/iam/resource_groups/{resource_group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/resource_groups/{resource_group_id}`

Modify an existing resource group.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-resource-group-update.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `resource_group_id` (`account-resource-group-update.path.resource_group_id`; string, required) — Resource Group identifier tag.
  - maxLength: `32` · minLength: `32`

## Request body

_Required._

- `name` (`account-resource-group-update.name`; string, optional) — Name of the resource group
  - example: `"UpdatedResourceGroup"`
- `scope` (`account-resource-group-update.scope`; object, optional) — The scope associated to the resource group
  - `key` (`account-resource-group-update.scope.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Account ID etc.)
    - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
  - `objects` (`account-resource-group-update.scope.objects`; array of object, required) — A list of scope objects for additional context. The number of Scope objects should not be zero.
    - `key` (`account-resource-group-update.scope.objects.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Zone ID etc.)
      - example: `"com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"`

## Example request

```json
{
  "name": "UpdatedResourceGroup",
  "scope": {
    "key": "com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4",
    "objects": [
      {
        "key": "com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"
      }
    ]
  }
}
```

## Code samples

### cf CLI

```cf
cf iam resource-groups update <resource-group-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/resource_groups/$RESOURCE_GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"UpdatedResourceGroup"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const resourceGroup = await client.iam.resourceGroups.update('023e105f4ecef8ad9ca31a8372d0c353', {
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
resource_group = client.iam.resource_groups.update(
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
  resourceGroup, err := client.IAM.ResourceGroups.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.ResourceGroupUpdateParams{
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

Update Resource Group response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "6d7f2f5f5b1d4a0e9081fdc98d432fd1",
    "meta": {
      "editable": "false"
    },
    "name": "com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4",
    "scope": {
      "key": "com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4",
      "objects": [
        {
          "key": "com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"
        }
      ]
    }
  }
}
```

- `errors` (`account-resource-group-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-resource-group-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-resource-group-update.response.200.errors.message`; string, required)
  - `documentation_url` (`account-resource-group-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-resource-group-update.response.200.errors.source`; object, optional)
    - `pointer` (`account-resource-group-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-resource-group-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-resource-group-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-resource-group-update.response.200.messages.message`; string, required)
  - `documentation_url` (`account-resource-group-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-resource-group-update.response.200.messages.source`; object, optional)
    - `pointer` (`account-resource-group-update.response.200.messages.source.pointer`; string, optional)
- `success` (`account-resource-group-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-resource-group-update.response.200.result`; object, optional) — A group of scoped resources.
  - `id` (`account-resource-group-update.response.200.result.id`; string, required) — Identifier of the resource group.
    - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
  - `scope` (`account-resource-group-update.response.200.result.scope`; object, required) — The scope associated to the resource group
    - `key` (`account-resource-group-update.response.200.result.scope.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Account ID etc.)
      - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
    - `objects` (`account-resource-group-update.response.200.result.scope.objects`; array of object, required) — A list of scope objects for additional context.
      - `key` (`account-resource-group-update.response.200.result.scope.objects.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Zone ID etc.)
        - example: `"com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"`
  - `meta` (`account-resource-group-update.response.200.result.meta`; object, optional) — Attributes associated to the resource group.
    - example: `{"editable":"false"}`
    - `key` (`account-resource-group-update.response.200.result.meta.key`; string, optional)
    - `value` (`account-resource-group-update.response.200.result.meta.value`; string, optional)
  - `name` (`account-resource-group-update.response.200.result.name`; string, optional) — Name of the resource group.
    - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`

### 4XX

Update Resource Group response failure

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

- `errors` (`account-resource-group-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-resource-group-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-resource-group-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-resource-group-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/resource-groups/methods/update/index.md
