---
title: "Permission Group Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Permission Group Details

Path: API Reference › IAM › Permission Groups

`GET /accounts/{account_id}/iam/permission_groups/{permission_group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/permission_groups/{permission_group_id}`

Get information about a specific permission group in an account.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-permission-group-details.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `permission_group_id` (`account-permission-group-details.path.permission_group_id`; string, required) — Permission Group identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf iam permission-groups get <permission-group-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/permission_groups/$PERMISSION_GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const permissionGroup = await client.iam.permissionGroups.get('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(permissionGroup.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
permission_group = client.iam.permission_groups.get(
    permission_group_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(permission_group.id)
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
  permissionGroup, err := client.IAM.PermissionGroups.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.PermissionGroupGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", permissionGroup.ID)
}

```

### Terraform

```terraform
data "cloudflare_account_permission_group" "example_account_permission_group" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  permission_group_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Permission Group Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "6d7f2f5f5b1d4a0e9081fdc98d432fd1",
    "meta": {
      "label": "load_balancer_admin",
      "scopes": "com.cloudflare.api.account"
    },
    "name": "Load Balancer"
  }
}
```

- `errors` (`account-permission-group-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-permission-group-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-permission-group-details.response.200.errors.message`; string, required)
  - `documentation_url` (`account-permission-group-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-permission-group-details.response.200.errors.source`; object, optional)
    - `pointer` (`account-permission-group-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-permission-group-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-permission-group-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-permission-group-details.response.200.messages.message`; string, required)
  - `documentation_url` (`account-permission-group-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-permission-group-details.response.200.messages.source`; object, optional)
    - `pointer` (`account-permission-group-details.response.200.messages.source.pointer`; string, optional)
- `success` (`account-permission-group-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-permission-group-details.response.200.result`; object, optional) — A named group of permissions that map to a group of operations against resources.
  - `id` (`account-permission-group-details.response.200.result.id`; string, required) — Identifier of the permission group.
    - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
  - `meta` (`account-permission-group-details.response.200.result.meta`; object, optional) — Attributes associated to the permission group.
    - example: `{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"}`
    - `category` (`account-permission-group-details.response.200.result.meta.category`; string, optional) — A category used to group permission groups.
    - `deprecated` (`account-permission-group-details.response.200.result.meta.deprecated`; string, optional) — Indicates whether the permission group is deprecated.
    - `description` (`account-permission-group-details.response.200.result.meta.description`; string, optional) — Additional information about the permission group.
    - `editable` (`account-permission-group-details.response.200.result.meta.editable`; string, optional) — Indicates whether the permission group can be edited.
    - `eol_at` (`account-permission-group-details.response.200.result.meta.eol_at`; string, optional) — The planned end-of-life date and time, when provided.
      - format: `date-time`
    - `label` (`account-permission-group-details.response.200.result.meta.label`; string, optional) — A label identifying the permission group.
    - `scopes` (`account-permission-group-details.response.200.result.meta.scopes`; string, optional) — The scope associated with the permission group.
    - `visibility` (`account-permission-group-details.response.200.result.meta.visibility`; string, optional) — Indicates the permission group's availability or visibility.
  - `name` (`account-permission-group-details.response.200.result.name`; string, optional) — Name of the permission group.
    - example: `"Load Balancer"`

### 4XX

Permission Group Details response failure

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

- `errors` (`account-permission-group-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-permission-group-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-permission-group-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-permission-group-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/permission-groups/methods/get/index.md
