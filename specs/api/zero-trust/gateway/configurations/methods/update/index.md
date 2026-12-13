---
title: "Update Zero Trust account configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Zero Trust account configuration

Path: API Reference › Zero Trust › Gateway › Configurations

`PUT /accounts/{account_id}/gateway/configuration`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/configuration`

Update the current Zero Trust account configuration.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-accounts-update-zero-trust-account-configuration..path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `settings` (`zero-trust-accounts-update-zero-trust-account-configuration..settings`; object, optional) — Specify account settings.
  - `activity_log` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.activity_log`; object, optional, nullable) — Specify activity log settings.
    - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.activity_log.enabled`; boolean, optional, nullable) — Specify whether to log activity.
      - example: `true`
  - `antivirus` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus`; object, optional, nullable) — Specify anti-virus settings.
    - `enabled_download_phase` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus.enabled_download_phase`; boolean, optional, nullable) — Specify whether to enable anti-virus scanning on downloads.
      - example: `false`
    - `enabled_upload_phase` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus.enabled_upload_phase`; boolean, optional, nullable) — Specify whether to enable anti-virus scanning on uploads.
      - example: `false`
    - `fail_closed` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus.fail_closed`; boolean, optional, nullable) — Specify whether to block requests for unscannable files.
      - example: `false`
    - `notification_settings` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus.notification_settings`; object, optional, nullable) — Configure the message the user's device shows during an antivirus scan.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus.notification_settings.enabled`; boolean, optional) — Specify whether to enable notifications.
      - `include_context` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus.notification_settings.include_context`; boolean, optional) — Specify whether to include context information as query parameters.
      - `msg` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus.notification_settings.msg`; string, optional) — Specify the message to show in the notification.
      - `support_url` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.antivirus.notification_settings.support_url`; string, optional) — Specify a URL that directs users to more information. If unset, the notification opens a block page.
  - `block_page` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page`; object, optional, nullable) — Specify block page layout settings.
    - `background_color` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.background_color`; string, optional) — Specify the block page background color in `#rrggbb` format when the mode is customized_block_page.
    - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.enabled`; boolean, optional, nullable) — Specify whether to enable the custom block page.
      - example: `true`
    - `footer_text` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.footer_text`; string, optional) — Specify the block page footer text when the mode is customized_block_page.
      - example: `"--footer--"`
    - `header_text` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.header_text`; string, optional) — Specify the block page header text when the mode is customized_block_page.
      - example: `"--header--"`
    - `include_context` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.include_context`; boolean, optional) — Specify whether to append context to target_uri as query parameters. This applies only when the mode is redirect_uri.
    - `logo_path` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.logo_path`; string, optional) — Specify the full URL to the logo file when the mode is customized_block_page.
      - example: `"https://logos.com/a.png"`
    - `mailto_address` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.mailto_address`; string, optional) — Specify the admin email for users to contact when the mode is customized_block_page.
      - example: `"admin@example.com"`
    - `mailto_subject` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.mailto_subject`; string, optional) — Specify the subject line for emails created from the block page when the mode is customized_block_page.
      - example: `"Blocked User Inquiry"`
    - `mode` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.mode`; string, optional) — Specify whether to redirect users to a Cloudflare-hosted block page or a customer-provided URI.
      - one of `""`, `"customized_block_page"`, `"redirect_uri"` · default: `""`
    - `name` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.name`; string, optional) — Specify the block page title when the mode is customized_block_page.
      - example: `"Cloudflare"`
    - `suppress_footer` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.suppress_footer`; boolean, optional) — Specify whether to suppress detailed information at the bottom of the block page when the mode is customized_block_page.
      - example: `false`
    - `target_uri` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.block_page.target_uri`; string, optional) — Specify the URI to redirect users to when the mode is redirect_uri.
      - format: `uri`
  - `body_scanning` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.body_scanning`; object, optional, nullable) — Specify the DLP inspection mode.
    - `inspection_mode` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.body_scanning.inspection_mode`; string, optional) — Specify the inspection mode as either `deep` or `shallow`.
      - one of `"deep"`, `"shallow"` · example: `"deep"`
  - `browser_isolation` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.browser_isolation`; object, optional, nullable) — Specify Clientless Browser Isolation settings.
    - `non_identity_enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.browser_isolation.non_identity_enabled`; boolean, optional) — Specify whether to enable non-identity onramp support for Browser Isolation.
      - example: `true`
    - `url_browser_isolation_enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.browser_isolation.url_browser_isolation_enabled`; boolean, optional) — Specify whether to enable Clientless Browser Isolation.
      - example: `true`
  - `certificate` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.certificate`; object, optional, nullable) — Specify certificate settings for Gateway TLS interception. If unset, the Cloudflare Root CA handles interception.
    - `id` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.certificate.id`; string, required) — Specify the UUID of the certificate used for interception. Ensure the certificate is available at the edge(previously called 'active'). A nil UUID directs Cloudflare to use the Root CA.
      - example: `"d1b364c5-1311-466e-a194-f0e943e0799f"`
  - `custom_certificate` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.custom_certificate`; object, optional, nullable, deprecated) — Specify custom certificate settings for BYO-PKI. This field is deprecated; use `certificate` instead.
    - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.custom_certificate.enabled`; boolean, required, nullable) — Specify whether to enable a custom certificate authority for signing Gateway traffic.
      - example: `true`
    - `id` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.custom_certificate.id`; string, optional) — Specify the UUID of the certificate (ID from MTLS certificate store).
      - example: `"d1b364c5-1311-466e-a194-f0e943e0799f"`
  - `extended_email_matching` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.extended_email_matching`; object, optional, nullable) — Configures user email settings for firewall policies. When you enable this, the system standardizes email addresses in the identity portion of the rule to match extended email variants in firewall policies. When you disable this setting, the system matches email addresses exactly as you provide them. Enable this setting if your email uses `.` or `+` modifiers.
    - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.extended_email_matching.enabled`; boolean, optional, nullable) — Specify whether to match all variants of user emails (with + or . modifiers) used as criteria in Firewall policies.
      - example: `true`
  - `fips` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.fips`; object, optional, nullable) — Specify FIPS settings.
    - `tls` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.fips.tls`; boolean, optional) — Enforce cipher suites and TLS versions compliant with FIPS 140-2.
      - example: `true`
  - `host_selector` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.host_selector`; object, optional, nullable) — Enable host selection in egress policies.
    - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.host_selector.enabled`; boolean, optional, nullable) — Specify whether to enable filtering via hosts for egress policies.
      - example: `false`
  - `inspection` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.inspection`; object, optional, nullable) — Define the proxy inspection mode.
    - `mode` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.inspection.mode`; string, optional) — Define the proxy inspection mode. 1. static: Gateway applies static inspection to HTTP on TCP(80). With TLS decryption on, Gateway inspects HTTPS traffic on TCP(443) and UDP(443). 2. dynamic: Gateway applies protocol detection to inspect HTTP and HTTPS traffic on any port. TLS decryption must remain on to inspect HTTPS traffic.
      - one of `"static"`, `"dynamic"` · example: `"static"`
  - `max_ttl_secs` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.max_ttl_secs`; integer, optional, nullable) — Account-level cap on DNS response TTLs, in seconds. Gateway rewrites DNS responses so returned record TTLs do not exceed this value. Null means no cap. Each DNS location can inherit, override, or disable it through the location `max_ttl` setting.
    - maximum: `36000` · minimum: `60` · example: `3600`
  - `protocol_detection` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.protocol_detection`; object, optional, nullable) — Specify whether to detect protocols from the initial bytes of client traffic.
    - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.protocol_detection.enabled`; boolean, optional, nullable) — Specify whether to detect protocols from the initial bytes of client traffic.
      - example: `true`
  - `regions` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.regions`; map of zero-trust-gateway\_region-setting, optional, nullable) — Specify per-region TLS interception and certificate settings for Gateway, keyed by Data Localization Suite region key. Relies on the Zero Trust account region setting (`GET`/`PUT /accounts/{account_id}/zerotrust/region`) - the account must select a region before Gateway applies these settings for it.
    - example: `{"wnam":{"certificate":{"id":"d1b364c5-1311-466e-a194-f0e943e0799f"},"tls_decrypt":{"enabled":true}}}`
  - `sandbox` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.sandbox`; object, optional, nullable) — Specify whether to enable the sandbox.
    - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.sandbox.enabled`; boolean, optional, nullable) — Specify whether to enable the sandbox.
      - example: `true`
    - `fallback_action` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.sandbox.fallback_action`; string, optional) — Specify the action to take when the system cannot scan the file.
      - one of `"allow"`, `"block"`
  - `tls_decrypt` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.tls_decrypt`; object, optional, nullable) — Specify whether to inspect encrypted HTTP traffic.
    - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..settings.tls_decrypt.enabled`; boolean, optional) — Specify whether to inspect encrypted HTTP traffic.
      - example: `true`

