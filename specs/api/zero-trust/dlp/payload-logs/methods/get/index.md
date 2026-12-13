---
title: "Get payload log settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get payload log settings

> **Deprecated.**

Path: API Reference › Zero Trust › DLP › Payload Logs

`GET /accounts/{account_id}/dlp/payload_log`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/payload_log`

Gets the current payload logging configuration for DLP, showing whether matched content is being logged.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-payload-log-get.path.account_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/payload_log \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const payloadLog = await client.zeroTrust.dlp.payloadLogs.get({ account_id: 'account_id' });

console.log(payloadLog.updated_at);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
payload_log = client.zero_trust.dlp.payload_logs.get(
    account_id="account_id",
)
print(payload_log.updated_at)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  payloadLog, err := client.ZeroTrust.DLP.PayloadLogs.Get(context.TODO(), zero_trust.DLPPayloadLogGetParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", payloadLog.UpdatedAt)
}

```

## Responses

### 200

Payload log settings.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "masking_level": "full",
    "public_key": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-payload-log-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-payload-log-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-payload-log-get.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-payload-log-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-payload-log-get.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-payload-log-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-payload-log-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-payload-log-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-payload-log-get.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-payload-log-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-payload-log-get.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-payload-log-get.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-payload-log-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-payload-log-get.response.200.result`; object, optional)
  - `updated_at` (`dlp-payload-log-get.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `masking_level` (`dlp-payload-log-get.response.200.result.masking_level`; string, optional) — Masking level for payload logs. - `full`: The entire payload is masked. - `partial`: Only partial payload content is masked. - `clear`: No masking is applied to the payload content. - `default`: DLP uses its default masking behavior.
    - one of `"full"`, `"partial"`, `"clear"`, `"default"`
  - `public_key` (`dlp-payload-log-get.response.200.result.public_key`; string, optional, nullable) — Base64-encoded public key for encrypting payload logs. Null when payload logging is disabled.

### 4XX

Failed to get payload log settings.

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

- `errors` (`dlp-payload-log-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-payload-log-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-payload-log-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-payload-log-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/payload-logs/methods/get/index.md
