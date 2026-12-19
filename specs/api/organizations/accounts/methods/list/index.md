---
title: "List organization accounts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List organization accounts

Path: API Reference › Organizations › Accounts

`GET /organizations/{organization_id}/accounts`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/accounts`

Retrieve the accounts attached to a specific organization. By default only accounts
immediately attached to the organization are returned and accounts attached to
sub-organizations are not included. Set `include_descendants=true` to also return the
accounts attached to every sub-organization below it, at any depth. Each account
carries `parent_organization_id`. Use `page_token` and `page_size` for cursor
pagination. The default response uses Account fields;
`Accept: application/json; legacy=true` requests the LegacyAccount representation.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Organizations_getAccounts.path.organization_id`; string, required) — The ID of the organization to retrieve a list of accounts for.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Query parameters

- `account_pubname` (`Organizations_getAccounts.query.account_pubname`; string, optional, deprecated) — (case-sensitive) Filter the list of accounts to where the account_pubname is equal to a particular string.
- `account_pubname.startsWith` (`Organizations_getAccounts.query.account_pubname.startsWith`; string, optional, deprecated) — (case-insensitive) Filter the list of accounts to where the account_pubname starts with a particular string.
- `account_pubname.endsWith` (`Organizations_getAccounts.query.account_pubname.endsWith`; string, optional, deprecated) — (case-insensitive) Filter the list of accounts to where the account_pubname ends with a particular string.
- `account_pubname.contains` (`Organizations_getAccounts.query.account_pubname.contains`; string, optional, deprecated) — (case-insensitive) Filter the list of accounts to where the account_pubname contains a particular string.
- `name` (`Organizations_getAccounts.query.name`; string, optional) — (case-sensitive) Filter the list of accounts to where the name is equal to a particular string. At most one of `name`, `name.startsWith`, `name.endsWith`, or `name.contains` may be supplied per request.
- `name.startsWith` (`Organizations_getAccounts.query.name.startsWith`; string, optional) — (case-insensitive) Filter the list of accounts to where the name starts with a particular string.
- `name.endsWith` (`Organizations_getAccounts.query.name.endsWith`; string, optional) — (case-insensitive) Filter the list of accounts to where the name ends with a particular string.
- `name.contains` (`Organizations_getAccounts.query.name.contains`; string, optional) — (case-insensitive) Filter the list of accounts to where the name contains a particular string.
- `status` (`Organizations_getAccounts.query.status`; string, optional) — Filter accounts by lifecycle status. Defaults to `active`.
  - one of `"active"`, `"deleted"`
- `order_by` (`Organizations_getAccounts.query.order_by`; string, optional) — Field to order results by. Currently supported values: `account_name`.
  - one of `"account_name"`
- `direction` (`Organizations_getAccounts.query.direction`; string, optional) — Sort direction for the order_by field. Valid values: `asc`, `desc`. Defaults to `asc` when order_by is specified.
  - one of `"asc"`, `"desc"`
- `include_tags` (`Organizations_getAccounts.query.include_tags`; boolean, optional) — Include Account tags from the resource tag mirror. Omit this parameter to preserve the existing Account response shape.
- `include_total` (`Organizations_getAccounts.query.include_total`; boolean, optional) — Whether to calculate and return the exact result_info.total_size for cursor pagination. Defaults to true. When false, total_size is omitted. page_size and include_total may change between pages; next_page_token remains the authoritative continuation signal.
  - default: `true`
- `include_descendants` (`Organizations_getAccounts.query.include_descendants`; boolean, optional) — When true, returns the accounts attached to the organization and to every sub-organization below it, at any depth. Use `parent_organization_id` on each account to see where it is attached. Only active sub-organizations contribute accounts: the accounts attached directly to a deleted sub-organization are omitted, even with `status=deleted`, but active sub-organizations below it are still included. Page tokens from a subtree listing (`true`) cannot be used in a direct listing (`false` or omitted), or the reverse. Does not apply to `GET /tenants/{tenant_id}/accounts`. Defaults to false.
  - default: `false`
- `page_token` (`Organizations_getAccounts.query.page_token`; string, optional) — An opaque token returned from the last list response that when provided will retrieve the next page. Parameters used to filter the retrieved list must remain in subsequent requests with a page token.
- `page_size` (`Organizations_getAccounts.query.page_size`; integer, optional) — The amount of items to return. Defaults to 10.
  - maximum: `1000` · minimum: `0`

## Header parameters

- `Accept` (`Organizations_getAccounts.header.Accept`; string, optional) — Request `application/json; legacy=true` for the LegacyAccount representation.

## Code samples

### cf CLI

```cf
cf organizations accounts list \
    --organization-id <organization-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/accounts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/organizations"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  organizationAccounts, err := client.Organizations.OrganizationAccounts.Get(
    context.TODO(),
    "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
    organizations.OrganizationAccountGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", organizationAccounts)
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
      "created_on": "2019-08-24T14:15:22Z",
      "enterprise_provisioning_status": "pending",
      "id": "string",
      "name": "string",
      "parent_organization_id": "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
      "provisioning_mode": "assisted",
      "settings": {
        "abuse_contact_email": "string",
        "access_approval_expiry": "2019-08-24T14:15:22Z",
        "api_access_enabled": true,
        "default_nameservers": "string",
        "enforce_twofactor": true,
        "use_account_custom_ns_by_default": true
      },
      "tags": {
        "property1": "string",
        "property2": "string"
      },
      "type": "standard"
    }
  ],
  "result_info": {
    "next_page_token": "string",
    "total_size": 0
  }
}
```