## Example request

```json
{
  "settings": {
    "activity_log": {
      "enabled": true
    },
    "antivirus": {
      "enabled_download_phase": false,
      "enabled_upload_phase": false,
      "fail_closed": false,
      "notification_settings": {
        "enabled": true,
        "include_context": true,
        "msg": "string",
        "support_url": "string"
      }
    },
    "block_page": {
      "background_color": "string",
      "enabled": true,
      "footer_text": "--footer--",
      "header_text": "--header--",
      "include_context": true,
      "logo_path": "https://logos.com/a.png",
      "mailto_address": "admin@example.com",
      "mailto_subject": "Blocked User Inquiry",
      "mode": "",
      "name": "Cloudflare",
      "suppress_footer": false,
      "target_uri": "http://example.com"
    },
    "body_scanning": {
      "inspection_mode": "deep"
    },
    "browser_isolation": {
      "non_identity_enabled": true,
      "url_browser_isolation_enabled": true
    },
    "certificate": {
      "id": "d1b364c5-1311-466e-a194-f0e943e0799f"
    },
    "custom_certificate": {
      "enabled": true,
      "id": "d1b364c5-1311-466e-a194-f0e943e0799f"
    },
    "extended_email_matching": {
      "enabled": true
    },
    "fips": {
      "tls": true
    },
    "host_selector": {
      "enabled": false
    },
    "inspection": {
      "mode": "static"
    },
    "max_ttl_secs": 3600,
    "protocol_detection": {
      "enabled": true
    },
    "regions": {
      "wnam": {
        "certificate": {
          "id": "d1b364c5-1311-466e-a194-f0e943e0799f"
        },
        "tls_decrypt": {
          "enabled": true
        }
      }
    },
    "sandbox": {
      "enabled": true,
      "fallback_action": "allow"
    },
    "tls_decrypt": {
      "enabled": true
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust gateway configurations update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/configuration \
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

const configuration = await client.zeroTrust.gateway.configurations.update({
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(configuration.created_at);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
configuration = client.zero_trust.gateway.configurations.update(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(configuration.created_at)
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
  configuration, err := client.ZeroTrust.Gateway.Configurations.Update(context.TODO(), zero_trust.GatewayConfigurationUpdateParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", configuration.CreatedAt)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_gateway_settings" "example_zero_trust_gateway_settings" {
  account_id = "699d98642c564d2e855e9661899b7252"
  settings = {
    activity_log = {
      enabled = true
    }
    antivirus = {
      enabled_download_phase = false
      enabled_upload_phase = false
      fail_closed = false
      notification_settings = {
        enabled = true
        include_context = true
        msg = "msg"
        support_url = "support_url"
      }
    }
    block_page = {
      background_color = "background_color"
      enabled = true
      footer_text = "--footer--"
      header_text = "--header--"
      include_context = true
      logo_path = "https://logos.com/a.png"
      mailto_address = "admin@example.com"
      mailto_subject = "Blocked User Inquiry"
      mode = ""
      name = "Cloudflare"
      suppress_footer = false
      target_uri = "https://example.com"
    }
    body_scanning = {
      inspection_mode = "deep"
    }
    browser_isolation = {
      non_identity_enabled = true
      url_browser_isolation_enabled = true
    }
    certificate = {
      id = "d1b364c5-1311-466e-a194-f0e943e0799f"
    }
    custom_certificate = {
      enabled = true
      id = "d1b364c5-1311-466e-a194-f0e943e0799f"
    }
    extended_email_matching = {
      enabled = true
    }
    fips = {
      tls = true
    }
    host_selector = {
      enabled = false
    }
    inspection = {
      mode = "static"
    }
    max_ttl_secs = 3600
    protocol_detection = {
      enabled = true
    }
    sandbox = {
      enabled = true
      fallback_action = "allow"
    }
    tls_decrypt = {
      enabled = true
    }
  }
}

# Import an existing cloudflare_zero_trust_gateway_settings:
# terraform import cloudflare_zero_trust_gateway_settings.example '<account_id>'
```

