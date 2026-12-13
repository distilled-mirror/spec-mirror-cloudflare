---
title: "Update Zero Trust account logging settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Zero Trust account logging settings

Path: API Reference › Zero Trust › Gateway › Logging

`PUT /accounts/{account_id}/gateway/logging`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/logging`

Update logging settings for the current Zero Trust account.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `redact_pii` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.redact_pii`; boolean, optional) — Indicate whether to redact personally identifiable information from activity logging (PII fields include source IP, user email, user ID, device ID, URL, referrer, and user agent).
  - default: `false` · example: `true`
- `settings_by_rule_type` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type`; object, optional) — Configure logging settings for each rule type.
  - `dns` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.dns`; object, optional) — Configure logging settings for DNS firewall.
    - `log_all` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.dns.log_all`; boolean, optional) — Specify whether to log all requests to this service.
      - default: `false` · example: `false`
    - `log_blocks` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.dns.log_blocks`; boolean, optional) — Specify whether to log only blocking requests to this service.
      - default: `false` · example: `true`
  - `http` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.http`; object, optional) — Configure logging settings for HTTP/HTTPS firewall.
    - `log_all` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.http.log_all`; boolean, optional) — Specify whether to log all requests to this service.
      - default: `false` · example: `false`
    - `log_blocks` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.http.log_blocks`; boolean, optional) — Specify whether to log only blocking requests to this service.
      - default: `false` · example: `true`
  - `l4` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.l4`; object, optional) — Configure logging settings for Network firewall.
    - `log_all` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.l4.log_all`; boolean, optional) — Specify whether to log all requests to this service.
      - default: `false` · example: `false`
    - `log_blocks` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.settings_by_rule_type.l4.log_blocks`; boolean, optional) — Specify whether to log only blocking requests to this service.
      - default: `false` · example: `true`

## Example request

```json
{
  "redact_pii": true,
  "settings_by_rule_type": {
    "dns": {
      "log_all": false,
      "log_blocks": true
    },
    "http": {
      "log_all": false,
      "log_blocks": true
    },
    "l4": {
      "log_all": false,
      "log_blocks": true
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust gateway logging update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/logging \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"redact_pii":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const loggingSetting = await client.zeroTrust.gateway.logging.update({
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(loggingSetting.redact_pii);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
logging_setting = client.zero_trust.gateway.logging.update(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(logging_setting.redact_pii)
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
  loggingSetting, err := client.ZeroTrust.Gateway.Logging.Update(context.TODO(), zero_trust.GatewayLoggingUpdateParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    LoggingSetting: zero_trust.LoggingSettingParam{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", loggingSetting.RedactPii)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_gateway_logging" "example_zero_trust_gateway_logging" {
  account_id = "699d98642c564d2e855e9661899b7252"
  redact_pii = true
  settings_by_rule_type = {
    dns = {
      log_all = false
      log_blocks = true
    }
    http = {
      log_all = false
      log_blocks = true
    }
    l4 = {
      log_all = false
      log_blocks = true
    }
  }
}

# Import an existing cloudflare_zero_trust_gateway_logging:
# terraform import cloudflare_zero_trust_gateway_logging.example '<account_id>'
```

## Responses

### 200

Logging settings update response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "redact_pii": true,
    "settings_by_rule_type": {
      "dns": {
        "log_all": false,
        "log_blocks": true
      },
      "http": {
        "log_all": false,
        "log_blocks": true
      },
      "l4": {
        "log_all": false,
        "log_blocks": true
      }
    }
  }
}
```

- `errors` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.errors.message`; string, required)
- `messages` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.messages.message`; string, required)
- `success` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result`; object, optional)
  - `redact_pii` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.redact_pii`; boolean, optional) — Indicate whether to redact personally identifiable information from activity logging (PII fields include source IP, user email, user ID, device ID, URL, referrer, and user agent).
    - default: `false` · example: `true`
  - `settings_by_rule_type` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type`; object, optional) — Configure logging settings for each rule type.
    - `dns` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.dns`; object, optional) — Configure logging settings for DNS firewall.
      - `log_all` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.dns.log_all`; boolean, optional) — Specify whether to log all requests to this service.
        - default: `false` · example: `false`
      - `log_blocks` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.dns.log_blocks`; boolean, optional) — Specify whether to log only blocking requests to this service.
        - default: `false` · example: `true`
    - `http` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.http`; object, optional) — Configure logging settings for HTTP/HTTPS firewall.
      - `log_all` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.http.log_all`; boolean, optional) — Specify whether to log all requests to this service.
        - default: `false` · example: `false`
      - `log_blocks` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.http.log_blocks`; boolean, optional) — Specify whether to log only blocking requests to this service.
        - default: `false` · example: `true`
    - `l4` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.l4`; object, optional) — Configure logging settings for Network firewall.
      - `log_all` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.l4.log_all`; boolean, optional) — Specify whether to log all requests to this service.
        - default: `false` · example: `false`
      - `log_blocks` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.200.result.settings_by_rule_type.l4.log_blocks`; boolean, optional) — Specify whether to log only blocking requests to this service.
        - default: `false` · example: `true`

### 4XX

Logging settings update response failure.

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

- `errors` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-update-logging-settings-for-the-zero-trust-account.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/logging/methods/update/index.md
