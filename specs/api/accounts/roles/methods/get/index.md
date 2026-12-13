---
title: "Role Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Role Details

> **Deprecated.**

Path: API Reference › Accounts › Roles

`GET /accounts/{account_id}/roles/{role_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/roles/{role_id}`

Get information about a specific role for an account.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `role_id` (`account-roles-role-details.path.role_id`; string, required) — Role identifier tag.
  - maxLength: `32` · example: `"3536bcfad5faccb999b47003c79917fb"`
- `account_id` (`account-roles-role-details.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/roles/$ROLE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const role = await client.accounts.roles.get('3536bcfad5faccb999b47003c79917fb', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(role.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
role = client.accounts.roles.get(
    role_id="3536bcfad5faccb999b47003c79917fb",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(role.id)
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
  role, err := client.Accounts.Roles.Get(
    context.TODO(),
    "3536bcfad5faccb999b47003c79917fb",
    accounts.RoleGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", role.ID)
}

```

### Terraform

```terraform
data "cloudflare_account_role" "example_account_role" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  role_id = "3536bcfad5faccb999b47003c79917fb"
}
```

## Responses

### 200

Role Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`account-roles-role-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-roles-role-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-roles-role-details.response.200.errors.message`; string, required)
  - `documentation_url` (`account-roles-role-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-roles-role-details.response.200.errors.source`; object, optional)
    - `pointer` (`account-roles-role-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-roles-role-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-roles-role-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-roles-role-details.response.200.messages.message`; string, required)
  - `documentation_url` (`account-roles-role-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-roles-role-details.response.200.messages.source`; object, optional)
    - `pointer` (`account-roles-role-details.response.200.messages.source.pointer`; string, optional)
- `success` (`account-roles-role-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-roles-role-details.response.200.result`; object, optional)
  - `description` (`account-roles-role-details.response.200.result.description`; string, required) — Description of role's permissions.
    - example: `"Administrative access to the entire Account"`
  - `id` (`account-roles-role-details.response.200.result.id`; string, required) — Role identifier tag.
    - maxLength: `32` · example: `"3536bcfad5faccb999b47003c79917fb"`
  - `name` (`account-roles-role-details.response.200.result.name`; string, required) — Role name.
    - maxLength: `120` · example: `"Account Administrator"`
  - `permissions` (`account-roles-role-details.response.200.result.permissions`; object, required)
    - example: `{"analytics":{"read":true,"write":false},"zones":{"read":true,"write":true}}`
    - `analytics` (`account-roles-role-details.response.200.result.permissions.analytics`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.analytics.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.analytics.write`; boolean, optional)
        - example: `true`
    - `billing` (`account-roles-role-details.response.200.result.permissions.billing`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.billing.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.billing.write`; boolean, optional)
        - example: `true`
    - `cache_purge` (`account-roles-role-details.response.200.result.permissions.cache_purge`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.cache_purge.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.cache_purge.write`; boolean, optional)
        - example: `true`
    - `dns` (`account-roles-role-details.response.200.result.permissions.dns`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.dns.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.dns.write`; boolean, optional)
        - example: `true`
    - `dns_records` (`account-roles-role-details.response.200.result.permissions.dns_records`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.dns_records.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.dns_records.write`; boolean, optional)
        - example: `true`
    - `lb` (`account-roles-role-details.response.200.result.permissions.lb`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.lb.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.lb.write`; boolean, optional)
        - example: `true`
    - `logs` (`account-roles-role-details.response.200.result.permissions.logs`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.logs.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.logs.write`; boolean, optional)
        - example: `true`
    - `organization` (`account-roles-role-details.response.200.result.permissions.organization`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.organization.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.organization.write`; boolean, optional)
        - example: `true`
    - `ssl` (`account-roles-role-details.response.200.result.permissions.ssl`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.ssl.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.ssl.write`; boolean, optional)
        - example: `true`
    - `waf` (`account-roles-role-details.response.200.result.permissions.waf`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.waf.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.waf.write`; boolean, optional)
        - example: `true`
    - `zone_settings` (`account-roles-role-details.response.200.result.permissions.zone_settings`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.zone_settings.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.zone_settings.write`; boolean, optional)
        - example: `true`
    - `zones` (`account-roles-role-details.response.200.result.permissions.zones`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`account-roles-role-details.response.200.result.permissions.zones.read`; boolean, optional)
        - example: `true`
      - `write` (`account-roles-role-details.response.200.result.permissions.zones.write`; boolean, optional)
        - example: `true`

### 4XX

Role Details response failure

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

- `errors` (`account-roles-role-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-roles-role-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-roles-role-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-roles-role-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/roles/methods/get/index.md