## Responses

### 200

Zero Trust account configuration response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "settings": {
      "activity_log": {
        "enabled": true
      },
      "antivirus": {
        "enabled_download_phase": false,
        "enabled_upload_phase": false,
        "fail_closed": false,
        "notification_settings": {
          "enabled": true,
          "include_context": true,
          "msg": "string",
          "support_url": "string"
        }
      },
      "block_page": {
        "background_color": "string",
        "enabled": true,
        "footer_text": "--footer--",
        "header_text": "--header--",
        "include_context": true,
        "logo_path": "https://logos.com/a.png",
        "mailto_address": "admin@example.com",
        "mailto_subject": "Blocked User Inquiry",
        "mode": "",
        "name": "Cloudflare",
        "read_only": true,
        "source_account": "string",
        "suppress_footer": false,
        "target_uri": "http://example.com",
        "version": 1
      },
      "body_scanning": {
        "inspection_mode": "deep"
      },
      "browser_isolation": {
        "non_identity_enabled": true,
        "url_browser_isolation_enabled": true
      },
      "certificate": {
        "id": "d1b364c5-1311-466e-a194-f0e943e0799f"
      },
      "custom_certificate": {
        "binding_status": "pending_deployment",
        "enabled": true,
        "id": "d1b364c5-1311-466e-a194-f0e943e0799f",
        "updated_at": "2019-08-24T14:15:22Z"
      },
      "extended_email_matching": {
        "enabled": true,
        "read_only": true,
        "source_account": "string",
        "version": 1
      },
      "fips": {
        "tls": true
      },
      "host_selector": {
        "enabled": false
      },
      "inspection": {
        "mode": "static"
      },
      "max_ttl_secs": 3600,
      "protocol_detection": {
        "enabled": true
      },
      "regions": {
        "wnam": {
          "certificate": {
            "id": "d1b364c5-1311-466e-a194-f0e943e0799f"
          },
          "tls_decrypt": {
            "enabled": true
          }
        }
      },
      "sandbox": {
        "enabled": true,
        "fallback_action": "allow"
      },
      "tls_decrypt": {
        "enabled": true
      }
    },
    "created_at": "2014-01-01T05:20:00.12345Z",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.errors.message`; string, required)
- `messages` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.messages.message`; string, required)
- `success` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result`; object, optional) — Specify account settings.
  - `settings` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings`; object, optional) — Specify account settings.
    - `activity_log` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.activity_log`; object, optional, nullable) — Specify activity log settings.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.activity_log.enabled`; boolean, optional, nullable) — Specify whether to log activity.
        - example: `true`
    - `antivirus` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus`; object, optional, nullable) — Specify anti-virus settings.
      - `enabled_download_phase` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus.enabled_download_phase`; boolean, optional, nullable) — Specify whether to enable anti-virus scanning on downloads.
        - example: `false`
      - `enabled_upload_phase` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus.enabled_upload_phase`; boolean, optional, nullable) — Specify whether to enable anti-virus scanning on uploads.
        - example: `false`
      - `fail_closed` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus.fail_closed`; boolean, optional, nullable) — Specify whether to block requests for unscannable files.
        - example: `false`
      - `notification_settings` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus.notification_settings`; object, optional, nullable) — Configure the message the user's device shows during an antivirus scan.
        - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus.notification_settings.enabled`; boolean, optional) — Specify whether to enable notifications.
        - `include_context` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus.notification_settings.include_context`; boolean, optional) — Specify whether to include context information as query parameters.
        - `msg` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus.notification_settings.msg`; string, optional) — Specify the message to show in the notification.
        - `support_url` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.antivirus.notification_settings.support_url`; string, optional) — Specify a URL that directs users to more information. If unset, the notification opens a block page.
    - `block_page` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page`; object, optional, nullable) — Specify block page layout settings.
      - `background_color` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.background_color`; string, optional) — Specify the block page background color in `#rrggbb` format when the mode is customized_block_page.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.enabled`; boolean, optional, nullable) — Specify whether to enable the custom block page.
        - example: `true`
      - `footer_text` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.footer_text`; string, optional) — Specify the block page footer text when the mode is customized_block_page.
        - example: `"--footer--"`
      - `header_text` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.header_text`; string, optional) — Specify the block page header text when the mode is customized_block_page.
        - example: `"--header--"`
      - `include_context` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.include_context`; boolean, optional) — Specify whether to append context to target_uri as query parameters. This applies only when the mode is redirect_uri.
      - `logo_path` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.logo_path`; string, optional) — Specify the full URL to the logo file when the mode is customized_block_page.
        - example: `"https://logos.com/a.png"`
      - `mailto_address` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.mailto_address`; string, optional) — Specify the admin email for users to contact when the mode is customized_block_page.
        - example: `"admin@example.com"`
      - `mailto_subject` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.mailto_subject`; string, optional) — Specify the subject line for emails created from the block page when the mode is customized_block_page.
        - example: `"Blocked User Inquiry"`
      - `mode` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.mode`; string, optional) — Specify whether to redirect users to a Cloudflare-hosted block page or a customer-provided URI.
        - one of `""`, `"customized_block_page"`, `"redirect_uri"` · default: `""`
      - `name` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.name`; string, optional) — Specify the block page title when the mode is customized_block_page.
        - example: `"Cloudflare"`
      - `read_only` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.read_only`; boolean, optional, nullable) — Indicate that this setting was shared via the Orgs API and read only for the current account.
      - `source_account` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.source_account`; string, optional, nullable) — Indicate the account tag of the account that shared this setting.
      - `suppress_footer` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.suppress_footer`; boolean, optional) — Specify whether to suppress detailed information at the bottom of the block page when the mode is customized_block_page.
        - example: `false`
      - `target_uri` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.target_uri`; string, optional) — Specify the URI to redirect users to when the mode is redirect_uri.
        - format: `uri`
      - `version` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.block_page.version`; integer, optional, nullable) — Indicate the version number of the setting.
        - example: `1`
    - `body_scanning` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.body_scanning`; object, optional, nullable) — Specify the DLP inspection mode.
      - `inspection_mode` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.body_scanning.inspection_mode`; string, optional) — Specify the inspection mode as either `deep` or `shallow`.
        - one of `"deep"`, `"shallow"` · example: `"deep"`
    - `browser_isolation` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.browser_isolation`; object, optional, nullable) — Specify Clientless Browser Isolation settings.
      - `non_identity_enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.browser_isolation.non_identity_enabled`; boolean, optional) — Specify whether to enable non-identity onramp support for Browser Isolation.
        - example: `true`
      - `url_browser_isolation_enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.browser_isolation.url_browser_isolation_enabled`; boolean, optional) — Specify whether to enable Clientless Browser Isolation.
        - example: `true`
    - `certificate` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.certificate`; object, optional, nullable) — Specify certificate settings for Gateway TLS interception. If unset, the Cloudflare Root CA handles interception.
      - `id` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.certificate.id`; string, required) — Specify the UUID of the certificate used for interception. Ensure the certificate is available at the edge(previously called 'active'). A nil UUID directs Cloudflare to use the Root CA.
        - example: `"d1b364c5-1311-466e-a194-f0e943e0799f"`
    - `custom_certificate` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.custom_certificate`; object, optional, nullable, deprecated) — Specify custom certificate settings for BYO-PKI. This field is deprecated; use `certificate` instead.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.custom_certificate.enabled`; boolean, required, nullable) — Specify whether to enable a custom certificate authority for signing Gateway traffic.
        - example: `true`
      - `binding_status` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.custom_certificate.binding_status`; string, optional) — Indicate the internal certificate status.
        - example: `"pending_deployment"`
      - `id` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.custom_certificate.id`; string, optional) — Specify the UUID of the certificate (ID from MTLS certificate store).
        - example: `"d1b364c5-1311-466e-a194-f0e943e0799f"`
      - `updated_at` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.custom_certificate.updated_at`; string, optional)
        - format: `date-time`
    - `extended_email_matching` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.extended_email_matching`; object, optional, nullable) — Configures user email settings for firewall policies. When you enable this, the system standardizes email addresses in the identity portion of the rule to match extended email variants in firewall policies. When you disable this setting, the system matches email addresses exactly as you provide them. Enable this setting if your email uses `.` or `+` modifiers.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.extended_email_matching.enabled`; boolean, optional, nullable) — Specify whether to match all variants of user emails (with + or . modifiers) used as criteria in Firewall policies.
        - example: `true`
      - `read_only` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.extended_email_matching.read_only`; boolean, optional) — Indicate that this setting was shared via the Orgs API and read only for the current account.
      - `source_account` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.extended_email_matching.source_account`; string, optional) — Indicate the account tag of the account that shared this setting.
      - `version` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.extended_email_matching.version`; integer, optional) — Indicate the version number of the setting.
        - example: `1`
    - `fips` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.fips`; object, optional, nullable) — Specify FIPS settings.
      - `tls` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.fips.tls`; boolean, optional) — Enforce cipher suites and TLS versions compliant with FIPS 140-2.
        - example: `true`
    - `host_selector` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.host_selector`; object, optional, nullable) — Enable host selection in egress policies.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.host_selector.enabled`; boolean, optional, nullable) — Specify whether to enable filtering via hosts for egress policies.
        - example: `false`
    - `inspection` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.inspection`; object, optional, nullable) — Define the proxy inspection mode.
      - `mode` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.inspection.mode`; string, optional) — Define the proxy inspection mode. 1. static: Gateway applies static inspection to HTTP on TCP(80). With TLS decryption on, Gateway inspects HTTPS traffic on TCP(443) and UDP(443). 2. dynamic: Gateway applies protocol detection to inspect HTTP and HTTPS traffic on any port. TLS decryption must remain on to inspect HTTPS traffic.
        - one of `"static"`, `"dynamic"` · example: `"static"`
    - `max_ttl_secs` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.max_ttl_secs`; integer, optional, nullable) — Account-level cap on DNS response TTLs, in seconds. Gateway rewrites DNS responses so returned record TTLs do not exceed this value. Null means no cap. Each DNS location can inherit, override, or disable it through the location `max_ttl` setting.
      - maximum: `36000` · minimum: `60` · example: `3600`
    - `protocol_detection` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.protocol_detection`; object, optional, nullable) — Specify whether to detect protocols from the initial bytes of client traffic.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.protocol_detection.enabled`; boolean, optional, nullable) — Specify whether to detect protocols from the initial bytes of client traffic.
        - example: `true`
    - `regions` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.regions`; map of zero-trust-gateway\_region-setting, optional, nullable) — Specify per-region TLS interception and certificate settings for Gateway, keyed by Data Localization Suite region key. Relies on the Zero Trust account region setting (`GET`/`PUT /accounts/{account_id}/zerotrust/region`) - the account must select a region before Gateway applies these settings for it.
      - example: `{"wnam":{"certificate":{"id":"d1b364c5-1311-466e-a194-f0e943e0799f"},"tls_decrypt":{"enabled":true}}}`
    - `sandbox` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.sandbox`; object, optional, nullable) — Specify whether to enable the sandbox.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.sandbox.enabled`; boolean, optional, nullable) — Specify whether to enable the sandbox.
        - example: `true`
      - `fallback_action` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.sandbox.fallback_action`; string, optional) — Specify the action to take when the system cannot scan the file.
        - one of `"allow"`, `"block"`
    - `tls_decrypt` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.tls_decrypt`; object, optional, nullable) — Specify whether to inspect encrypted HTTP traffic.
      - `enabled` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.settings.tls_decrypt.enabled`; boolean, optional) — Specify whether to inspect encrypted HTTP traffic.
        - example: `true`
  - `created_at` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `updated_at` (`zero-trust-accounts-update-zero-trust-account-configuration..response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Zero Trust account configuration response failure.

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

- `errors` (`zero-trust-accounts-update-zero-trust-account-configuration..response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-update-zero-trust-account-configuration..response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-zero-trust-account-configuration..response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-zero-trust-account-configuration..response.4XX.messages.message`; string, required)
- `result` (`zero-trust-accounts-update-zero-trust-account-configuration..response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-update-zero-trust-account-configuration..response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/configurations/methods/update/index.md