- `errors` (`Organizations_getAccounts.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Organizations_getAccounts.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_getAccounts.response.200.messages.code`; integer, required)
  - `message` (`Organizations_getAccounts.response.200.messages.message`; string, required)
- `success` (`Organizations_getAccounts.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Organizations_getAccounts.response.200.result`; array\<any of\>, required) — Accounts in the organization matching the query.
  - every option has:
    - `created_on` (`<option>.created_on`; string, required)
      - format: `date-time`
  - any of the following, each adding:
    - `organizations_Account`
      - `id` (`organizations_Account.id`; string, required)
      - `name` (`organizations_Account.name`; string, required, nullable)
      - `settings` (`organizations_Account.settings`; object, required)
        - `abuse_contact_email` (`organizations_Account.settings.abuse_contact_email`; string, required, nullable)
        - `access_approval_expiry` (`organizations_Account.settings.access_approval_expiry`; string, required, nullable)
          - format: `date-time`
        - `api_access_enabled` (`organizations_Account.settings.api_access_enabled`; boolean, required, nullable)
        - `default_nameservers` (`organizations_Account.settings.default_nameservers`; string, required, nullable, deprecated) — Use [DNS Settings](https://developers.cloudflare.com/api/operations/dns-settings-for-an-account-list-dns-settings) instead. Deprecated.
        - `enforce_twofactor` (`organizations_Account.settings.enforce_twofactor`; boolean, required, nullable)
        - `use_account_custom_ns_by_default` (`organizations_Account.settings.use_account_custom_ns_by_default`; boolean, required, nullable, deprecated) — Use [DNS Settings](https://developers.cloudflare.com/api/operations/dns-settings-for-an-account-list-dns-settings) instead. Deprecated.
      - `type` (`organizations_Account.type`; string, required)
        - one of `"standard"`, `"enterprise"`
      - `enterprise_provisioning_status` (`organizations_Account.enterprise_provisioning_status`; string, optional)
        - one of `"pending"`, `"completed"`, `"rejected"`, `"cancelled"`
      - `parent_organization_id` (`organizations_Account.parent_organization_id`; string, optional) — ID of the organization the account is directly attached to. Not included in the LegacyAccount representation.
        - example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
      - `provisioning_mode` (`organizations_Account.provisioning_mode`; string, optional)
        - one of `"assisted"`
      - `tags` (`organizations_Account.tags`; map of string, optional) — Account tags, present only when `include_tags=true` is requested.
    - `organizations_LegacyAccount`
      - `account_pubname` (`organizations_LegacyAccount.account_pubname`; string, required, nullable)
      - `account_tag` (`organizations_LegacyAccount.account_tag`; string, required)
      - `account_type` (`organizations_LegacyAccount.account_type`; string, required)
        - one of `"standard"`, `"enterprise"`
      - `settings` (`organizations_LegacyAccount.settings`; object, required)
        - `access_approval_expiry` (`organizations_LegacyAccount.settings.access_approval_expiry`; string, required, nullable)
          - format: `date-time`
        - `api_access_enabled` (`organizations_LegacyAccount.settings.api_access_enabled`; boolean, required)
        - `enforce_two_factor` (`organizations_LegacyAccount.settings.enforce_two_factor`; boolean, required)
        - `use_account_custom_ns_by_default` (`organizations_LegacyAccount.settings.use_account_custom_ns_by_default`; boolean, required)
- `result_info` (`Organizations_getAccounts.response.200.result_info`; object, required) — Pagination metadata for the returned list.
  - `next_page_token` (`Organizations_getAccounts.response.200.result_info.next_page_token`; string, optional) — Use this opaque token in the next request to retrieve the next page. Parameters used to filter the retrieved list must remain in subsequent requests with a page token.
  - `total_size` (`Organizations_getAccounts.response.200.result_info.total_size`; integer, optional) — Counts the total amount of items in a list with the applied filters. The API omits next_page_token to indicate no more items in a particular list.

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

- `errors` (`Organizations_getAccounts.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_getAccounts.response.4XX.errors.code`; integer, required)
  - `message` (`Organizations_getAccounts.response.4XX.errors.message`; string, required)
- `messages` (`Organizations_getAccounts.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_getAccounts.response.4XX.messages.code`; integer, required)
  - `message` (`Organizations_getAccounts.response.4XX.messages.message`; string, required)
- `success` (`Organizations_getAccounts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_getAccounts.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Organizations_getAccounts.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_getAccounts.response.5XX.errors.code`; integer, required)
  - `message` (`Organizations_getAccounts.response.5XX.errors.message`; string, required)
- `messages` (`Organizations_getAccounts.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_getAccounts.response.5XX.messages.code`; integer, required)
  - `message` (`Organizations_getAccounts.response.5XX.messages.message`; string, required)
- `success` (`Organizations_getAccounts.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_getAccounts.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/accounts/methods/list/index.md
