---
title: "Move a message"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Move a message

Path: API Reference › Email Security › Investigate › Move

`POST /accounts/{account_id}/email-security/investigate/{investigate_id}/move`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/{investigate_id}/move`

Moves a single message to a specified mailbox folder (Inbox, JunkEmail, DeletedItems, RecoverableItemsDeletions, or RecoverableItemsPurges). Requires active integration.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_post_message_move.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `investigate_id` (`email_security_post_message_move.path.investigate_id`; string, required) — Unique identifier for a message retrieved from investigation.
  - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`

## Request body

_Required._

- `destination` (`email_security_post_message_move.destination`; string, required) — The mailbox folder to move messages to.
  - one of `"Inbox"`, `"JunkEmail"`, `"DeletedItems"`, `"RecoverableItemsDeletions"`, `"RecoverableItemsPurges"`
- `expected_disposition` (`email_security_post_message_move.expected_disposition`; string, optional, nullable, deprecated) — Nonfunctional field. End of life: December 1, 2026.
  - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`

## Example request

```json
{
  "destination": "Inbox",
  "expected_disposition": "MALICIOUS"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/$INVESTIGATE_ID/move \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"destination":"Inbox"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const moveCreateResponse of client.emailSecurity.investigate.move.create(
  '4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', destination: 'Inbox' },
)) {
  console.log(moveCreateResponse.message_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.investigate.move.create(
    investigate_id="4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    destination="Inbox",
)
page = page.result[0]
print(page.message_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailSecurity.Investigate.Move.New(
    context.TODO(),
    "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    email_security.InvestigateMoveNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Destination: cloudflare.F(email_security.InvestigateMoveNewParamsDestinationInbox),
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

Move operation results.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "completed_at": "2019-08-24T14:15:22Z",
      "completed_timestamp": "2019-08-24T14:15:22Z",
      "destination": "string",
      "item_count": 0,
      "message_id": "string",
      "operation": "string",
      "recipient": "string",
      "status": "string",
      "success": true
    }
  ]
}
```

- `errors` (`email_security_post_message_move.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_post_message_move.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_post_message_move.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_post_message_move.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_post_message_move.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_post_message_move.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_post_message_move.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_post_message_move.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_post_message_move.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_post_message_move.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_post_message_move.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_post_message_move.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_post_message_move.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_post_message_move.response.200.result`; array of object, required)
  - `success` (`email_security_post_message_move.response.200.result.success`; boolean, required) — Whether the operation succeeded.
  - `completed_at` (`email_security_post_message_move.response.200.result.completed_at`; string, optional, nullable) — When the move operation completed (UTC).
    - format: `date-time`
  - `completed_timestamp` (`email_security_post_message_move.response.200.result.completed_timestamp`; string, optional, deprecated) — Deprecated, use `completed_at` instead. End of life: November 1, 2026.
    - format: `date-time`
  - `destination` (`email_security_post_message_move.response.200.result.destination`; string, optional, nullable) — Destination folder for the message.
  - `item_count` (`email_security_post_message_move.response.200.result.item_count`; integer, optional, deprecated) — Number of items moved. End of life: November 1, 2026.
  - `message_id` (`email_security_post_message_move.response.200.result.message_id`; string, optional, nullable) — Message identifier.
  - `operation` (`email_security_post_message_move.response.200.result.operation`; string, optional, nullable) — Type of operation performed.
  - `recipient` (`email_security_post_message_move.response.200.result.recipient`; string, optional, nullable) — Recipient email address.
  - `status` (`email_security_post_message_move.response.200.result.status`; string, optional, nullable) — Operation status.

### 4XX

Client error.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`email_security_post_message_move.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_post_message_move.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_post_message_move.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_post_message_move.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/investigate/move/methods/create/index.md
