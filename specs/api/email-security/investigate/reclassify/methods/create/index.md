---
title: "Change email classification"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change email classification

> **Deprecated.**

Path: API Reference › Email Security › Investigate › Reclassify

`POST /accounts/{account_id}/email-security/investigate/{investigate_id}/reclassify`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/{investigate_id}/reclassify`

Submits a request to reclassify an email's disposition. Use for reporting false positives or false negatives. Optionally provide the raw EML content for reanalysis. The reclassification is processed asynchronously. Deprecated; use the create submissions endpoint instead.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_post_reclassify.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `investigate_id` (`email_security_post_reclassify.path.investigate_id`; string, required) — Unique identifier for a message retrieved from investigation.
  - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`

## Request body

_Required._

- `expected_disposition` (`email_security_post_reclassify.expected_disposition`; string, required) — The disposition the message should have.
  - one of `"NONE"`, `"BULK"`, `"MALICIOUS"`, `"SPAM"`, `"SPOOF"`, `"SUSPICIOUS"`
- `eml_content` (`email_security_post_reclassify.eml_content`; string, optional) — Base64 encoded content of the EML file.
- `escalated_submission_id` (`email_security_post_reclassify.escalated_submission_id`; string, optional) — Submission ID of the original user submission, when reclassifying an escalated user report.

## Example request

```json
{
  "eml_content": "string",
  "escalated_submission_id": "string",
  "expected_disposition": "NONE"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/$INVESTIGATE_ID/reclassify \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"expected_disposition":"NONE"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const reclassify = await client.emailSecurity.investigate.reclassify.create(
  '4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', expected_disposition: 'NONE' },
);

console.log(reclassify);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
reclassify = client.email_security.investigate.reclassify.create(
    investigate_id="4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    expected_disposition="NONE",
)
print(reclassify)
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
  reclassify, err := client.EmailSecurity.Investigate.Reclassify.New(
    context.TODO(),
    "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    email_security.InvestigateReclassifyNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      ExpectedDisposition: cloudflare.F(email_security.InvestigateReclassifyNewParamsExpectedDispositionNone),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", reclassify)
}

```

## Responses

### 202

Reclassification request accepted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`email_security_post_reclassify.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_post_reclassify.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_post_reclassify.response.202.errors.message`; string, required)
  - `documentation_url` (`email_security_post_reclassify.response.202.errors.documentation_url`; string, optional)
  - `source` (`email_security_post_reclassify.response.202.errors.source`; object, optional)
    - `pointer` (`email_security_post_reclassify.response.202.errors.source.pointer`; string, optional)
- `messages` (`email_security_post_reclassify.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_post_reclassify.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_post_reclassify.response.202.messages.message`; string, required)
  - `documentation_url` (`email_security_post_reclassify.response.202.messages.documentation_url`; string, optional)
  - `source` (`email_security_post_reclassify.response.202.messages.source`; object, optional)
    - `pointer` (`email_security_post_reclassify.response.202.messages.source.pointer`; string, optional)
- `success` (`email_security_post_reclassify.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_post_reclassify.response.202.result`; object, required)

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

- `errors` (`email_security_post_reclassify.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_post_reclassify.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_post_reclassify.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_post_reclassify.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/investigate/reclassify/methods/create/index.md
