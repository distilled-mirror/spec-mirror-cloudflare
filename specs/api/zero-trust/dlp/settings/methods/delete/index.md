---
title: "Delete (reset) DLP account-level settings to initial values."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete (reset) DLP account-level settings to initial values.

Path: API Reference › Zero Trust › DLP › Settings

`DELETE /accounts/{account_id}/dlp/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/settings`

Deletes account-level DLP settings and returns the initial values.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-settings-delete.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust dlp settings delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dlpSettings = await client.zeroTrust.dlp.settings.delete({ account_id: 'account_id' });

console.log(dlpSettings.ai_context_analysis);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dlp_settings = client.zero_trust.dlp.settings.delete(
    account_id="account_id",
)
print(dlp_settings.ai_context_analysis)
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
  dlpSettings, err := client.ZeroTrust.DLP.Settings.Delete(context.TODO(), zero_trust.DLPSettingDeleteParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dlpSettings.AIContextAnalysis)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_settings" "example_zero_trust_dlp_settings" {
  account_id = "account_id"
  ai_context_analysis = true
  ocr = true
  payload_logging = {
    masking_level = "full"
    public_key = "public_key"
  }
}

# Import an existing cloudflare_zero_trust_dlp_settings:
# terraform import cloudflare_zero_trust_dlp_settings.example '<account_id>'
```

## Responses

### 200

DLP settings reset.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "ai_context_analysis": true,
    "ocr": true,
    "payload_logging": {
      "masking_level": "full",
      "public_key": "string",
      "updated_at": "2019-08-24T14:15:22Z"
    }
  }
}
```

- `errors` (`dlp-settings-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-settings-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-settings-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-settings-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-settings-delete.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-settings-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-settings-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-settings-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-settings-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-settings-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-settings-delete.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-settings-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-settings-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-settings-delete.response.200.result`; object, optional) — DLP account-level settings response.
  - `ai_context_analysis` (`dlp-settings-delete.response.200.result.ai_context_analysis`; boolean, required) — Whether AI context analysis is enabled at the account level.
  - `ocr` (`dlp-settings-delete.response.200.result.ocr`; boolean, required) — Whether OCR is enabled at the account level.
  - `payload_logging` (`dlp-settings-delete.response.200.result.payload_logging`; object, required)
    - `updated_at` (`dlp-settings-delete.response.200.result.payload_logging.updated_at`; string, required)
      - format: `date-time`
    - `masking_level` (`dlp-settings-delete.response.200.result.payload_logging.masking_level`; string, optional) — Masking level for payload logs. - `full`: The entire payload is masked. - `partial`: Only partial payload content is masked. - `clear`: No masking is applied to the payload content. - `default`: DLP uses its default masking behavior.
      - one of `"full"`, `"partial"`, `"clear"`, `"default"`
    - `public_key` (`dlp-settings-delete.response.200.result.payload_logging.public_key`; string, optional, nullable) — Base64-encoded public key for encrypting payload logs. Null when payload logging is disabled.

### 4XX

Failed to delete DLP settings.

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

- `errors` (`dlp-settings-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-settings-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-settings-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-settings-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/settings/methods/delete/index.md
