---
title: "Bulk import account Email Sending suppressions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Bulk import account Email Sending suppressions

Path: API Reference › Email Sending › Suppressions

`POST /accounts/{account_id}/email/sending/suppressions/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/suppressions/bulk`

Imports up to 1,000 Email Sending suppressions in one request. Each item applies to every sending domain of the account (default) or to one sending domain.

Accepted token permissions (at least one required): `Email Sending Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`post_publicBulkCreateSendingSuppressions.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"12345678"`

## Request body

- `items` (`post_publicBulkCreateSendingSuppressions.items`; array of object, required) — Suppressions to import. Items with the same email address and scope are deduplicated before processing.
  - example: `[{"email":"user@example.com"},{"email":"other@example.com","expires_at":"2027-01-01T00:00:00Z","note":"Imported from CRM","scope":{"type":"sending_domain","value":"mail.example.com"}}]`
  - `email` (`post_publicBulkCreateSendingSuppressions.items.email`; string, required) — The email address to suppress.
    - example: `"user@example.com"`
  - `expires_at` (`post_publicBulkCreateSendingSuppressions.items.expires_at`; string, optional, nullable) — Expiration timestamp for the suppression. Omit or set to null for a permanent suppression that never expires.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `note` (`post_publicBulkCreateSendingSuppressions.items.note`; string, optional) — Advisory note for this suppression. Not enforced or validated beyond length.
    - maxLength: `1000` · example: `"Imported from CRM"`
  - `scope` (`post_publicBulkCreateSendingSuppressions.items.scope`; one of, optional) — Where the suppression applies. Omit for `{ "type": "account" }`, which blocks the recipient for every sending domain of the account.
    - example: `{"type":"sending_domain","value":"mail.example.com"}`
    - one of the following:
      - `object`
        - `type` (`post_publicBulkCreateSendingSuppressions.items.scope.1.type`; string, required) — Blocks the recipient for every sending domain of the account.
          - one of `"account"` · example: `"account"`
      - `object`
        - `type` (`post_publicBulkCreateSendingSuppressions.items.scope.2.type`; string, required) — Blocks the recipient only for mail whose envelope MAIL FROM uses `value`.
          - one of `"sending_domain"` · example: `"sending_domain"`
        - `value` (`post_publicBulkCreateSendingSuppressions.items.scope.2.value`; string, required) — The sending domain to suppress for: the domain part of the envelope MAIL FROM. It is lowercased and trailing dots are removed. Internationalized domains must use the ASCII (punycode) form. Ownership is not checked; a domain the account does not send from never matches.
          - maxLength: `1024` · example: `"mail.example.com"`

## Example request

```json
{
  "items": [
    {
      "email": "user@example.com"
    },
    {
      "email": "other@example.com",
      "expires_at": "2027-01-01T00:00:00Z",
      "note": "Imported from CRM",
      "scope": {
        "type": "sending_domain",
        "value": "mail.example.com"
      }
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-sending suppressions import \
    --items <items>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/suppressions/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"items":[{"email":"user@example.com"},{"email":"other@example.com","expires_at":"2027-01-01T00:00:00Z","note":"Imported from CRM","scope":{"type":"sending_domain","value":"mail.example.com"}}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSending.suppressions.import({
  account_id: '12345678',
  items: [{ email: 'user@example.com' }, { email: 'other@example.com' }],
});

console.log(response.invalid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.email_sending.suppressions.import_(
    account_id="12345678",
    items=[{
        "email": "user@example.com"
    }, {
        "email": "other@example.com"
    }],
)
print(response.invalid)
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
  response, err := client.EmailSending.Suppressions.Import(context.TODO(), email_sending.SuppressionImportParams{
    AccountID: cloudflare.F("12345678"),
    Items: cloudflare.F([]email_sending.SuppressionImportParamsItem{email_sending.SuppressionImportParamsItem{
      Email: cloudflare.F("user@example.com"),
    }, email_sending.SuppressionImportParamsItem{
      Email: cloudflare.F("other@example.com"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Invalid)
}

```

## Responses

### 200

Bulk import result.

#### Example

```json
{
  "errors": [
    {}
  ],
  "messages": [
    {}
  ],
  "result": {
    "deduplicated": 1,
    "errors": 0,
    "invalid": 1,
    "items": [
      {
        "email": "user@example.com",
        "error": "Invalid email",
        "id": "396a5436-d4b0-42a6-b3fc-48e8fa522321",
        "index": 0,
        "scope": {
          "type": "sending_domain",
          "value": "mail.example.com"
        },
        "status": "processed"
      }
    ],
    "processed": 2,
    "skipped": 0,
    "total": 4
  },
  "success": true
}
```

- `errors` (`post_publicBulkCreateSendingSuppressions.response.200.errors`; array of object, required)
- `messages` (`post_publicBulkCreateSendingSuppressions.response.200.messages`; array of object, required)
- `result` (`post_publicBulkCreateSendingSuppressions.response.200.result`; object, required)
  - `deduplicated` (`post_publicBulkCreateSendingSuppressions.response.200.result.deduplicated`; integer, required) — Number of items dropped because their email address and scope repeated an earlier item in this request. Counted once and excluded from `items`.
    - example: `1`
  - `errors` (`post_publicBulkCreateSendingSuppressions.response.200.result.errors`; integer, required) — Number of items that failed to import due to an unexpected error.
    - example: `0`
  - `invalid` (`post_publicBulkCreateSendingSuppressions.response.200.result.invalid`; integer, required) — Number of items with an invalid email address or sending domain.
    - example: `1`
  - `items` (`post_publicBulkCreateSendingSuppressions.response.200.result.items`; array of object, required) — Per-item results, in the same order as the request body.
    - `index` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.index`; integer, required) — Zero-based index of this item in the request body.
      - example: `0`
    - `status` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.status`; string, required) — Outcome for this item.
      - one of `"processed"`, `"invalid"`, `"error"`, `"skipped"` · example: `"processed"`
    - `email` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.email`; string, optional) — The submitted email address for this item.
      - format: `email` · example: `"user@example.com"`
    - `error` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.error`; string, optional) — Human-readable error message. Present when `status` is `invalid`, `error`, or `skipped`.
      - example: `"Invalid email"`
    - `id` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.id`; string, optional) — The created or updated suppression's identifier. Present when `status` is `processed`.
      - format: `uuid` · example: `"396a5436-d4b0-42a6-b3fc-48e8fa522321"`
    - `scope` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.scope`; one of, optional) — Where the suppression applies: `account` for every sending domain of the account, or `sending_domain` for one envelope MAIL FROM domain.
      - example: `{"type":"sending_domain","value":"mail.example.com"}`
      - one of the following:
        - `object`
          - `type` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.scope.1.type`; string, required) — Blocks the recipient for every sending domain of the account.
            - one of `"account"` · example: `"account"`
        - `object`
          - `type` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.scope.2.type`; string, required) — Blocks the recipient only for mail whose envelope MAIL FROM uses `value`.
            - one of `"sending_domain"` · example: `"sending_domain"`
          - `value` (`post_publicBulkCreateSendingSuppressions.response.200.result.items.scope.2.value`; string, required) — The sending domain: the domain part of the envelope MAIL FROM, lowercase, without a trailing dot.
            - maxLength: `1024` · example: `"mail.example.com"`
  - `processed` (`post_publicBulkCreateSendingSuppressions.response.200.result.processed`; integer, required) — Number of items successfully created or updated.
    - example: `2`
  - `skipped` (`post_publicBulkCreateSendingSuppressions.response.200.result.skipped`; integer, required) — Number of items skipped because the existing suppression is not customer-managed.
    - example: `0`
  - `total` (`post_publicBulkCreateSendingSuppressions.response.200.result.total`; integer, required) — Total number of items in the request body, including duplicates.
    - example: `4`
- `success` (`post_publicBulkCreateSendingSuppressions.response.200.success`; boolean, required)
  - example: `true`

### 429

Rate limited.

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

- `errors` (`post_publicBulkCreateSendingSuppressions.response.429.errors`; array of object, required)
  - `message` (`post_publicBulkCreateSendingSuppressions.response.429.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`post_publicBulkCreateSendingSuppressions.response.429.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`post_publicBulkCreateSendingSuppressions.response.429.messages`; array of object, required)
- `result` (`post_publicBulkCreateSendingSuppressions.response.429.result`; object, required)
- `success` (`post_publicBulkCreateSendingSuppressions.response.429.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/suppressions/methods/import/index.md
