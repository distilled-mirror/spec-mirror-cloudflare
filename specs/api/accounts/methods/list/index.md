---
title: "List Accounts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Accounts

Path: API Reference › Accounts

`GET /accounts`

URL: `https://api.cloudflare.com/client/v4/accounts`

List all accounts you have ownership or verified access to.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `name` (`accounts-list-accounts.query.name`; string, optional) — Name of the account.
  - example: `"example.com"`
- `page` (`accounts-list-accounts.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`accounts-list-accounts.query.per_page`; number, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `direction` (`accounts-list-accounts.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"` · example: `"desc"`

## Code samples

### cf CLI

```cf
cf accounts list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const account of client.accounts.list()) {
  console.log(account.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.accounts.list()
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
  page, err := client.Accounts.List(context.TODO(), accounts.AccountListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_account" "example_account" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

data "cloudflare_accounts" "example_accounts" {
  direction = "desc"
  name = "example.com"
}
```

## Responses

### 200

List Accounts response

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
  ]
}
```

- `errors` (`accounts-list-accounts.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`accounts-list-accounts.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-list-accounts.response.200.errors.message`; string, required)
  - `documentation_url` (`accounts-list-accounts.response.200.errors.documentation_url`; string, optional)
  - `source` (`accounts-list-accounts.response.200.errors.source`; object, optional)
    - `pointer` (`accounts-list-accounts.response.200.errors.source.pointer`; string, optional)
- `messages` (`accounts-list-accounts.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`accounts-list-accounts.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-list-accounts.response.200.messages.message`; string, required)
  - `documentation_url` (`accounts-list-accounts.response.200.messages.documentation_url`; string, optional)
  - `source` (`accounts-list-accounts.response.200.messages.source`; object, optional)
    - `pointer` (`accounts-list-accounts.response.200.messages.source.pointer`; string, optional)
- `success` (`accounts-list-accounts.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`accounts-list-accounts.response.200.result_info`; object, optional)
  - `count` (`accounts-list-accounts.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`accounts-list-accounts.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`accounts-list-accounts.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`accounts-list-accounts.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`accounts-list-accounts.response.200.result`; array of object, optional)
  - `id` (`accounts-list-accounts.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`accounts-list-accounts.response.200.result.name`; string, required) — Account name. When creating or updating an account, the name is limited to 65 UTF-8 bytes.
    - example: `"Demo Account"`
  - `type` (`accounts-list-accounts.response.200.result.type`; unknown, required)
    - one of `"standard"`, `"enterprise"`
  - `created_on` (`accounts-list-accounts.response.200.result.created_on`; string, optional) — Timestamp for the creation of the account
    - format: `date-time` · example: `"2014-03-01T12:21:02.0000Z"`
  - `legacy_flags` (`accounts-list-accounts.response.200.result.legacy_flags`; object, optional) — Legacy account flags.
    - `enterprise_zone_quota` (`accounts-list-accounts.response.200.result.legacy_flags.enterprise_zone_quota`; object, optional) — Enterprise zone quota for standard and enterprise accounts. Accounts without a quota have a maximum of 0.
      - `available` (`accounts-list-accounts.response.200.result.legacy_flags.enterprise_zone_quota.available`; integer, optional) — Number of additional Enterprise zones available. Returns 0 if the quota is not allocated or is exhausted.
        - example: `168`
      - `current` (`accounts-list-accounts.response.200.result.legacy_flags.enterprise_zone_quota.current`; integer, optional) — Current number of Enterprise zones.
        - example: `82`
      - `maximum` (`accounts-list-accounts.response.200.result.legacy_flags.enterprise_zone_quota.maximum`; integer, optional) — Maximum number of Enterprise zones allowed.
        - example: `250`
  - `managed_by` (`accounts-list-accounts.response.200.result.managed_by`; object, optional) — Parent container details
    - `parent_org_id` (`accounts-list-accounts.response.200.result.managed_by.parent_org_id`; string, optional) — ID of the parent Organization, if one exists
      - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
    - `parent_org_name` (`accounts-list-accounts.response.200.result.managed_by.parent_org_name`; string, optional) — Name of the parent Organization, if one exists
      - example: `"Demo Parent Organization"`
    - `root_org_id` (`accounts-list-accounts.response.200.result.managed_by.root_org_id`; string, optional) — ID of the root Organization, if one exists
      - maxLength: `32` · example: `"46f0a1ce86ec3d91fae00db3b8b48cee"`
    - `should_display_parent_orgs` (`accounts-list-accounts.response.200.result.managed_by.should_display_parent_orgs`; boolean, optional) — Indicates whether the parent Organization hierarchy should be displayed
      - example: `true`
  - `settings` (`accounts-list-accounts.response.200.result.settings`; object, optional) — Account settings
    - `abuse_contact_email` (`accounts-list-accounts.response.200.result.settings.abuse_contact_email`; string, optional) — Sets an abuse contact email to notify for abuse reports.
    - `enforce_twofactor` (`accounts-list-accounts.response.200.result.settings.enforce_twofactor`; boolean, optional) — Indicates whether membership in this account requires that Two-Factor Authentication is enabled
      - default: `false`

### 4XX

List Accounts response failure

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

- `errors` (`accounts-list-accounts.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`accounts-list-accounts.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`accounts-list-accounts.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`accounts-list-accounts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/methods/list/index.md
