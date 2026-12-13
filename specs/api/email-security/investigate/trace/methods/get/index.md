---
title: "Get email trace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get email trace

Path: API Reference › Email Security › Investigate › Trace

`GET /accounts/{account_id}/email-security/investigate/{investigate_id}/trace`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/{investigate_id}/trace`

Retrieves delivery and processing trace information for an email message. Shows the delivery path, retraction history, and move operations performed on the message. Useful for debugging delivery issues.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_message_trace.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `investigate_id` (`email_security_get_message_trace.path.investigate_id`; string, required) — Unique identifier for a message retrieved from investigation.
  - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`

## Code samples

### cf CLI

```cf
cf email-security investigate trace get <investigate-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/$INVESTIGATE_ID/trace \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const trace = await client.emailSecurity.investigate.trace.get(
  '4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(trace.inbound);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
trace = client.email_security.investigate.trace.get(
    investigate_id="4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(trace.inbound)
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
  trace, err := client.EmailSecurity.Investigate.Trace.Get(
    context.TODO(),
    "4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678",
    email_security.InvestigateTraceGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", trace.Inbound)
}

```

## Responses

### 200

Email trace.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "inbound": {
      "lines": [
        {
          "lineno": 0,
          "logged_at": "2019-08-24T14:15:22Z",
          "message": "string",
          "ts": "string"
        }
      ],
      "pending": true
    },
    "outbound": {
      "lines": [
        {
          "lineno": 0,
          "logged_at": "2019-08-24T14:15:22Z",
          "message": "string",
          "ts": "string"
        }
      ],
      "pending": true
    }
  }
}
```

- `errors` (`email_security_get_message_trace.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_message_trace.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_message_trace.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_message_trace.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_message_trace.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_message_trace.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_message_trace.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_message_trace.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_message_trace.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_message_trace.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_message_trace.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_message_trace.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_message_trace.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_message_trace.response.200.result`; object, required)
  - `inbound` (`email_security_get_message_trace.response.200.result.inbound`; object, required)
    - `lines` (`email_security_get_message_trace.response.200.result.inbound.lines`; array of object, optional, nullable)
      - `lineno` (`email_security_get_message_trace.response.200.result.inbound.lines.lineno`; integer, optional) — Line number in the trace log.
      - `logged_at` (`email_security_get_message_trace.response.200.result.inbound.lines.logged_at`; string, optional, nullable)
        - format: `date-time`
      - `message` (`email_security_get_message_trace.response.200.result.inbound.lines.message`; string, optional)
      - `ts` (`email_security_get_message_trace.response.200.result.inbound.lines.ts`; string, optional, deprecated) — Deprecated, use `logged_at` instead. End of life: November 1, 2026.
    - `pending` (`email_security_get_message_trace.response.200.result.inbound.pending`; boolean, optional, nullable)
  - `outbound` (`email_security_get_message_trace.response.200.result.outbound`; object, required)
    - `lines` (`email_security_get_message_trace.response.200.result.outbound.lines`; array of object, optional, nullable)
      - `lineno` (`email_security_get_message_trace.response.200.result.outbound.lines.lineno`; integer, optional) — Line number in the trace log.
      - `logged_at` (`email_security_get_message_trace.response.200.result.outbound.lines.logged_at`; string, optional, nullable)
        - format: `date-time`
      - `message` (`email_security_get_message_trace.response.200.result.outbound.lines.message`; string, optional)
      - `ts` (`email_security_get_message_trace.response.200.result.outbound.lines.ts`; string, optional, deprecated) — Deprecated, use `logged_at` instead. End of life: November 1, 2026.
    - `pending` (`email_security_get_message_trace.response.200.result.outbound.pending`; boolean, optional, nullable)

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

- `errors` (`email_security_get_message_trace.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_message_trace.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_message_trace.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_message_trace.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/investigate/trace/methods/get/index.md
