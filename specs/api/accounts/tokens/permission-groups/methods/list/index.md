---
title: "List Permission Groups"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Permission Groups

Path: API Reference › Accounts › Tokens › Permission Groups

`GET /accounts/{account_id}/tokens/permission_groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tokens/permission_groups`

Find all available permission groups for Account Owned API Tokens.
Each permission group indicates whether the caller can select it when
creating a token. Token creation performs the authoritative permission
check.

Accepted token permissions (at least one required): `Account API Tokens Write`, `Account API Tokens Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-api-tokens-list-permission-groups.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `name` (`account-api-tokens-list-permission-groups.query.name`; string, optional) — Filter by the name of the permission group. The value must be URL-encoded.
  - example: `"Account%20Settings%20Write"`
- `scope` (`account-api-tokens-list-permission-groups.query.scope`; string, optional) — Filter by the scope of the permission group. The value must be URL-encoded.
  - example: `"com.cloudflare.api.account.zone"`

## Code samples

### cf CLI

```cf
cf accounts tokens permission-groups list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tokens/permission_groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const permissionGroups = await client.accounts.tokens.permissionGroups.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(permissionGroups);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
permission_groups = client.accounts.tokens.permission_groups.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(permission_groups)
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
  permissionGroups, err := client.Accounts.Tokens.PermissionGroups.Get(context.TODO(), accounts.TokenPermissionGroupGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", permissionGroups)
}

```

### Terraform

```terraform
data "cloudflare_account_api_token_permission_groups" "example_account_api_token_permission_groups" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "Account%20Settings%20Write"
  scope = "com.cloudflare.api.account.zone"
}

data "cloudflare_account_api_token_permission_groups_list" "example_account_api_token_permission_groups_list" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "Account%20Settings%20Write"
  scope = "com.cloudflare.api.account.zone"
}
```

## Responses

### 200

List Account Owned API Token Permission Groups response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "result": [
    {
      "category": "account_and_billing",
      "id": "7cf72faf220841aabcfdfab81c43c4f6",
      "is_selectable": true,
      "name": "Billing Read",
      "scopes": [
        "com.cloudflare.api.account"
      ]
    },
    {
      "category": "network_services",
      "id": "9d24387c6e8544e2bc4024a03991339f",
      "is_selectable": true,
      "name": "Load Balancing: Monitors and Pools Read",
      "scopes": [
        "com.cloudflare.api.account"
      ]
    },
    {
      "category": "network_services",
      "id": "d2a1802cc9a34e30852f8b33869b2f3c",
      "is_selectable": false,
      "name": "Load Balancing: Monitors and Pools Write",
      "scopes": [
        "com.cloudflare.api.account"
      ]
    },
    {
      "category": "developer_platform",
      "id": "8b47d2786a534c08a1f94ee8f9f599ef",
      "is_selectable": true,
      "name": "Workers KV Storage Read",
      "scopes": [
        "com.cloudflare.api.account"
      ]
    },
    {
      "category": "developer_platform",
      "id": "f7f0eda5697f475c90846e879bab8666",
      "is_selectable": true,
      "name": "Workers KV Storage Write",
      "scopes": [
        "com.cloudflare.api.account"
      ]
    },
    {
      "category": "developer_platform",
      "id": "1a71c399035b4950a1bd1466bbe4f420",
      "is_selectable": true,
      "name": "Workers Scripts Read",
      "scopes": [
        "com.cloudflare.api.account"
      ]
    },
    {
      "category": "developer_platform",
      "id": "e086da7e2179491d91ee5f35b3ca210a",
      "is_selectable": true,
      "name": "Workers Scripts Write",
      "scopes": [
        "com.cloudflare.api.account"
      ]
    }
  ]
}
```

