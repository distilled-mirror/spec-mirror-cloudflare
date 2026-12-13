---
title: "List account Email Sending suppressions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account Email Sending suppressions

Path: API Reference › Email Sending › Suppressions

`GET /accounts/{account_id}/email/sending/suppressions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/suppressions`

Lists every active Email Sending suppression owned by the account: sending-domain suppressions and account-wide suppressions. Each scope is listed newest first. The order between sending-domain and account-wide suppressions is not fixed; use `scope_type` to list one scope.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_publicListSendingSuppressions.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"12345678"`

## Query parameters

- `per_page` (`get_publicListSendingSuppressions.query.per_page`; integer, optional) — Maximum number of suppressions to return per page.
  - maximum: `1000` · minimum: `1` · default: `100` · example: `100`
- `cursor` (`get_publicListSendingSuppressions.query.cursor`; string, optional) — Opaque pagination cursor returned as `result_info.next_cursor`. It carries the filters that produced it.
  - maxLength: `2048` · example: `"eyJ0Ijo1LCJrIjoiZXlKcFpDSTZNVEl6ZlEiLCJjIjoiYzNkYzVmMGIzNGExNGZmOGUxYjNlYzA0ODk1ZTFiMjIifQ"`
- `email` (`get_publicListSendingSuppressions.query.email`; string, optional) — Exact email-address filter.
  - format: `email` · example: `"user@example.com"`
- `search` (`get_publicListSendingSuppressions.query.search`; string, optional) — A complete address is an exact match; a value ending in `@` matches that username across every domain. Prefix searches may return short intermediate pages while the bounded account scan advances.
  - maxLength: `320` · minLength: `1` · example: `"billing@"`
- `reason` (`get_publicListSendingSuppressions.query.reason`; string, optional) — Filter to suppressions with this reason.
  - one of `"manual"`, `"complaint"`, `"hard_bounce"`, `"soft_bounce"`, `"policy"` · example: `"hard_bounce"`
- `scope_type` (`get_publicListSendingSuppressions.query.scope_type`; string, optional) — Filter by scope: `account` returns only account-wide suppressions, `sending_domain` only sending-domain suppressions. Omit to list both; the order between the two scopes is not fixed.
  - one of `"account"`, `"sending_domain"` · example: `"sending_domain"`
- `scope_value` (`get_publicListSendingSuppressions.query.scope_value`; string, optional) — Exact sending-domain filter. Requires `scope_type=sending_domain`.
  - maxLength: `1024` · example: `"mail.example.com"`

## Code samples

### cf CLI

```cf
cf email-sending suppressions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/suppressions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const suppressionListResponse of client.emailSending.suppressions.list({
  account_id: '12345678',
})) {
  console.log(suppressionListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_sending.suppressions.list(
    account_id="12345678",
)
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
  "github.com/cloudflare/cloudflare-go/email_sending"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailSending.Suppressions.List(context.TODO(), email_sending.SuppressionListParams{
    AccountID: cloudflare.F("12345678"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Returns Email Sending suppressions.

#### Example

```json
{
  "errors": [
    {}
  ],
  "messages": [
    {}
  ],
  "result": [
    {
      "created_at": "2026-01-02T02:20:00Z",
      "email": "user@example.com",
      "expires_at": "2027-01-01T00:00:00Z",
      "id": "396a5436-d4b0-42a6-b3fc-48e8fa522321",
      "note": "Imported from CRM",
      "read_only": false,
      "reason": "hard_bounce",
      "scope": {
        "type": "sending_domain",
        "value": "mail.example.com"
      }
    }
  ],
  "result_info": {
    "count": 1,
    "next_cursor": null,
    "per_page": 100
  },
  "success": true
}
```

- `errors` (`get_publicListSendingSuppressions.response.200.errors`; array of object, required)
- `messages` (`get_publicListSendingSuppressions.response.200.messages`; array of object, required)
- `result` (`get_publicListSendingSuppressions.response.200.result`; array of object, required)
  - `created_at` (`get_publicListSendingSuppressions.response.200.result.created_at`; string, required) — When the suppression was created.
    - format: `date-time` · example: `"2026-01-02T02:20:00Z"`
  - `email` (`get_publicListSendingSuppressions.response.200.result.email`; string, required) — The suppressed email address.
    - format: `email` · example: `"user@example.com"`
  - `expires_at` (`get_publicListSendingSuppressions.response.200.result.expires_at`; string, required, nullable) — When the suppression expires. Null for a permanent suppression.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `id` (`get_publicListSendingSuppressions.response.200.result.id`; string, required) — Unique identifier for this suppression.
    - format: `uuid` · example: `"396a5436-d4b0-42a6-b3fc-48e8fa522321"`
  - `read_only` (`get_publicListSendingSuppressions.response.200.result.read_only`; boolean, required) — Whether clients may mutate this suppression. This is determined by the server and must not be inferred from `reason`.
    - example: `false`
  - `reason` (`get_publicListSendingSuppressions.response.200.result.reason`; string, required) — Why the address is suppressed: `manual`, `complaint`, `hard_bounce`, `soft_bounce`, or `policy`.
    - example: `"hard_bounce"`
  - `note` (`get_publicListSendingSuppressions.response.200.result.note`; string, optional, nullable) — Advisory note for this suppression, if any.
    - example: `"Imported from CRM"`
  - `scope` (`get_publicListSendingSuppressions.response.200.result.scope`; one of, optional) — Where the suppression applies: `account` for every sending domain of the account, or `sending_domain` for one envelope MAIL FROM domain.
    - example: `{"type":"sending_domain","value":"mail.example.com"}`
    - one of the following:
      - `object`
        - `type` (`get_publicListSendingSuppressions.response.200.result.scope.1.type`; string, required) — Blocks the recipient for every sending domain of the account.
          - one of `"account"` · example: `"account"`
      - `object`
        - `type` (`get_publicListSendingSuppressions.response.200.result.scope.2.type`; string, required) — Blocks the recipient only for mail whose envelope MAIL FROM uses `value`.
          - one of `"sending_domain"` · example: `"sending_domain"`
        - `value` (`get_publicListSendingSuppressions.response.200.result.scope.2.value`; string, required) — The sending domain: the domain part of the envelope MAIL FROM, lowercase, without a trailing dot.
          - maxLength: `1024` · example: `"mail.example.com"`
- `result_info` (`get_publicListSendingSuppressions.response.200.result_info`; object, required) — Pagination metadata.
  - example: `{"count":1,"next_cursor":null,"per_page":100}`
  - `count` (`get_publicListSendingSuppressions.response.200.result_info.count`; integer, required) — Number of suppressions in this page.
    - example: `1`
  - `next_cursor` (`get_publicListSendingSuppressions.response.200.result_info.next_cursor`; string, required, nullable) — Opaque cursor for the next page. Pass it back as the `cursor` query parameter and continue until it is `null`. A bounded large-account scan may return a short intermediate page. Each scope is listed newest first; the order between the two scopes is not fixed.
    - example: `"eyJ0Ijo1LCJrIjoiZXlKcFpDSTZNVEl6ZlEiLCJjIjoiYzNkYzVmMGIzNGExNGZmOGUxYjNlYzA0ODk1ZTFiMjIifQ"`
  - `per_page` (`get_publicListSendingSuppressions.response.200.result_info.per_page`; integer, required) — Maximum number of suppressions requested per page.
    - example: `100`
- `success` (`get_publicListSendingSuppressions.response.200.success`; boolean, required)
  - example: `true`

### 400

Invalid list parameters.

#### Example

```json
{
  "errors": [
    {
      "code": "invalid_scope_value",
      "message": "Suppression not found"
    }
  ],
  "messages": [
    {}
  ],
  "result": {},
  "success": false
}
```

- `errors` (`get_publicListSendingSuppressions.response.400.errors`; array of object, required)
  - `message` (`get_publicListSendingSuppressions.response.400.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`get_publicListSendingSuppressions.response.400.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`get_publicListSendingSuppressions.response.400.messages`; array of object, required)
- `result` (`get_publicListSendingSuppressions.response.400.result`; object, required)
- `success` (`get_publicListSendingSuppressions.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/suppressions/methods/list/index.md
