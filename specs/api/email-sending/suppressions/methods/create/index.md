---
title: "Create account Email Sending suppression"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create account Email Sending suppression

Path: API Reference › Email Sending › Suppressions

`POST /accounts/{account_id}/email/sending/suppressions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/suppressions`

Creates a suppression for every sending domain of the account (default) or for one sending domain (`scope.type = sending_domain`). Creating an existing active suppression returns its identifier.

Accepted token permissions (at least one required): `Email Sending Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`post_publicCreateSendingSuppression.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"12345678"`

## Request body

- `email` (`post_publicCreateSendingSuppression.email`; string, required) — The email address to suppress.
  - format: `email` · example: `"user@example.com"`
- `expires_at` (`post_publicCreateSendingSuppression.expires_at`; string, optional, nullable) — Expiration timestamp for the suppression. Omit or set to null for a permanent suppression that never expires.
  - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
- `note` (`post_publicCreateSendingSuppression.note`; string, optional) — Advisory note for this suppression. Not enforced or validated beyond length.
  - maxLength: `1000` · example: `"Imported from CRM"`
- `scope` (`post_publicCreateSendingSuppression.scope`; one of, optional) — Where the suppression applies. Omit for `{ "type": "account" }`, which blocks the recipient for every sending domain of the account.
  - example: `{"type":"sending_domain","value":"mail.example.com"}`
  - one of the following:
    - `object`
      - `type` (`post_publicCreateSendingSuppression.scope.1.type`; string, required) — Blocks the recipient for every sending domain of the account.
        - one of `"account"` · example: `"account"`
    - `object`
      - `type` (`post_publicCreateSendingSuppression.scope.2.type`; string, required) — Blocks the recipient only for mail whose envelope MAIL FROM uses `value`.
        - one of `"sending_domain"` · example: `"sending_domain"`
      - `value` (`post_publicCreateSendingSuppression.scope.2.value`; string, required) — The sending domain to suppress for: the domain part of the envelope MAIL FROM. It is lowercased and trailing dots are removed. Internationalized domains must use the ASCII (punycode) form. Ownership is not checked; a domain the account does not send from never matches.
        - maxLength: `1024` · example: `"mail.example.com"`

## Example request

```json
{
  "email": "user@example.com",
  "expires_at": "2027-01-01T00:00:00Z",
  "note": "Imported from CRM",
  "scope": {
    "type": "sending_domain",
    "value": "mail.example.com"
  }
}
```

## Code samples

### cf CLI

```cf
cf email-sending suppressions create \
    --email <email>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/suppressions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"email":"user@example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const suppression = await client.emailSending.suppressions.create({
  account_id: '12345678',
  email: 'user@example.com',
});

console.log(suppression.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
suppression = client.email_sending.suppressions.create(
    account_id="12345678",
    email="user@example.com",
)
print(suppression.id)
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
  suppression, err := client.EmailSending.Suppressions.New(context.TODO(), email_sending.SuppressionNewParams{
    AccountID: cloudflare.F("12345678"),
    Email: cloudflare.F("user@example.com"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", suppression.ID)
}

```

## Responses

### 200

Suppression mutation completed.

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
    "id": "396a5436-d4b0-42a6-b3fc-48e8fa522321",
    "scope": {
      "type": "sending_domain",
      "value": "mail.example.com"
    }
  },
  "success": true
}
```

- `errors` (`post_publicCreateSendingSuppression.response.200.errors`; array of object, required)
- `messages` (`post_publicCreateSendingSuppression.response.200.messages`; array of object, required)
- `result` (`post_publicCreateSendingSuppression.response.200.result`; object, required)
  - `id` (`post_publicCreateSendingSuppression.response.200.result.id`; string, required) — The suppression's identifier.
    - format: `uuid` · example: `"396a5436-d4b0-42a6-b3fc-48e8fa522321"`
  - `scope` (`post_publicCreateSendingSuppression.response.200.result.scope`; one of, optional) — Where the suppression applies: `account` for every sending domain of the account, or `sending_domain` for one envelope MAIL FROM domain.
    - example: `{"type":"sending_domain","value":"mail.example.com"}`
    - one of the following:
      - `object`
        - `type` (`post_publicCreateSendingSuppression.response.200.result.scope.1.type`; string, required) — Blocks the recipient for every sending domain of the account.
          - one of `"account"` · example: `"account"`
      - `object`
        - `type` (`post_publicCreateSendingSuppression.response.200.result.scope.2.type`; string, required) — Blocks the recipient only for mail whose envelope MAIL FROM uses `value`.
          - one of `"sending_domain"` · example: `"sending_domain"`
        - `value` (`post_publicCreateSendingSuppression.response.200.result.scope.2.value`; string, required) — The sending domain: the domain part of the envelope MAIL FROM, lowercase, without a trailing dot.
          - maxLength: `1024` · example: `"mail.example.com"`
- `success` (`post_publicCreateSendingSuppression.response.200.success`; boolean, required)
  - example: `true`

### 400

Invalid suppression input.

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

- `errors` (`post_publicCreateSendingSuppression.response.400.errors`; array of object, required)
  - `message` (`post_publicCreateSendingSuppression.response.400.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`post_publicCreateSendingSuppression.response.400.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`post_publicCreateSendingSuppression.response.400.messages`; array of object, required)
- `result` (`post_publicCreateSendingSuppression.response.400.result`; object, required)
- `success` (`post_publicCreateSendingSuppression.response.400.success`; boolean, required)
  - example: `false`

### 403

This suppression is read-only.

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

- `errors` (`post_publicCreateSendingSuppression.response.403.errors`; array of object, required)
  - `message` (`post_publicCreateSendingSuppression.response.403.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`post_publicCreateSendingSuppression.response.403.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`post_publicCreateSendingSuppression.response.403.messages`; array of object, required)
- `result` (`post_publicCreateSendingSuppression.response.403.result`; object, required)
- `success` (`post_publicCreateSendingSuppression.response.403.success`; boolean, required)
  - example: `false`

### 404

Suppression not found.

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

- `errors` (`post_publicCreateSendingSuppression.response.404.errors`; array of object, required)
  - `message` (`post_publicCreateSendingSuppression.response.404.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`post_publicCreateSendingSuppression.response.404.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`post_publicCreateSendingSuppression.response.404.messages`; array of object, required)
- `result` (`post_publicCreateSendingSuppression.response.404.result`; object, required)
- `success` (`post_publicCreateSendingSuppression.response.404.success`; boolean, required)
  - example: `false`

### 409

Suppression conflicts with this operation.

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

- `errors` (`post_publicCreateSendingSuppression.response.409.errors`; array of object, required)
  - `message` (`post_publicCreateSendingSuppression.response.409.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`post_publicCreateSendingSuppression.response.409.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`post_publicCreateSendingSuppression.response.409.messages`; array of object, required)
- `result` (`post_publicCreateSendingSuppression.response.409.result`; object, required)
- `success` (`post_publicCreateSendingSuppression.response.409.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/suppressions/methods/create/index.md
