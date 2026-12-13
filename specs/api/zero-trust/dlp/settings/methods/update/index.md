---
title: "Update DLP account-level settings (full replacement)."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update DLP account-level settings (full replacement).

Path: API Reference › Zero Trust › DLP › Settings

`PUT /accounts/{account_id}/dlp/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/settings`

Missing fields are reset to initial (unconfigured) values.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-settings-update.path.account_id`; string, required)

## Request body

_Required._

New DLP settings.

- `ai_context_analysis` (`dlp-settings-update.ai_context_analysis`; boolean, optional, nullable) — Whether AI context analysis is enabled at the account level.
  - default: `false`
- `ocr` (`dlp-settings-update.ocr`; boolean, optional, nullable) — Whether OCR is enabled at the account level.
  - default: `false`
- `payload_logging` (`dlp-settings-update.payload_logging`; object, optional) — Request model for payload log settings within the DLP settings endpoint. Unlike the legacy endpoint, null and missing are treated identically here (both mean "not provided" for PATCH, "reset to default" for PUT).
  - `masking_level` (`dlp-settings-update.payload_logging.masking_level`; string, optional) — Masking level for payload logs. - `full`: The entire payload is masked. - `partial`: Only partial payload content is masked. - `clear`: No masking is applied to the payload content. - `default`: DLP uses its default masking behavior.
    - one of `"full"`, `"partial"`, `"clear"`, `"default"` · default: `"default"`
  - `public_key` (`dlp-settings-update.payload_logging.public_key`; string, optional, nullable) — Base64-encoded public key for encrypting payload logs. - Set to a non-empty base64 string to enable payload logging with the given key. - Set to an empty string to disable payload logging. - Omit or set to null to leave unchanged (PATCH) or reset to disabled (PUT).

## Example request

```json
{
  "ai_context_analysis": false,
  "ocr": false,
  "payload_logging": {
    "masking_level": "default",
    "public_key": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp settings update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dlpSettings = await client.zeroTrust.dlp.settings.update({ account_id: 'account_id' });

console.log(dlpSettings.ai_context_analysis);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dlp_settings = client.zero_trust.dlp.settings.update(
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
  dlpSettings, err := client.ZeroTrust.DLP.Settings.Update(context.TODO(), zero_trust.DLPSettingUpdateParams{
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

DLP settings.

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

- `errors` (`dlp-settings-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-settings-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-settings-update.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-settings-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-settings-update.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-settings-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-settings-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-settings-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-settings-update.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-settings-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-settings-update.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-settings-update.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-settings-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-settings-update.response.200.result`; object, optional) — DLP account-level settings response.
  - `ai_context_analysis` (`dlp-settings-update.response.200.result.ai_context_analysis`; boolean, required) — Whether AI context analysis is enabled at the account level.
  - `ocr` (`dlp-settings-update.response.200.result.ocr`; boolean, required) — Whether OCR is enabled at the account level.
  - `payload_logging` (`dlp-settings-update.response.200.result.payload_logging`; object, required)
    - `updated_at` (`dlp-settings-update.response.200.result.payload_logging.updated_at`; string, required)
      - format: `date-time`
    - `masking_level` (`dlp-settings-update.response.200.result.payload_logging.masking_level`; string, optional) — Masking level for payload logs. - `full`: The entire payload is masked. - `partial`: Only partial payload content is masked. - `clear`: No masking is applied to the payload content. - `default`: DLP uses its default masking behavior.
      - one of `"full"`, `"partial"`, `"clear"`, `"default"`
    - `public_key` (`dlp-settings-update.response.200.result.payload_logging.public_key`; string, optional, nullable) — Base64-encoded public key for encrypting payload logs. Null when payload logging is disabled.

### 4XX

Failed to update DLP settings.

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

- `errors` (`dlp-settings-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-settings-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-settings-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-settings-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/settings/methods/update/index.md