- `errors` (`account-api-tokens-list-permission-groups.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-api-tokens-list-permission-groups.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-api-tokens-list-permission-groups.response.200.errors.message`; string, required)
  - `documentation_url` (`account-api-tokens-list-permission-groups.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-api-tokens-list-permission-groups.response.200.errors.source`; object, optional)
    - `pointer` (`account-api-tokens-list-permission-groups.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-api-tokens-list-permission-groups.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-api-tokens-list-permission-groups.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-api-tokens-list-permission-groups.response.200.messages.message`; string, required)
  - `documentation_url` (`account-api-tokens-list-permission-groups.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-api-tokens-list-permission-groups.response.200.messages.source`; object, optional)
    - `pointer` (`account-api-tokens-list-permission-groups.response.200.messages.source.pointer`; string, optional)
- `success` (`account-api-tokens-list-permission-groups.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`account-api-tokens-list-permission-groups.response.200.result_info`; object, optional)
  - `count` (`account-api-tokens-list-permission-groups.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`account-api-tokens-list-permission-groups.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`account-api-tokens-list-permission-groups.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`account-api-tokens-list-permission-groups.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`account-api-tokens-list-permission-groups.response.200.result`; array of object, optional)
  - example: `[{"category":"account_and_billing","id":"7cf72faf220841aabcfdfab81c43c4f6","is_selectable":true,"name":"Billing Read","scopes":["com.cloudflare.api.account"]},{"category":"network_services","id":"9d24387c6e8544e2bc4024a03991339f","is_selectable":true,"name":"Load Balancing: Monitors and Pools Read","scopes":["com.cloudflare.api.account"]},{"category":"network_services","id":"d2a1802cc9a34e30852f8b33869b2f3c","is_selectable":false,"name":"Load Balancing: Monitors and Pools Write","scopes":["com.cloudflare.api.account"]},{"category":"developer_platform","id":"8b47d2786a534c08a1f94ee8f9f599ef","is_selectable":true,"name":"Workers KV Storage Read","scopes":["com.cloudflare.api.account"]},{"category":"developer_platform","id":"f7f0eda5697f475c90846e879bab8666","is_selectable":true,"name":"Workers KV Storage Write","scopes":["com.cloudflare.api.account"]},{"category":"developer_platform","id":"1a71c399035b4950a1bd1466bbe4f420","is_selectable":true,"name":"Workers Scripts Read","scopes":["com.cloudflare.api.account"]},{"category":"developer_platform","id":"e086da7e2179491d91ee5f35b3ca210a","is_selectable":true,"name":"Workers Scripts Write","scopes":["com.cloudflare.api.account"]}]`
  - `category` (`account-api-tokens-list-permission-groups.response.200.result.category`; string, optional) — Product category that this permission group belongs to.
    - one of `"developer_platform"`, `"ai_and_machine_learning"`, `"dns_and_zones"`, `"app_security"`, `"rules_and_configuration"`, `"cloudflare_one_and_zero_trust"`, `"analytics_and_logs"`, `"network_services"`, `"media"`, `"email_and_messaging"`, `"cache_and_performance"`, `"account_and_billing"`, `"other"`
  - `id` (`account-api-tokens-list-permission-groups.response.200.result.id`; string, optional) — Public ID.
  - `is_selectable` (`account-api-tokens-list-permission-groups.response.200.result.is_selectable`; boolean, optional) — Whether the caller can select this permission group when creating a token.
    - example: `true`
  - `name` (`account-api-tokens-list-permission-groups.response.200.result.name`; string, optional) — Permission Group Name
  - `scopes` (`account-api-tokens-list-permission-groups.response.200.result.scopes`; array of string, optional) — Resources to which the Permission Group is scoped
    - one of `"com.cloudflare.api.account"`, `"com.cloudflare.api.account.zone"`, `"com.cloudflare.api.user"`, `"com.cloudflare.edge.r2.bucket"`

### 4XX

List Account Owned API Token Permission Groups response failure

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

- `errors` (`account-api-tokens-list-permission-groups.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-api-tokens-list-permission-groups.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-api-tokens-list-permission-groups.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-api-tokens-list-permission-groups.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/tokens/permission-groups/methods/list/index.md
