---
title: "Get account Email Sending suppression"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account Email Sending suppression

Path: API Reference › Email Sending › Suppressions

`GET /accounts/{account_id}/email/sending/suppressions/{suppression_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/suppressions/{suppression_id}`

Gets an Email Sending suppression owned by the account.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_publicGetSendingSuppression.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"12345678"`
- `suppression_id` (`get_publicGetSendingSuppression.path.suppression_id`; string, required) — The suppression's identifier.
  - format: `uuid` · example: `"396a5436-d4b0-42a6-b3fc-48e8fa522321"`

## Code samples

### cf CLI

```cf
cf email-sending suppressions get <suppression-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/suppressions/$SUPPRESSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const suppression = await client.emailSending.suppressions.get(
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
suppression = client.email_sending.suppressions.get(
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
  suppression, err := client.EmailSending.Suppressions.Get(
    context.TODO(),
    "396a5436-d4b0-42a6-b3fc-48e8fa522321",
    email_sending.SuppressionGetParams{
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

Returns an Email Sending suppression owned by the account.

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
  },
  "success": true
}
```

- `errors` (`get_publicGetSendingSuppression.response.200.errors`; array of object, required)
- `messages` (`get_publicGetSendingSuppression.response.200.messages`; array of object, required)
- `result` (`get_publicGetSendingSuppression.response.200.result`; object, required)
  - `created_at` (`get_publicGetSendingSuppression.response.200.result.created_at`; string, required) — When the suppression was created.
    - format: `date-time` · example: `"2026-01-02T02:20:00Z"`
  - `email` (`get_publicGetSendingSuppression.response.200.result.email`; string, required) — The suppressed email address.
    - format: `email` · example: `"user@example.com"`
  - `expires_at` (`get_publicGetSendingSuppression.response.200.result.expires_at`; string, required, nullable) — When the suppression expires. Null for a permanent suppression.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `id` (`get_publicGetSendingSuppression.response.200.result.id`; string, required) — Unique identifier for this suppression.
    - format: `uuid` · example: `"396a5436-d4b0-42a6-b3fc-48e8fa522321"`
  - `read_only` (`get_publicGetSendingSuppression.response.200.result.read_only`; boolean, required) — Whether clients may mutate this suppression. This is determined by the server and must not be inferred from `reason`.
    - example: `false`
  - `reason` (`get_publicGetSendingSuppression.response.200.result.reason`; string, required) — Why the address is suppressed: `manual`, `complaint`, `hard_bounce`, `soft_bounce`, or `policy`.
    - example: `"hard_bounce"`
  - `note` (`get_publicGetSendingSuppression.response.200.result.note`; string, optional, nullable) — Advisory note for this suppression, if any.
    - example: `"Imported from CRM"`
  - `scope` (`get_publicGetSendingSuppression.response.200.result.scope`; one of, optional) — Where the suppression applies: `account` for every sending domain of the account, or `sending_domain` for one envelope MAIL FROM domain.
    - example: `{"type":"sending_domain","value":"mail.example.com"}`
    - one of the following:
      - `object`
        - `type` (`get_publicGetSendingSuppression.response.200.result.scope.1.type`; string, required) — Blocks the recipient for every sending domain of the account.
          - one of `"account"` · example: `"account"`
      - `object`
        - `type` (`get_publicGetSendingSuppression.response.200.result.scope.2.type`; string, required) — Blocks the recipient only for mail whose envelope MAIL FROM uses `value`.
          - one of `"sending_domain"` · example: `"sending_domain"`
        - `value` (`get_publicGetSendingSuppression.response.200.result.scope.2.value`; string, required) — The sending domain: the domain part of the envelope MAIL FROM, lowercase, without a trailing dot.
          - maxLength: `1024` · example: `"mail.example.com"`
- `success` (`get_publicGetSendingSuppression.response.200.success`; boolean, required)
  - example: `true`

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

- `errors` (`get_publicGetSendingSuppression.response.404.errors`; array of object, required)
  - `message` (`get_publicGetSendingSuppression.response.404.errors.message`; string, required)
    - example: `"Suppression not found"`
  - `code` (`get_publicGetSendingSuppression.response.404.errors.code`; string, optional) — Machine-readable error code, when one applies: `invalid_scope_value` (the sending domain is not valid), `scope_immutable` (scope cannot change after creation), or `scope_value_requires_type` (`scope_value` needs `scope_type=sending_domain`).
    - one of `"invalid_scope_value"`, `"scope_immutable"`, `"scope_value_requires_type"` · example: `"invalid_scope_value"`
- `messages` (`get_publicGetSendingSuppression.response.404.messages`; array of object, required)
- `result` (`get_publicGetSendingSuppression.response.404.result`; object, required)
- `success` (`get_publicGetSendingSuppression.response.404.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/suppressions/methods/get/index.md
