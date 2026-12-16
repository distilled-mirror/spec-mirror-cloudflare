---
title: "Account Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Account Details

Path: API Reference › Accounts

`GET /accounts/{account_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}`

Get information about a specific account that you are a member of.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`, `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Account Abuse Protection PII Read`, `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Account Security Center Insights Write`, `Account Security Center Insights Read`, `Auto Rag Write Run Engine`, `Trust and Safety Write`, `Trust and Safety Read`, `DNS View Write`, `DNS View Read`, `SCIM Provisioning`, `Load Balancers Account Write`, `Load Balancers Account Read`, `Zero Trust: PII Read`, `DDoS Botnet Feed Write`, `DDoS Botnet Feed Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`, `DDoS Protection Write`, `DDoS Protection Read`, `Workers Tail Read`, `Workers KV Storage Write`, `Workers KV Storage Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`, `Account Firewall Access Rules Write`, `Account Firewall Access Rules Read`, `DNS Firewall Write`, `DNS Firewall Read`, `Billing Write`, `Billing Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`accounts-account-details.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf accounts get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const account = await client.accounts.get({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(account.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
account = client.accounts.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  account, err := client.Accounts.Get(context.TODO(), accounts.AccountGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

data "cloudflare_account" "example_account" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Account Details response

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

- `errors` (`accounts-account-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`accounts-account-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-account-details.response.200.errors.message`; string, required)
  - `documentation_url` (`accounts-account-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`accounts-account-details.response.200.errors.source`; object, optional)
    - `pointer` (`accounts-account-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`accounts-account-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`accounts-account-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-account-details.response.200.messages.message`; string, required)
  - `documentation_url` (`accounts-account-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`accounts-account-details.response.200.messages.source`; object, optional)
    - `pointer` (`accounts-account-details.response.200.messages.source.pointer`; string, optional)
- `success` (`accounts-account-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`accounts-account-details.response.200.result`; object, optional)
  - `id` (`accounts-account-details.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`accounts-account-details.response.200.result.name`; string, required) — Account name. When creating or updating an account, the name is limited to 65 UTF-8 bytes.
    - example: `"Demo Account"`
  - `type` (`accounts-account-details.response.200.result.type`; unknown, required)
    - one of `"standard"`, `"enterprise"`
  - `created_on` (`accounts-account-details.response.200.result.created_on`; string, optional) — Timestamp for the creation of the account
    - format: `date-time` · example: `"2014-03-01T12:21:02.0000Z"`
  - `legacy_flags` (`accounts-account-details.response.200.result.legacy_flags`; object, optional) — Legacy account flags.
    - `enterprise_zone_quota` (`accounts-account-details.response.200.result.legacy_flags.enterprise_zone_quota`; object, optional) — Enterprise zone quota for standard and enterprise accounts. Accounts without a quota have a maximum of 0.
      - `available` (`accounts-account-details.response.200.result.legacy_flags.enterprise_zone_quota.available`; integer, optional) — Number of additional Enterprise zones available. Returns 0 if the quota is not allocated or is exhausted.
        - example: `168`
      - `current` (`accounts-account-details.response.200.result.legacy_flags.enterprise_zone_quota.current`; integer, optional) — Current number of Enterprise zones.
        - example: `82`
      - `maximum` (`accounts-account-details.response.200.result.legacy_flags.enterprise_zone_quota.maximum`; integer, optional) — Maximum number of Enterprise zones allowed.
        - example: `250`
  - `managed_by` (`accounts-account-details.response.200.result.managed_by`; object, optional) — Parent container details
    - `parent_org_id` (`accounts-account-details.response.200.result.managed_by.parent_org_id`; string, optional) — ID of the parent Organization, if one exists
      - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
    - `parent_org_name` (`accounts-account-details.response.200.result.managed_by.parent_org_name`; string, optional) — Name of the parent Organization, if one exists
      - example: `"Demo Parent Organization"`
    - `root_org_id` (`accounts-account-details.response.200.result.managed_by.root_org_id`; string, optional) — ID of the root Organization, if one exists
      - maxLength: `32` · example: `"46f0a1ce86ec3d91fae00db3b8b48cee"`
    - `should_display_parent_orgs` (`accounts-account-details.response.200.result.managed_by.should_display_parent_orgs`; boolean, optional) — Indicates whether the parent Organization hierarchy should be displayed
      - example: `true`
  - `settings` (`accounts-account-details.response.200.result.settings`; object, optional) — Account settings
    - `abuse_contact_email` (`accounts-account-details.response.200.result.settings.abuse_contact_email`; string, optional) — Sets an abuse contact email to notify for abuse reports.
    - `enforce_twofactor` (`accounts-account-details.response.200.result.settings.enforce_twofactor`; boolean, optional) — Indicates whether membership in this account requires that Two-Factor Authentication is enabled
      - default: `false`

### 4XX

Account Details response failure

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

- `errors` (`accounts-account-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`accounts-account-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`accounts-account-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`accounts-account-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/methods/get/index.md
