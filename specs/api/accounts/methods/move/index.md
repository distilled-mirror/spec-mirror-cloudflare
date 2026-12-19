---
title: "Move account to organization"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Move account to organization

Path: API Reference › Accounts

`POST /accounts/{account_id}/move`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/move`

Move an account into a destination organization, either assigning a standalone account
to an organization or moving it between organizations in the same hierarchy. Availability
depends on the organization's capabilities.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`Accounts_moveAccounts.path.account_id`; string, required) — The ID of the account to move.

## Request body

_Required._

The destination organization ID is where the account is to be moved.

- `destination_organization_id` (`Accounts_moveAccounts.destination_organization_id`; string, required) — The ID of the organization to move the account into.

## Example request

```json
{
  "destination_organization_id": "string"
}
```

## Code samples

### cf CLI

```cf
cf accounts move \
    --destination-organization-id <destination-organization-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/move \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"destination_organization_id":"<destination_organization_id>"}'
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
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  accountOrganization, err := client.Accounts.AccountOrganizations.New(context.TODO(), accounts.AccountOrganizationNewParams{
    AccountID: cloudflare.F("account_id"),
    DestinationOrganizationID: cloudflare.F("destination_organization_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", accountOrganization.AccountID)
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
  "result": {
    "account_id": "string",
    "destination_organization_id": "string",
    "source_organization_id": "string"
  }
}
```

- `errors` (`Accounts_moveAccounts.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Accounts_moveAccounts.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_moveAccounts.response.200.messages.code`; integer, required)
  - `message` (`Accounts_moveAccounts.response.200.messages.message`; string, required)
- `success` (`Accounts_moveAccounts.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Accounts_moveAccounts.response.200.result`; object, required) — Result of moving the account between organizations.
  - `account_id` (`Accounts_moveAccounts.response.200.result.account_id`; string, required)
  - `destination_organization_id` (`Accounts_moveAccounts.response.200.result.destination_organization_id`; string, required)
  - `source_organization_id` (`Accounts_moveAccounts.response.200.result.source_organization_id`; string, required) — Empty string when the account did not belong to an organization before the move.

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

- `errors` (`Accounts_moveAccounts.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Accounts_moveAccounts.response.4XX.errors.code`; integer, required)
  - `message` (`Accounts_moveAccounts.response.4XX.errors.message`; string, required)
- `messages` (`Accounts_moveAccounts.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_moveAccounts.response.4XX.messages.code`; integer, required)
  - `message` (`Accounts_moveAccounts.response.4XX.messages.message`; string, required)
- `success` (`Accounts_moveAccounts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Accounts_moveAccounts.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Accounts_moveAccounts.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Accounts_moveAccounts.response.5XX.errors.code`; integer, required)
  - `message` (`Accounts_moveAccounts.response.5XX.errors.message`; string, required)
- `messages` (`Accounts_moveAccounts.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_moveAccounts.response.5XX.messages.code`; integer, required)
  - `message` (`Accounts_moveAccounts.response.5XX.messages.message`; string, required)
- `success` (`Accounts_moveAccounts.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Accounts_moveAccounts.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/accounts/methods/move/index.md
