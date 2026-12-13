---
title: "Delete account Email Sending suppression"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete account Email Sending suppression

Path: API Reference › Email Sending › Suppressions

`DELETE /accounts/{account_id}/email/sending/suppressions/{suppression_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/suppressions/{suppression_id}`

Deletes the suppression and its note, allowing future delivery attempts to the address.

Accepted token permissions (at least one required): `Email Sending Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`delete_publicDeleteSendingSuppression.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"12345678"`
- `suppression_id` (`delete_publicDeleteSendingSuppression.path.suppression_id`; string, required) — The suppression's identifier.
  - format: `uuid` · example: `"396a5436-d4b0-42a6-b3fc-48e8fa522321"`

## Code samples

### cf CLI

```cf
cf email-sending suppressions delete <suppression-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/suppressions/$SUPPRESSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const suppression = await client.emailSending.suppressions.delete(
  '396a5436-d4b0-42a6-b3fc-48e8fa522321',
  { account_id: '12345678' },
);

console.log(suppression.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
suppression = client.email_sending.suppressions.delete(
    suppression_id="396a5436-d4b0-42a6-b3fc-48e8fa522321",
    account_id="12345678",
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
  suppression, err := client.EmailSending.Suppressions.Delete(
    context.TODO(),
    "396a5436-d4b0-42a6-b3fc-48e8fa522321",
    email_sending.SuppressionDeleteParams{
      AccountID: cloudflare.F("12345678"),
    },
  )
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

- `errors` (`delete_publicDeleteSendingSuppression.response.200.errors`; array of object, required)
- `messages` (`delete_publicDeleteSendingSuppression.response.200.messages`; array of object, required)
- `result` (`delete_publicDeleteSendingSuppression.response.200.result`; object, required)
  - `id` (`delete_publicDeleteSendingSuppression.response.200.result.id`; string, required) — The suppression's identifier.
    - format: `uuid` · example: `"396a5436-d4b0-42a6-b3fc-48e8fa522321"`
  - `scope` (`delete_publicDeleteSendingSuppression.response.200.result.scope`; one of, optional) — Where the suppression applies: `account` for every sending domain of the account, or `sending_domain` for one envelope MAIL FROM domain.
    - example: `{"type":"sending_domain","value":"mail.example.com"}`
    - one of the following:
      - `object`
        - `type` (`delete_publicDeleteSendingSuppression.response.200.result.scope.1.type`; string, required) — Blocks the recipient for every sending domain of the account.
          - one of `"account"` · example: `"account"`
      - `object`
        - `type` (`delete_publicDeleteSendingSuppression.response.200.result.scope.2.type`; string, required) — Blocks the recipient only for mail whose envelope MAIL FROM uses `value`.
          - one of `"sending_domain"` · example: `"sending_domain"`
        - `value` (`delete_publicDeleteSendingSuppression.response.200.result.scope.2.value`; string, required) — The sending domain: the domain part of the envelope MAIL FROM, lowercase, without a trailing dot.
          - maxLength: `1024` · example: `"mail.example.com"`
- `success` (`delete_publicDeleteSendingSuppression.response.200.success`; boolean, required)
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

- `errors` (`delete_publicDeleteSendingSuppression.response.400.errors`; array of object, required)
  - `message` (`delete_publicDeleteSendingSuppression.response.400.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`delete_publicDeleteSendingSuppression.response.400.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`delete_publicDeleteSendingSuppression.response.400.messages`; array of object, required)
- `result` (`delete_publicDeleteSendingSuppression.response.400.result`; object, required)
- `success` (`delete_publicDeleteSendingSuppression.response.400.success`; boolean, required)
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

- `errors` (`delete_publicDeleteSendingSuppression.response.403.errors`; array of object, required)
  - `message` (`delete_publicDeleteSendingSuppression.response.403.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`delete_publicDeleteSendingSuppression.response.403.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`delete_publicDeleteSendingSuppression.response.403.messages`; array of object, required)
- `result` (`delete_publicDeleteSendingSuppression.response.403.result`; object, required)
- `success` (`delete_publicDeleteSendingSuppression.response.403.success`; boolean, required)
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

- `errors` (`delete_publicDeleteSendingSuppression.response.404.errors`; array of object, required)
  - `message` (`delete_publicDeleteSendingSuppression.response.404.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`delete_publicDeleteSendingSuppression.response.404.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`delete_publicDeleteSendingSuppression.response.404.messages`; array of object, required)
- `result` (`delete_publicDeleteSendingSuppression.response.404.result`; object, required)
- `success` (`delete_publicDeleteSendingSuppression.response.404.success`; boolean, required)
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

- `errors` (`delete_publicDeleteSendingSuppression.response.409.errors`; array of object, required)
  - `message` (`delete_publicDeleteSendingSuppression.response.409.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`delete_publicDeleteSendingSuppression.response.409.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`delete_publicDeleteSendingSuppression.response.409.messages`; array of object, required)
- `result` (`delete_publicDeleteSendingSuppression.response.409.result`; object, required)
- `success` (`delete_publicDeleteSendingSuppression.response.409.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/suppressions/methods/delete/index.md
