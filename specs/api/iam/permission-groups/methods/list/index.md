---
title: "List Account Permission Groups"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Account Permission Groups

Path: API Reference › IAM › Permission Groups

`GET /accounts/{account_id}/iam/permission_groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/permission_groups`

List all the permissions groups for an account.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-permission-group-list.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `id` (`account-permission-group-list.query.id`; string, optional) — ID of the permission group to be fetched.
  - maxLength: `32` · minLength: `32` · example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
- `name` (`account-permission-group-list.query.name`; string, optional) — Name of the permission group to be fetched.
  - example: `"NameOfThePermissionGroup"`
- `label` (`account-permission-group-list.query.label`; string, optional) — Label of the permission group to be fetched.
  - example: `"labelOfThePermissionGroup"`
- `page` (`account-permission-group-list.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`account-permission-group-list.query.per_page`; number, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`

## Code samples

### cf CLI

```cf
cf iam permission-groups list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/permission_groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const permissionGroupListResponse of client.iam.permissionGroups.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(permissionGroupListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.iam.permission_groups.list(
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
  page, err := client.IAM.PermissionGroups.List(context.TODO(), iam.PermissionGroupListParams{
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
data "cloudflare_account_permission_groups" "example_account_permission_groups" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "6d7f2f5f5b1d4a0e9081fdc98d432fd1"
  label = "labelOfThePermissionGroup"
  name = "NameOfThePermissionGroup"
}
```

## Responses

### 200

List Permission Groups response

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
      "id": "c8fed203ed3043cba015a93ad1616f1f",
      "meta": {
        "label": "load_balancer_admin",
        "scopes": "com.cloudflare.api.account"
      },
      "name": "Zone Read"
    },
    {
      "id": "82e64a83756745bbbb1c9c2701bf816b",
      "meta": {
        "label": "fbm_user",
        "scopes": "com.cloudflare.api.account"
      },
      "name": "Magic Network Monitoring"
    }
  ]
}
```

- `errors` (`account-permission-group-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-permission-group-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-permission-group-list.response.200.errors.message`; string, required)
  - `documentation_url` (`account-permission-group-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-permission-group-list.response.200.errors.source`; object, optional)
    - `pointer` (`account-permission-group-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-permission-group-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-permission-group-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-permission-group-list.response.200.messages.message`; string, required)
  - `documentation_url` (`account-permission-group-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-permission-group-list.response.200.messages.source`; object, optional)
    - `pointer` (`account-permission-group-list.response.200.messages.source.pointer`; string, optional)
- `success` (`account-permission-group-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`account-permission-group-list.response.200.result_info`; object, optional)
  - `count` (`account-permission-group-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`account-permission-group-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`account-permission-group-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`account-permission-group-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`account-permission-group-list.response.200.result`; array of object, optional) — A set of permission groups that are specified to the policy.
  - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f","meta":{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"},"name":"Zone Read"},{"id":"82e64a83756745bbbb1c9c2701bf816b","meta":{"label":"fbm_user","scopes":"com.cloudflare.api.account"},"name":"Magic Network Monitoring"}]`
  - `id` (`account-permission-group-list.response.200.result.id`; string, required) — Identifier of the permission group.
    - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
  - `meta` (`account-permission-group-list.response.200.result.meta`; object, optional) — Attributes associated to the permission group.
    - example: `{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"}`
    - `category` (`account-permission-group-list.response.200.result.meta.category`; string, optional) — A category used to group permission groups.
    - `deprecated` (`account-permission-group-list.response.200.result.meta.deprecated`; string, optional) — Indicates whether the permission group is deprecated.
    - `description` (`account-permission-group-list.response.200.result.meta.description`; string, optional) — Additional information about the permission group.
    - `editable` (`account-permission-group-list.response.200.result.meta.editable`; string, optional) — Indicates whether the permission group can be edited.
    - `eol_at` (`account-permission-group-list.response.200.result.meta.eol_at`; string, optional) — The planned end-of-life date and time, when provided.
      - format: `date-time`
    - `label` (`account-permission-group-list.response.200.result.meta.label`; string, optional) — A label identifying the permission group.
    - `scopes` (`account-permission-group-list.response.200.result.meta.scopes`; string, optional) — The scope associated with the permission group.
    - `visibility` (`account-permission-group-list.response.200.result.meta.visibility`; string, optional) — Indicates the permission group's availability or visibility.
  - `name` (`account-permission-group-list.response.200.result.name`; string, optional) — Name of the permission group.
    - example: `"Load Balancer"`

### 4XX

List Permission Groups response failure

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

- `errors` (`account-permission-group-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-permission-group-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-permission-group-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-permission-group-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/permission-groups/methods/list/index.md
