---
title: "List Resource Groups"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Resource Groups

Path: API Reference › IAM › Resource Groups

`GET /accounts/{account_id}/iam/resource_groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/resource_groups`

List all the resource groups for an account.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-resource-group-list.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `id` (`account-resource-group-list.query.id`; string, optional) — ID of the resource group to be fetched.
  - maxLength: `32` · minLength: `32`
- `name` (`account-resource-group-list.query.name`; string, optional) — Name of the resource group to be fetched.
  - example: `"NameOfTheResourceGroup"`

## Code samples

### cf CLI

```cf
cf iam resource-groups list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/resource_groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const resourceGroupListResponse of client.iam.resourceGroups.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(resourceGroupListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.iam.resource_groups.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.IAM.ResourceGroups.List(context.TODO(), iam.ResourceGroupListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_resource_groups" "example_resource_groups" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "NameOfTheResourceGroup"
}
```

## Responses

### 200

List Resource Groups response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`account-resource-group-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-resource-group-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-resource-group-list.response.200.errors.message`; string, required)
  - `documentation_url` (`account-resource-group-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-resource-group-list.response.200.errors.source`; object, optional)
    - `pointer` (`account-resource-group-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-resource-group-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-resource-group-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-resource-group-list.response.200.messages.message`; string, required)
  - `documentation_url` (`account-resource-group-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-resource-group-list.response.200.messages.source`; object, optional)
    - `pointer` (`account-resource-group-list.response.200.messages.source.pointer`; string, optional)
- `success` (`account-resource-group-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-resource-group-list.response.200.result`; array of object, optional)
  - `id` (`account-resource-group-list.response.200.result.id`; string, required) — Identifier of the resource group.
    - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
  - `scope` (`account-resource-group-list.response.200.result.scope`; object, required) — The scope associated to the resource group
    - `key` (`account-resource-group-list.response.200.result.scope.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Account ID etc.)
      - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
    - `objects` (`account-resource-group-list.response.200.result.scope.objects`; array of object, required) — A list of scope objects for additional context.
      - `key` (`account-resource-group-list.response.200.result.scope.objects.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Zone ID etc.)
        - example: `"com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"`
  - `meta` (`account-resource-group-list.response.200.result.meta`; object, optional) — Attributes associated to the resource group.
    - example: `{"editable":"false"}`
    - `key` (`account-resource-group-list.response.200.result.meta.key`; string, optional)
    - `value` (`account-resource-group-list.response.200.result.meta.value`; string, optional)
  - `name` (`account-resource-group-list.response.200.result.name`; string, optional) — Name of the resource group.
    - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`

### 4XX

List Resource Groups response failure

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

- `errors` (`account-resource-group-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-resource-group-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-resource-group-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-resource-group-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/resource-groups/methods/list/index.md
