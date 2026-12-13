---
title: "List Roles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Roles

> **Deprecated.**

Path: API Reference › Accounts › Roles

`GET /accounts/{account_id}/roles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/roles`

Get all available roles for an account.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-roles-list-roles.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `page` (`account-roles-list-roles.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`account-roles-list-roles.query.per_page`; number, optional) — Number of roles per page.
  - maximum: `50` · minimum: `5` · default: `20`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/roles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const role of client.accounts.roles.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(role.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.accounts.roles.list(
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
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Accounts.Roles.List(context.TODO(), accounts.RoleListParams{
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
data "cloudflare_account_roles" "example_account_roles" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Roles response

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
      "description": "Administrative access to the entire Account",
      "id": "3536bcfad5faccb999b47003c79917fb",
      "name": "Account Administrator",
      "permissions": {
        "analytics": {
          "read": true,
          "write": false
        },
        "zones": {
          "read": true,
          "write": true
        }
      }
    }
  ]
}
```

- `errors` (`account-roles-list-roles.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-roles-list-roles.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-roles-list-roles.response.200.errors.message`; string, required)
  - `documentation_url` (`account-roles-list-roles.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-roles-list-roles.response.200.errors.source`; object, optional)
    - `pointer` (`account-roles-list-roles.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-roles-list-roles.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-roles-list-roles.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-roles-list-roles.response.200.messages.message`; string, required)
  - `documentation_url` (`account-roles-list-roles.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-roles-list-roles.response.200.messages.source`; object, optional)
    - `pointer` (`account-roles-list-roles.response.200.messages.source.pointer`; string, optional)
- `success` (`account-roles-list-roles.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`account-roles-list-roles.response.200.result_info`; object, optional)
  - `count` (`account-roles-list-roles.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`account-roles-list-roles.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`account-roles-list-roles.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`account-roles-list-roles.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`account-roles-list-roles.response.200.result`; array of object, optional)
  - `description` (`account-roles-list-roles.response.200.result.description`; string, required) — Description of role's permissions.
    - example: `"Administrative access to the entire Account"`
  - `id` (`account-roles-list-roles.response.200.result.id`; string, required) — Role identifier tag.
    - maxLength: `32` · example: `"3536bcfad5faccb999b47003c79917fb"`
  - `name` (`account-roles-list-roles.response.200.result.name`; string, required) — Role name.
    - maxLength: `120` · example: `"Account Administrator"`
  - `permissions` (`account-roles-list-roles.response.200.result.permissions`; object, required)
    - example: `{"analytics":{"read":true,"write":false},"zones":{"read":true,"write":true}}`
    - `analytics` (`account-roles-list-roles.response.200.result.permissions.analytics`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.analytics.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.analytics.write`; boolean, optional)
        - example: `true`
    - `billing` (`account-roles-list-roles.response.200.result.permissions.billing`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.billing.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.billing.write`; boolean, optional)
        - example: `true`
    - `cache_purge` (`account-roles-list-roles.response.200.result.permissions.cache_purge`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.cache_purge.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.cache_purge.write`; boolean, optional)
        - example: `true`
    - `dns` (`account-roles-list-roles.response.200.result.permissions.dns`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.dns.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.dns.write`; boolean, optional)
        - example: `true`
    - `dns_records` (`account-roles-list-roles.response.200.result.permissions.dns_records`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.dns_records.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.dns_records.write`; boolean, optional)
        - example: `true`
    - `lb` (`account-roles-list-roles.response.200.result.permissions.lb`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.lb.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.lb.write`; boolean, optional)
        - example: `true`
    - `logs` (`account-roles-list-roles.response.200.result.permissions.logs`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.logs.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.logs.write`; boolean, optional)
        - example: `true`
    - `organization` (`account-roles-list-roles.response.200.result.permissions.organization`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.organization.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.organization.write`; boolean, optional)
        - example: `true`
    - `ssl` (`account-roles-list-roles.response.200.result.permissions.ssl`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.ssl.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.ssl.write`; boolean, optional)
        - example: `true`
    - `waf` (`account-roles-list-roles.response.200.result.permissions.waf`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.waf.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.waf.write`; boolean, optional)
        - example: `true`
    - `zone_settings` (`account-roles-list-roles.response.200.result.permissions.zone_settings`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.zone_settings.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.zone_settings.write`; boolean, optional)
        - example: `true`
    - `zones` (`account-roles-list-roles.response.200.result.permissions.zones`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-list-roles.response.200.result.permissions.zones.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-list-roles.response.200.result.permissions.zones.write`; boolean, optional)
        - example: `true`

### 4XX

List Roles response failure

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

- `errors` (`account-roles-list-roles.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-roles-list-roles.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-roles-list-roles.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-roles-list-roles.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/roles/methods/list/index.md
