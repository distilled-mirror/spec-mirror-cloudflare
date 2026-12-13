---
title: "List Registrations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Registrations

Path: API Reference › Registrar Sandbox › Registrations

`GET /accounts/{account_id}/registrar-sandbox/registrations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/registrations`

Returns a paginated list of domain registrations owned by the account.

This endpoint uses cursor-based pagination. Results are ordered by registration
date by default. To fetch the next page, pass the `cursor` value from the
`result_info` object in the response as the `cursor` query parameter in
your next request. An empty `cursor` string indicates there are no more
pages.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Read`, `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-registration-list.path.account_id`; string, required) — Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `cursor` (`sandbox-registrar-domain-registration-list.query.cursor`; string, optional) — Opaque token from a previous response's `result_info.cursor`. Pass this value to fetch the next page of results. Omit (or pass an empty string) for the first page.
  - maxLength: `256`
- `per_page` (`sandbox-registrar-domain-registration-list.query.per_page`; integer, optional) — Number of items to return per page.
  - maximum: `50` · minimum: `1` · default: `20`
- `direction` (`sandbox-registrar-domain-registration-list.query.direction`; string, optional) — Sort direction for results. Defaults to ascending order.
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `sort_by` (`sandbox-registrar-domain-registration-list.query.sort_by`; string, optional) — Column to sort results by. Defaults to registration date (`registry_created_at`) when omitted.
  - one of `"registry_created_at"`, `"registry_expires_at"`, `"name"` · default: `"registry_created_at"`

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/registrations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const registrationListResponse of client.registrarSandbox.registrations.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(registrationListResponse.auto_renew);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.registrar_sandbox.registrations.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.auto_renew)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/registrar_sandbox"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.RegistrarSandbox.Registrations.List(context.TODO(), registrar_sandbox.RegistrationListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of registrations for the account.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [],
  "result_info": {
    "count": 0,
    "cursor": "",
    "per_page": 20
  },
  "success": true
}
```

- `errors` (`sandbox-registrar-domain-registration-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-list.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-list.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-list.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-list.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-list.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-list.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-list.response.200.result`; array of object, required)
  - `auto_renew` (`sandbox-registrar-domain-registration-list.response.200.result.auto_renew`; boolean, required) — Whether automatic renewal occurs before expiration.
    - example: `true`
  - `created_at` (`sandbox-registrar-domain-registration-list.response.200.result.created_at`; string, required) — When the domain was registered. Present when the registration resource exists.
    - format: `date-time` · example: `"2025-01-15T10:00:00Z"`
  - `domain_name` (`sandbox-registrar-domain-registration-list.response.200.result.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
    - example: `"example.com"`
  - `expires_at` (`sandbox-registrar-domain-registration-list.response.200.result.expires_at`; string, required, nullable) — When the domain registration expires. Ready registrations include this value; only `registration_pending` and `transfer_pending` may return null.
    - format: `date-time` · example: `"2026-01-15T10:00:00Z"`
  - `locked` (`sandbox-registrar-domain-registration-list.response.200.result.locked`; boolean, required) — Whether the domain is locked for transfer.
    - example: `true`
  - `privacy_mode` (`sandbox-registrar-domain-registration-list.response.200.result.privacy_mode`; string, required) — Current WHOIS privacy mode for the registration.
    - one of `"off"`, `"redaction"` · example: `"redaction"`
  - `status` (`sandbox-registrar-domain-registration-list.response.200.result.status`; string, required) — Current registration status. - `active`: The domain operates with an active registration. - `registration_pending`: Registration remains in progress. - `transfer_pending`: Domain transfer is in progress. - `expired`: The domain registration expired. - `suspended`: The registry suspended the domain. - `redemption_period`: The domain entered the redemption grace period. - `pending_delete`: The registry scheduled the domain for deletion.
    - one of `"active"`, `"registration_pending"`, `"transfer_pending"`, `"expired"`, `"suspended"`, `"redemption_period"`, `"pending_delete"` · example: `"active"`
- `success` (`sandbox-registrar-domain-registration-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`sandbox-registrar-domain-registration-list.response.200.result_info`; object, required) — Provides cursor-based pagination metadata. List endpoints use this metadata for cursor pagination. Pass the `cursor` value as a query parameter in the next request to fetch the next page. An empty string indicates the end of pagination.
  - `count` (`sandbox-registrar-domain-registration-list.response.200.result_info.count`; integer, required) — Number of items in the current result set.
    - example: `20`
  - `cursor` (`sandbox-registrar-domain-registration-list.response.200.result_info.cursor`; string, required) — Opaque cursor for fetching the next page. Pass this value as the `cursor` query parameter in a subsequent request. An empty string indicates the end of pagination.
    - example: `"eyJ0IjoiMjAyNS0wNi0xNVQxMjowMDowMC4wMDAwMDBaIiwibiI6ImJyYXZvLm5ldCJ9"`
  - `per_page` (`sandbox-registrar-domain-registration-list.response.200.result_info.per_page`; integer, required) — Maximum number of items per page.
    - example: `20`

### 4XX

List registrations failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Invalid pagination cursor"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/methods/list/index.md
