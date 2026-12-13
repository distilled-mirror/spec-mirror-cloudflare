---
title: "Generate preview for a non-detection message"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate preview for a non-detection message

Path: API Reference › Email Security › Investigate › Preview

`POST /accounts/{account_id}/email-security/investigate/preview`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/preview`

Generates a preview image for a message that was not flagged as a detection. The message is rendered from the copy in the recipient's mailbox, so this requires an active integration and only works while the message is still in the recipient's inbox. Returns a base64-encoded PNG screenshot of the email body. For messages with a detection, use the detection preview endpoint instead.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_post_preview.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `id` (`email_security_post_preview.id`; string, required) — Unique identifier for a message retrieved from investigation.
  - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`

## Example request

```json
{
  "id": "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"
}
```

## Code samples

### cf CLI

```cf
cf email-security investigate preview generate \
    --id <id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/preview \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const preview = await client.emailSecurity.investigate.preview.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  id: '4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678',
});

console.log(preview.screenshot);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
preview = client.email_security.investigate.preview.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    id="4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
)
print(preview.screenshot)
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
  preview, err := client.EmailSecurity.Investigate.Preview.New(context.TODO(), email_security.InvestigatePreviewNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    ID: cloudflare.F("4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", preview.Screenshot)
}

```

## Responses

### 200

Email preview.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "screenshot": "string"
  }
}
```

- `errors` (`email_security_post_preview.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_post_preview.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_post_preview.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_post_preview.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_post_preview.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_post_preview.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_post_preview.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_post_preview.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_post_preview.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_post_preview.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_post_preview.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_post_preview.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_post_preview.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_post_preview.response.200.result`; object, required)
  - `screenshot` (`email_security_post_preview.response.200.result.screenshot`; string, required) — A base64 encoded PNG image of the email.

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

- `errors` (`email_security_post_preview.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_post_preview.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_post_preview.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_post_preview.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/investigate/preview/methods/generate/index.md
