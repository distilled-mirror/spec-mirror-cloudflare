---
title: "Release messages from quarantine"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Release messages from quarantine

Path: API Reference › Email Security › Investigate

`POST /accounts/{account_id}/email-security/investigate/release`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/release`

Delivers one or more quarantined messages to their intended recipients, for cases where a message was incorrectly quarantined. Operates on an explicit list of messages; to release all messages matching a search, create a bulk action job instead. The response includes delivery status for each recipient.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_post_release.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The messages to release, identified by their investigate IDs.

- `ids` (`email_security_post_release.ids`; array of string, required) — Investigate IDs of the messages to release.

## Example request

```json
{
  "ids": [
    "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security investigate release \
    --ids <ids>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/release \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ids":["4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const releaseBulkResponse of client.emailSecurity.investigate.release.bulk({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  ids: ['4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678'],
})) {
  console.log(releaseBulkResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.investigate.release.bulk(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    ids=["4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"],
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
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailSecurity.Investigate.Release.Bulk(context.TODO(), email_security.InvestigateReleaseBulkParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    IDs: cloudflare.F([]string{"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Release operation results.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "delivered": [
        "string"
      ],
      "failed": [
        "string"
      ],
      "id": "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
      "postfix_id": "4Njp3P0STMz2c02Q",
      "undelivered": [
        "string"
      ]
    }
  ]
}
```

- `errors` (`email_security_post_release.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_post_release.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_post_release.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_post_release.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_post_release.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_post_release.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_post_release.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_post_release.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_post_release.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_post_release.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_post_release.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_post_release.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_post_release.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_post_release.response.200.result`; array of object, required)
  - `id` (`email_security_post_release.response.200.result.id`; string, required) — Unique identifier for a message retrieved from investigation.
    - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`
  - `delivered` (`email_security_post_release.response.200.result.delivered`; array of string, optional, nullable)
  - `failed` (`email_security_post_release.response.200.result.failed`; array of string, optional, nullable)
  - `postfix_id` (`email_security_post_release.response.200.result.postfix_id`; string, optional, deprecated) — Deprecated, use `id` instead. End of life: November 1, 2026.
    - example: `"4Njp3P0STMz2c02Q"`
  - `undelivered` (`email_security_post_release.response.200.result.undelivered`; array of string, optional, nullable)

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

- `errors` (`email_security_post_release.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_post_release.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_post_release.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_post_release.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/investigate/methods/release/index.md
