---
title: "Get account profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account profile

Path: API Reference › Accounts › Profile

`GET /accounts/{account_id}/profile`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/profile`

Retrieves the business profile (name, email, phone, address, and external metadata)
associated with this account's customer record. Profiles can be shared across accounts and
organizations. Only available to members of an organization that contains the account.

Accepted token permissions (at least one required): `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`Accounts_getAccountProfile.path.account_id`; string, required) — The ID of the account whose business profile to retrieve.

## Code samples

### cf CLI

```cf
cf accounts profile get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/profile \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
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
  accountProfile, err := client.Accounts.AccountProfile.Get(context.TODO(), accounts.AccountProfileGetParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", accountProfile.BusinessAddress)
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
    "business_address": "string",
    "business_email": "string",
    "business_name": "string",
    "business_phone": "string",
    "external_metadata": "string"
  }
}
```

- `errors` (`Accounts_getAccountProfile.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Accounts_getAccountProfile.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_getAccountProfile.response.200.messages.code`; integer, required)
  - `message` (`Accounts_getAccountProfile.response.200.messages.message`; string, required)
- `success` (`Accounts_getAccountProfile.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Accounts_getAccountProfile.response.200.result`; object, required) — Business profile associated with the account.
  - `business_address` (`Accounts_getAccountProfile.response.200.result.business_address`; string, required)
  - `business_email` (`Accounts_getAccountProfile.response.200.result.business_email`; string, required)
  - `business_name` (`Accounts_getAccountProfile.response.200.result.business_name`; string, required)
  - `business_phone` (`Accounts_getAccountProfile.response.200.result.business_phone`; string, required)
  - `external_metadata` (`Accounts_getAccountProfile.response.200.result.external_metadata`; string, required)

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

- `errors` (`Accounts_getAccountProfile.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Accounts_getAccountProfile.response.4XX.errors.code`; integer, required)
  - `message` (`Accounts_getAccountProfile.response.4XX.errors.message`; string, required)
- `messages` (`Accounts_getAccountProfile.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_getAccountProfile.response.4XX.messages.code`; integer, required)
  - `message` (`Accounts_getAccountProfile.response.4XX.messages.message`; string, required)
- `success` (`Accounts_getAccountProfile.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Accounts_getAccountProfile.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Accounts_getAccountProfile.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Accounts_getAccountProfile.response.5XX.errors.code`; integer, required)
  - `message` (`Accounts_getAccountProfile.response.5XX.errors.message`; string, required)
- `messages` (`Accounts_getAccountProfile.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Accounts_getAccountProfile.response.5XX.messages.code`; integer, required)
  - `message` (`Accounts_getAccountProfile.response.5XX.messages.message`; string, required)
- `success` (`Accounts_getAccountProfile.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Accounts_getAccountProfile.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/accounts/profile/methods/get/index.md
