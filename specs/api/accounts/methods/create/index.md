---
title: "Create an Account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an Account

Path: API Reference › Accounts

`POST /accounts`

URL: `https://api.cloudflare.com/client/v4/accounts`

Create an Account. To create the Account within an Organization, provide `unit.id` and omit `standalone`. To create a standalone Free Account, provide `standalone: true` and omit `unit`. Providing both fields is invalid. If you omit both fields, Cloudflare can determine the destination only when the User is an administrator of exactly one Organization. Cloudflare creates the Account in that Organization; otherwise, the request returns an error. Account names are limited to 65 UTF-8 bytes.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Header parameters

- `Idempotency-Key` (`account-creation.header.Idempotency-Key`; string, optional) — Optional key that identifies an Account-creation request. Free Account creation can require exactly one valid key, so API clients should send a key with every Account-creation request. Reuse the same key when retrying the same request.
  - maxLength: `128` · minLength: `1`

## Request body

_Required._

Parameters for account creation

- `name` (`account-creation.name`; string, required) — Account name, limited to 65 UTF-8 bytes.
- `standalone` (`account-creation.standalone`; boolean, optional) — Set to `true` and omit `unit` to create a standalone Free Account. If provided, this field must be `true`.
  - one of `true`
- `type` (`account-creation.type`; unknown, optional) — The type of Account to create. Use `enterprise` only with a `unit` in an Organization that is entitled to create Enterprise Accounts; otherwise the request is rejected. Standalone Accounts must be `standard`. The type cannot be changed after the Account is created.
  - one of `"standard"`, `"enterprise"` · default: `"standard"` · example: `"standard"`
- `unit` (`account-creation.unit`; object, optional) — Information related to the tenant unit. Provide its ID and omit `standalone` to create the Account within an Organization. See https://developers.cloudflare.com/tenant/how-to/manage-accounts/.
  - `id` (`account-creation.unit.id`; string, optional) — Tenant unit ID
    - example: `"f267e341f3dd4697bd3b9f71dd96247f"`

## Example request

```json
{
  "name": "string",
  "standalone": true,
  "type": "standard",
  "unit": {
    "id": "f267e341f3dd4697bd3b9f71dd96247f"
  }
}
```

## Code samples

### cf CLI

```cf
cf accounts create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const account = await client.accounts.create({ name: 'name' });

console.log(account.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
account = client.accounts.create(
    name="name",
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
  account, err := client.Accounts.New(context.TODO(), accounts.AccountNewParams{
    Name: cloudflare.F("name"),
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

Account Creation Success Response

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

- `errors` (`account-creation.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-creation.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-creation.response.200.errors.message`; string, required)
  - `documentation_url` (`account-creation.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-creation.response.200.errors.source`; object, optional)
    - `pointer` (`account-creation.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-creation.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-creation.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-creation.response.200.messages.message`; string, required)
  - `documentation_url` (`account-creation.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-creation.response.200.messages.source`; object, optional)
    - `pointer` (`account-creation.response.200.messages.source.pointer`; string, optional)
- `success` (`account-creation.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-creation.response.200.result`; object, optional)
  - `id` (`account-creation.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`account-creation.response.200.result.name`; string, required) — Account name. When creating or updating an account, the name is limited to 65 UTF-8 bytes.
    - example: `"Demo Account"`
  - `type` (`account-creation.response.200.result.type`; unknown, required)
    - one of `"standard"`, `"enterprise"`
  - `created_on` (`account-creation.response.200.result.created_on`; string, optional) — Timestamp for the creation of the account
    - format: `date-time` · example: `"2014-03-01T12:21:02.0000Z"`
  - `legacy_flags` (`account-creation.response.200.result.legacy_flags`; object, optional) — Legacy account flags.
    - `enterprise_zone_quota` (`account-creation.response.200.result.legacy_flags.enterprise_zone_quota`; object, optional) — Enterprise zone quota for standard and enterprise accounts. Accounts without a quota have a maximum of 0.
      - `available` (`account-creation.response.200.result.legacy_flags.enterprise_zone_quota.available`; integer, optional) — Number of additional Enterprise zones available. Returns 0 if the quota is not allocated or is exhausted.
        - example: `168`
      - `current` (`account-creation.response.200.result.legacy_flags.enterprise_zone_quota.current`; integer, optional) — Current number of Enterprise zones.
        - example: `82`
      - `maximum` (`account-creation.response.200.result.legacy_flags.enterprise_zone_quota.maximum`; integer, optional) — Maximum number of Enterprise zones allowed.
        - example: `250`
  - `managed_by` (`account-creation.response.200.result.managed_by`; object, optional) — Parent container details
    - `parent_org_id` (`account-creation.response.200.result.managed_by.parent_org_id`; string, optional) — ID of the parent Organization, if one exists
      - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
    - `parent_org_name` (`account-creation.response.200.result.managed_by.parent_org_name`; string, optional) — Name of the parent Organization, if one exists
      - example: `"Demo Parent Organization"`
    - `root_org_id` (`account-creation.response.200.result.managed_by.root_org_id`; string, optional) — ID of the root Organization, if one exists
      - maxLength: `32` · example: `"46f0a1ce86ec3d91fae00db3b8b48cee"`
    - `should_display_parent_orgs` (`account-creation.response.200.result.managed_by.should_display_parent_orgs`; boolean, optional) — Indicates whether the parent Organization hierarchy should be displayed
      - example: `true`
  - `settings` (`account-creation.response.200.result.settings`; object, optional) — Account settings
    - `abuse_contact_email` (`account-creation.response.200.result.settings.abuse_contact_email`; string, optional) — Sets an abuse contact email to notify for abuse reports.
    - `enforce_twofactor` (`account-creation.response.200.result.settings.enforce_twofactor`; boolean, optional) — Indicates whether membership in this account requires that Two-Factor Authentication is enabled
      - default: `false`

### 4XX

Account Creation Failure Response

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

- `errors` (`account-creation.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-creation.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-creation.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-creation.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/methods/create/index.md
