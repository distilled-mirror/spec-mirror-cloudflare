---
title: "Update Account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Account

Path: API Reference › Accounts

`PUT /accounts/{account_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}`

Update an existing account. Account names are limited to 65 UTF-8 bytes.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`accounts-update-account.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Request body

_Required._

- `id` (`accounts-update-account.id`; string, required) — Identifier
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `name` (`accounts-update-account.name`; string, required) — Account name. When creating or updating an account, the name is limited to 65 UTF-8 bytes.
  - example: `"Demo Account"`
- `managed_by` (`accounts-update-account.managed_by`; object, optional) — Parent container details
- `settings` (`accounts-update-account.settings`; object, optional) — Account settings
  - `abuse_contact_email` (`accounts-update-account.settings.abuse_contact_email`; string, optional) — Sets an abuse contact email to notify for abuse reports.
  - `enforce_twofactor` (`accounts-update-account.settings.enforce_twofactor`; boolean, optional) — Indicates whether membership in this account requires that Two-Factor Authentication is enabled
    - default: `false`

## Example request

```json
{
  "id": "023e105f4ecef8ad9ca31a8372d0c353",
  "managed_by": {},
  "name": "Demo Account",
  "settings": {
    "abuse_contact_email": "string",
    "enforce_twofactor": false
  }
}
```

## Code samples

### cf CLI

```cf
cf accounts update \
    --id <id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":"023e105f4ecef8ad9ca31a8372d0c353","name":"Demo Account","type":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const account = await client.accounts.update({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'Demo Account',
});

console.log(account.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
account = client.accounts.update(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    id="023e105f4ecef8ad9ca31a8372d0c353",
    name="Demo Account",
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
  account, err := client.Accounts.Update(context.TODO(), accounts.AccountUpdateParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Account: accounts.AccountParam{
      ID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Name: cloudflare.F("Demo Account"),
    },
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

Update Account response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2014-03-01T12:21:02.0000Z",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "legacy_flags": {
      "enterprise_zone_quota": {
        "available": 168,
        "current": 82,
        "maximum": 250
      }
    },
    "managed_by": {
      "parent_org_id": "4536bcfad5faccb111b47003c79917fa",
      "parent_org_name": "Demo Parent Organization",
      "root_org_id": "46f0a1ce86ec3d91fae00db3b8b48cee",
      "should_display_parent_orgs": true
    },
    "name": "Demo Account",
    "settings": {
      "abuse_contact_email": "string",
      "enforce_twofactor": false
    },
    "type": "standard"
  }
}
```

- `errors` (`accounts-update-account.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`accounts-update-account.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-update-account.response.200.errors.message`; string, required)
  - `documentation_url` (`accounts-update-account.response.200.errors.documentation_url`; string, optional)
  - `source` (`accounts-update-account.response.200.errors.source`; object, optional)
    - `pointer` (`accounts-update-account.response.200.errors.source.pointer`; string, optional)
- `messages` (`accounts-update-account.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`accounts-update-account.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-update-account.response.200.messages.message`; string, required)
  - `documentation_url` (`accounts-update-account.response.200.messages.documentation_url`; string, optional)
  - `source` (`accounts-update-account.response.200.messages.source`; object, optional)
    - `pointer` (`accounts-update-account.response.200.messages.source.pointer`; string, optional)
- `success` (`accounts-update-account.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`accounts-update-account.response.200.result`; object, optional)
  - `id` (`accounts-update-account.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`accounts-update-account.response.200.result.name`; string, required) — Account name. When creating or updating an account, the name is limited to 65 UTF-8 bytes.
    - example: `"Demo Account"`
  - `type` (`accounts-update-account.response.200.result.type`; unknown, required)
    - one of `"standard"`, `"enterprise"`
  - `created_on` (`accounts-update-account.response.200.result.created_on`; string, optional) — Timestamp for the creation of the account
    - format: `date-time` · example: `"2014-03-01T12:21:02.0000Z"`
  - `legacy_flags` (`accounts-update-account.response.200.result.legacy_flags`; object, optional) — Legacy account flags.
    - `enterprise_zone_quota` (`accounts-update-account.response.200.result.legacy_flags.enterprise_zone_quota`; object, optional) — Enterprise zone quota for standard and enterprise accounts. Accounts without a quota have a maximum of 0.
      - `available` (`accounts-update-account.response.200.result.legacy_flags.enterprise_zone_quota.available`; integer, optional) — Number of additional Enterprise zones available. Returns 0 if the quota is not allocated or is exhausted.
        - example: `168`
      - `current` (`accounts-update-account.response.200.result.legacy_flags.enterprise_zone_quota.current`; integer, optional) — Current number of Enterprise zones.
        - example: `82`
      - `maximum` (`accounts-update-account.response.200.result.legacy_flags.enterprise_zone_quota.maximum`; integer, optional) — Maximum number of Enterprise zones allowed.
        - example: `250`
  - `managed_by` (`accounts-update-account.response.200.result.managed_by`; object, optional) — Parent container details
    - `parent_org_id` (`accounts-update-account.response.200.result.managed_by.parent_org_id`; string, optional) — ID of the parent Organization, if one exists
      - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
    - `parent_org_name` (`accounts-update-account.response.200.result.managed_by.parent_org_name`; string, optional) — Name of the parent Organization, if one exists
      - example: `"Demo Parent Organization"`
    - `root_org_id` (`accounts-update-account.response.200.result.managed_by.root_org_id`; string, optional) — ID of the root Organization, if one exists
      - maxLength: `32` · example: `"46f0a1ce86ec3d91fae00db3b8b48cee"`
    - `should_display_parent_orgs` (`accounts-update-account.response.200.result.managed_by.should_display_parent_orgs`; boolean, optional) — Indicates whether the parent Organization hierarchy should be displayed
      - example: `true`
  - `settings` (`accounts-update-account.response.200.result.settings`; object, optional) — Account settings
    - `abuse_contact_email` (`accounts-update-account.response.200.result.settings.abuse_contact_email`; string, optional) — Sets an abuse contact email to notify for abuse reports.
    - `enforce_twofactor` (`accounts-update-account.response.200.result.settings.enforce_twofactor`; boolean, optional) — Indicates whether membership in this account requires that Two-Factor Authentication is enabled
      - default: `false`

### 4XX

Update Account response failure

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

- `errors` (`accounts-update-account.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`accounts-update-account.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`accounts-update-account.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`accounts-update-account.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/methods/update/index.md
