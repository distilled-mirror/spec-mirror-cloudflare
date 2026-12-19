---
title: "List tenant accounts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tenant accounts

Path: API Reference › Tenants › Accounts

`GET /tenants/{tenant_id}/accounts`

URL: `https://api.cloudflare.com/client/v4/tenants/{tenant_id}/accounts`

Lists all Cloudflare accounts across this tenant's hierarchy using the legacy Account
response shape. Use `GET /organizations/{organization_id}/accounts` to list accounts
immediately attached to a specific Organization (or, with `include_descendants=true`,
attached anywhere in its subtree) using the modern Account response shape.
`include_descendants` does not apply to this endpoint.
Use `page_token` and `page_size` for cursor pagination.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `tenant_id` (`Tenants_listAccounts.path.tenant_id`; string, required) — The ID of the tenant whose accounts to list.

## Query parameters

- `account_pubname` (`Tenants_listAccounts.query.account_pubname`; string, optional, deprecated) — (case-sensitive) Filter the list of accounts to where the account_pubname is equal to a particular string.
- `account_pubname.startsWith` (`Tenants_listAccounts.query.account_pubname.startsWith`; string, optional, deprecated) — (case-insensitive) Filter the list of accounts to where the account_pubname starts with a particular string.
- `account_pubname.endsWith` (`Tenants_listAccounts.query.account_pubname.endsWith`; string, optional, deprecated) — (case-insensitive) Filter the list of accounts to where the account_pubname ends with a particular string.
- `account_pubname.contains` (`Tenants_listAccounts.query.account_pubname.contains`; string, optional, deprecated) — (case-insensitive) Filter the list of accounts to where the account_pubname contains a particular string.
- `name` (`Tenants_listAccounts.query.name`; string, optional) — (case-sensitive) Filter the list of accounts to where the name is equal to a particular string. At most one of `name`, `name.startsWith`, `name.endsWith`, or `name.contains` may be supplied per request.
- `name.startsWith` (`Tenants_listAccounts.query.name.startsWith`; string, optional) — (case-insensitive) Filter the list of accounts to where the name starts with a particular string.
- `name.endsWith` (`Tenants_listAccounts.query.name.endsWith`; string, optional) — (case-insensitive) Filter the list of accounts to where the name ends with a particular string.
- `name.contains` (`Tenants_listAccounts.query.name.contains`; string, optional) — (case-insensitive) Filter the list of accounts to where the name contains a particular string.
- `status` (`Tenants_listAccounts.query.status`; string, optional) — Filter accounts by lifecycle status. Defaults to `active`.
  - one of `"active"`, `"deleted"`
- `order_by` (`Tenants_listAccounts.query.order_by`; string, optional) — Field to order results by. Currently supported values: `account_name`.
  - one of `"account_name"`
- `direction` (`Tenants_listAccounts.query.direction`; string, optional) — Sort direction for the order_by field. Valid values: `asc`, `desc`. Defaults to `asc` when order_by is specified.
  - one of `"asc"`, `"desc"`
- `include_total` (`Tenants_listAccounts.query.include_total`; boolean, optional) — Whether to calculate and return the exact `result_info.total_size` for cursor pagination. Defaults to true. When false, `total_size` is omitted.
  - default: `true`
- `page_token` (`Tenants_listAccounts.query.page_token`; string, optional) — An opaque token returned from the last list response that when provided will retrieve the next page. Parameters used to filter the retrieved list must remain in subsequent requests with a page token.
- `page_size` (`Tenants_listAccounts.query.page_size`; integer, optional) — The amount of items to return. Defaults to 10.
  - maximum: `1000` · minimum: `0`

## Code samples

### cf CLI

```cf
cf tenants accounts list \
    --tenant-id <tenant-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/tenants/$TENANT_ID/accounts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const accountListResponse of client.tenants.accounts.list('tenant_id')) {
  console.log(accountListResponse.account_pubname);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.tenants.accounts.list(
    tenant_id="tenant_id",
)
page = page.result[0]
print(page.account_pubname)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/tenants"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.Tenants.Accounts.List(
    context.TODO(),
    "tenant_id",
    tenants.AccountListParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

The request has succeeded.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": [
    {
      "account_pubname": "string",
      "account_tag": "string",
      "account_type": "standard",
      "created_on": "2019-08-24T14:15:22Z",
      "settings": {
        "access_approval_expiry": "2019-08-24T14:15:22Z",
        "api_access_enabled": true,
        "enforce_two_factor": true,
        "use_account_custom_ns_by_default": true
      }
    }
  ],
  "result_info": {
    "next_page_token": "string",
    "total_size": 0
  }
}
```

- `errors` (`Tenants_listAccounts.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Tenants_listAccounts.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Tenants_listAccounts.response.200.messages.code`; integer, required)
  - `message` (`Tenants_listAccounts.response.200.messages.message`; string, required)
- `success` (`Tenants_listAccounts.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Tenants_listAccounts.response.200.result`; array of object, required) — Accounts in the tenant matching the query.
  - `account_pubname` (`Tenants_listAccounts.response.200.result.account_pubname`; string, required, nullable)
  - `account_tag` (`Tenants_listAccounts.response.200.result.account_tag`; string, required)
  - `account_type` (`Tenants_listAccounts.response.200.result.account_type`; string, required)
    - one of `"standard"`, `"enterprise"`
  - `created_on` (`Tenants_listAccounts.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `settings` (`Tenants_listAccounts.response.200.result.settings`; object, required)
    - `access_approval_expiry` (`Tenants_listAccounts.response.200.result.settings.access_approval_expiry`; string, required, nullable)
      - format: `date-time`
    - `api_access_enabled` (`Tenants_listAccounts.response.200.result.settings.api_access_enabled`; boolean, required)
    - `enforce_two_factor` (`Tenants_listAccounts.response.200.result.settings.enforce_two_factor`; boolean, required)
    - `use_account_custom_ns_by_default` (`Tenants_listAccounts.response.200.result.settings.use_account_custom_ns_by_default`; boolean, required)
- `result_info` (`Tenants_listAccounts.response.200.result_info`; object, required) — Pagination metadata for the returned list.
  - `next_page_token` (`Tenants_listAccounts.response.200.result_info.next_page_token`; string, optional) — Use this opaque token in the next request to retrieve the next page. Parameters used to filter the retrieved list must remain in subsequent requests with a page token.
  - `total_size` (`Tenants_listAccounts.response.200.result_info.total_size`; integer, optional) — Counts the total amount of items in a list with the applied filters. The API omits next_page_token to indicate no more items in a particular list.

### 4XX

The request failed due to a client error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Tenants_listAccounts.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Tenants_listAccounts.response.4XX.errors.code`; integer, required)
  - `message` (`Tenants_listAccounts.response.4XX.errors.message`; string, required)
- `messages` (`Tenants_listAccounts.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Tenants_listAccounts.response.4XX.messages.code`; integer, required)
  - `message` (`Tenants_listAccounts.response.4XX.messages.message`; string, required)
- `success` (`Tenants_listAccounts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Tenants_listAccounts.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

### 5XX

The request failed due to a server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Tenants_listAccounts.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Tenants_listAccounts.response.5XX.errors.code`; integer, required)
  - `message` (`Tenants_listAccounts.response.5XX.errors.message`; string, required)
- `messages` (`Tenants_listAccounts.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Tenants_listAccounts.response.5XX.messages.code`; integer, required)
  - `message` (`Tenants_listAccounts.response.5XX.messages.message`; string, required)
- `success` (`Tenants_listAccounts.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Tenants_listAccounts.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/tenants/accounts/methods/list/index.md
