---
title: "Update your Zero Trust organization"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update your Zero Trust organization

Path: API Reference › Zero Trust › Organization

`PUT /{account_or_zone}/{account_or_zone_id}/access/organizations`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/organizations`

Updates the configuration for your Zero Trust organization.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`zero-trust-organization-update-your-zero-trust-organization.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`zero-trust-organization-update-your-zero-trust-organization.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `allow_authenticate_via_warp` (`zero-trust-organization-update-your-zero-trust-organization.allow_authenticate_via_warp`; boolean, optional) — When set to true, users can authenticate via WARP for any application in your organization. Application settings will take precedence over this value.
  - default: `false` · example: `"false"`
- `auth_domain` (`zero-trust-organization-update-your-zero-trust-organization.auth_domain`; string, optional) — The unique subdomain assigned to your Zero Trust organization. If omitted on creation, a unique subdomain is auto-generated in the format `adjective-noun-hex4` (e.g. `frosty-moon-7a3b.cloudflareaccess.com`).
  - example: `"test.cloudflareaccess.com"`
- `auto_redirect_to_identity` (`zero-trust-organization-update-your-zero-trust-organization.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login.
  - default: `false`
- `custom_pages` (`zero-trust-organization-update-your-zero-trust-organization.custom_pages`; object, optional)
  - `forbidden` (`zero-trust-organization-update-your-zero-trust-organization.custom_pages.forbidden`; string, optional) — The uid of the custom page to use when a user is denied access after failing a non-identity rule.
    - example: `"699d98642c564d2e855e9661899b7252"`
  - `identity_denied` (`zero-trust-organization-update-your-zero-trust-organization.custom_pages.identity_denied`; string, optional) — The uid of the custom page to use when a user is denied access.
    - example: `"699d98642c564d2e855e9661899b7252"`
- `deny_unmatched_requests` (`zero-trust-organization-update-your-zero-trust-organization.deny_unmatched_requests`; boolean, optional) — Determines whether to deny all requests to Cloudflare-protected resources that lack an associated Access application. If enabled, you must explicitly configure an Access application and policy to allow traffic to your Cloudflare-protected resources. For domains you want to be public across all subdomains, add the domain to the `deny_unmatched_requests_exempted_zone_names` array.
  - example: `"true"`
- `deny_unmatched_requests_exempted_zone_names` (`zero-trust-organization-update-your-zero-trust-organization.deny_unmatched_requests_exempted_zone_names`; array of string, optional) — Contains zone names to exempt from the `deny_unmatched_requests` feature. Requests to a subdomain in an exempted zone will block unauthenticated traffic by default if there is a configured Access application and policy that matches the request.
  - example: `["example.com"]`
- `disable_end_user_app_creation` (`zero-trust-organization-update-your-zero-trust-organization.disable_end_user_app_creation`; boolean, optional) — Whether creation of end user applications is disabled for this organization.
  - default: `false` · example: `false`
- `is_ui_read_only` (`zero-trust-organization-update-your-zero-trust-organization.is_ui_read_only`; boolean, optional) — Lock all settings as Read-Only in the Dashboard, regardless of user permission. Updates may only be made via the API or Terraform for this account when enabled.
  - default: `false` · example: `"false"`
- `login_design` (`zero-trust-organization-update-your-zero-trust-organization.login_design`; object, optional)
  - `background_color` (`zero-trust-organization-update-your-zero-trust-organization.login_design.background_color`; string, optional) — The background color on your login page.
    - example: `"#c5ed1b"`
  - `footer_text` (`zero-trust-organization-update-your-zero-trust-organization.login_design.footer_text`; string, optional) — The text at the bottom of your login page.
    - example: `"This is an example description."`
  - `header_text` (`zero-trust-organization-update-your-zero-trust-organization.login_design.header_text`; string, optional) — The text at the top of your login page.
    - example: `"This is an example description."`
  - `logo_path` (`zero-trust-organization-update-your-zero-trust-organization.login_design.logo_path`; string, optional) — The URL of the logo on your login page.
    - example: `"https://example.com/logo.png"`
  - `text_color` (`zero-trust-organization-update-your-zero-trust-organization.login_design.text_color`; string, optional) — The text color on your login page.
    - example: `"#c5ed1b"`
- `mfa_config` (`zero-trust-organization-update-your-zero-trust-organization.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings for an organization.
  - `allowed_authenticators` (`zero-trust-organization-update-your-zero-trust-organization.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with. The `piv_key` and `ssh_fido2_key` values are supported only for infrastructure applications.
    - one of `"totp"`, `"biometrics"`, `"security_key"`, `"piv_key"`, `"ssh_fido2_key"` · example: `["totp","biometrics","security_key"]`
  - `amr_matching_session_duration` (`zero-trust-organization-update-your-zero-trust-organization.mfa_config.amr_matching_session_duration`; string, optional) — Allows a user to skip MFA via Authentication Method Reference (AMR) matching when the AMR claim provided by the IdP the user used to authenticate contains "mfa". Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days).
    - example: `"12h"`
  - `required_aaguids` (`zero-trust-organization-update-your-zero-trust-organization.mfa_config.required_aaguids`; string, optional) — Specifies a Cloudflare List of required FIDO2 authenticator device AAGUIDs.
    - format: `uuid` · example: `"2fc0579f-8113-47ea-b116-bb5a8db9202a"`
  - `session_duration` (`zero-trust-organization-update-your-zero-trust-organization.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
    - example: `"24h"`
- `mfa_piv_key_requirements` (`zero-trust-organization-update-your-zero-trust-organization.mfa_piv_key_requirements`; object, optional) — Configures PIV key requirements for MFA using hardware security keys.
  - `pin_policy` (`zero-trust-organization-update-your-zero-trust-organization.mfa_piv_key_requirements.pin_policy`; string, optional) — Defines when a PIN is required to use the SSH key. Valid values: `never` (no PIN required), `once` (PIN required once per session), `always` (PIN required for each use).
    - one of `"never"`, `"once"`, `"always"` · example: `"always"`
  - `require_fips_device` (`zero-trust-organization-update-your-zero-trust-organization.mfa_piv_key_requirements.require_fips_device`; boolean, optional) — Requires the PIV key to be stored on a FIPS 140-2 Level 1 or higher validated device.
    - example: `true`
  - `ssh_key_size` (`zero-trust-organization-update-your-zero-trust-organization.mfa_piv_key_requirements.ssh_key_size`; array of integer, optional) — Specifies the allowed SSH key sizes in bits. Valid sizes depend on key type. Ed25519 has a fixed key size and does not accept this parameter.
    - one of `256`, `384`, `521`, `2048`, `3072`, `4096` · example: `[256,2048]`
  - `ssh_key_type` (`zero-trust-organization-update-your-zero-trust-organization.mfa_piv_key_requirements.ssh_key_type`; array of string, optional) — Specifies the allowed SSH key types. Valid values are `ecdsa`, `ed25519`, and `rsa`.
    - one of `"ecdsa"`, `"ed25519"`, `"rsa"` · example: `["ecdsa","rsa"]`
  - `touch_policy` (`zero-trust-organization-update-your-zero-trust-organization.mfa_piv_key_requirements.touch_policy`; string, optional) — Defines when physical touch is required to use the SSH key. Valid values: `never` (no touch required), `always` (touch required for each use), `cached` (touch cached for 15 seconds).
    - one of `"never"`, `"always"`, `"cached"` · example: `"always"`
- `mfa_required_for_all_apps` (`zero-trust-organization-update-your-zero-trust-organization.mfa_required_for_all_apps`; boolean, optional) — Determines whether global MFA settings apply to applications by default. The organization must have MFA enabled with at least one authentication method and a session duration configured. Note: 'allowed_authenticators' cannot contain only the infrastructure SSH authenticators ('piv_key' and 'ssh_fido2_key') if the organization has any non-infrastructure applications.
  - default: `false` · example: `false`
- `name` (`zero-trust-organization-update-your-zero-trust-organization.name`; string, optional) — The name of your Zero Trust organization. When omitted on creation, defaults to the provided auth_domain; when both are omitted, defaults to the auto-generated subdomain slug (e.g. frosty-moon-7a3b).
  - example: `"Widget Corps Internal Applications"`
- `service_token_inactivity` (`zero-trust-organization-update-your-zero-trust-organization.service_token_inactivity`; object, optional) — Configures automatic enforcement for inactive service tokens. A service token is inactive if it has not successfully authenticated with an Access application during the selected inactivity period. This setting applies to every service token in your Zero Trust account. Service tokens referenced by a policy or application are not deleted.
  - `action` (`zero-trust-organization-update-your-zero-trust-organization.service_token_inactivity.action`; string, required) — The action applied to an inactive service token.
    - one of `"disable"`, `"delete"` · example: `"disable"`
  - `enabled` (`zero-trust-organization-update-your-zero-trust-organization.service_token_inactivity.enabled`; boolean, required) — Whether automatic enforcement for inactive service tokens is enabled.
    - example: `true`
  - `inactivity_threshold_days` (`zero-trust-organization-update-your-zero-trust-organization.service_token_inactivity.inactivity_threshold_days`; integer, required) — The number of days a service token must be inactive before the configured action is applied.
    - maximum: `365` · minimum: `30` · example: `30`
- `session_duration` (`zero-trust-organization-update-your-zero-trust-organization.session_duration`; string, optional) — The amount of time that tokens issued for applications will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
  - example: `"24h"`
- `strict_service_token_auth` (`zero-trust-organization-update-your-zero-trust-organization.strict_service_token_auth`; boolean, optional) — Enables new behaviors for requests made with Access service tokens. Unauthorized requests emit audit logs, and return a 401 or 403 status code in the response instead of redirecting to the login page. Successful requests no longer receive a CF_Authorization cookie in the response. Zero Trust organizations created on or after October 5, 2026 will have this setting enabled by default, and cannot disable it.
  - example: `true`
- `ui_read_only_toggle_reason` (`zero-trust-organization-update-your-zero-trust-organization.ui_read_only_toggle_reason`; string, optional) — A description of the reason why the UI read only field is being toggled.
  - example: `"Temporarily turn off the UI read only lock to make a change via the UI"`
- `user_seat_expiration_inactive_time` (`zero-trust-organization-update-your-zero-trust-organization.user_seat_expiration_inactive_time`; string, optional) — The amount of time a user seat is inactive before it expires. When the user seat exceeds the set time of inactivity, the user is removed as an active seat and no longer counts against your Teams seat count. Minimum value for this setting is 1 month (730h). Must be in the format `300ms` or `2h45m`. Valid time units are: `ns`, `us` (or `µs`), `ms`, `s`, `m`, `h`.
  - example: `"730h"`
- `warp_auth_non_browser_401` (`zero-trust-organization-update-your-zero-trust-organization.warp_auth_non_browser_401`; boolean, optional) — When enabled, unsuccessful WARP authentication requests with a non-HTML Accept header return a 401 response instead of redirecting to the login page.
  - default: `false` · example: `false`
- `warp_auth_session_duration` (`zero-trust-organization-update-your-zero-trust-organization.warp_auth_session_duration`; string, optional) — The amount of time that tokens issued for applications will be valid. Must be in the format `30m` or `2h45m`. Valid time units are: m, h.
  - example: `"24h"`

## Example request

```json
{
  "allow_authenticate_via_warp": "false",
  "auth_domain": "test.cloudflareaccess.com",
  "auto_redirect_to_identity": false,
  "custom_pages": {
    "forbidden": "699d98642c564d2e855e9661899b7252",
    "identity_denied": "699d98642c564d2e855e9661899b7252"
  },
  "deny_unmatched_requests": "true",
  "deny_unmatched_requests_exempted_zone_names": [
    "example.com"
  ],
  "disable_end_user_app_creation": false,
  "is_ui_read_only": "false",
  "login_design": {
    "background_color": "#c5ed1b",
    "footer_text": "This is an example description.",
    "header_text": "This is an example description.",
    "logo_path": "https://example.com/logo.png",
    "text_color": "#c5ed1b"
  },
  "mfa_config": {
    "allowed_authenticators": [
      "totp",
      "biometrics",
      "security_key"
    ],
    "amr_matching_session_duration": "12h",
    "required_aaguids": "2fc0579f-8113-47ea-b116-bb5a8db9202a",
    "session_duration": "24h"
  },
  "mfa_piv_key_requirements": {
    "pin_policy": "always",
    "require_fips_device": true,
    "ssh_key_size": [
      256,
      2048
    ],
    "ssh_key_type": [
      "ecdsa",
      "rsa"
    ],
    "touch_policy": "always"
  },
  "mfa_required_for_all_apps": false,
  "name": "Widget Corps Internal Applications",
  "service_token_inactivity": {
    "action": "disable",
    "enabled": true,
    "inactivity_threshold_days": 30
  },
  "session_duration": "24h",
  "strict_service_token_auth": true,
  "ui_read_only_toggle_reason": "Temporarily turn off the UI read only lock to make a change via the UI",
  "user_seat_expiration_inactive_time": "730h",
  "warp_auth_non_browser_401": false,
  "warp_auth_session_duration": "24h"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust organization update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/organizations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"allow_authenticate_via_warp":"false","auth_domain":"test.cloudflareaccess.com","deny_unmatched_requests":"true","deny_unmatched_requests_exempted_zone_names":["example.com"],"disable_end_user_app_creation":false,"is_ui_read_only":"false","mfa_required_for_all_apps":false,"name":"Widget Corps Internal Applications","session_duration":"24h","strict_service_token_auth":true,"ui_read_only_toggle_reason":"Temporarily turn off the UI read only lock to make a change via the UI","user_seat_expiration_inactive_time":"730h","warp_auth_non_browser_401":false,"warp_auth_session_duration":"24h"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const organization = await client.zeroTrust.organizations.update({ account_id: 'account_id' });

console.log(organization.auto_redirect_to_identity);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
organization = client.zero_trust.organizations.update(
    account_id="account_id",
)
print(organization.auto_redirect_to_identity)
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
  organization, err := client.ZeroTrust.Organizations.Update(context.TODO(), zero_trust.OrganizationUpdateParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", organization.AutoRedirectToIdentity)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_organization" "example_zero_trust_organization" {
  zone_id = "zone_id"
  allow_authenticate_via_warp = true
  auth_domain = "test.cloudflareaccess.com"
  auto_redirect_to_identity = true
  custom_pages = {
    forbidden = "699d98642c564d2e855e9661899b7252"
    identity_denied = "699d98642c564d2e855e9661899b7252"
  }
  deny_unmatched_requests = true
  deny_unmatched_requests_exempted_zone_names = ["example.com"]
  disable_end_user_app_creation = false
  is_ui_read_only = true
  login_design = {
    background_color = "#c5ed1b"
    footer_text = "This is an example description."
    header_text = "This is an example description."
    logo_path = "https://example.com/logo.png"
    text_color = "#c5ed1b"
  }
  mfa_config = {
    allowed_authenticators = ["totp", "biometrics", "security_key"]
    amr_matching_session_duration = "12h"
    required_aaguids = "2fc0579f-8113-47ea-b116-bb5a8db9202a"
    session_duration = "24h"
  }
  mfa_piv_key_requirements = {
    pin_policy = "always"
    require_fips_device = true
    ssh_key_size = [256, 2048]
    ssh_key_type = ["ecdsa", "rsa"]
    touch_policy = "always"
  }
  mfa_required_for_all_apps = false
  name = "Widget Corps Internal Applications"
  service_token_inactivity = {
    action = "disable"
    enabled = true
    inactivity_threshold_days = 30
  }
  session_duration = "24h"
  strict_service_token_auth = true
  ui_read_only_toggle_reason = "Temporarily turn off the UI read only lock to make a change via the UI"
  user_seat_expiration_inactive_time = "730h"
  warp_auth_non_browser_401 = false
  warp_auth_session_duration = "24h"
}

# Import an existing cloudflare_zero_trust_organization:
# terraform import cloudflare_zero_trust_organization.example '<account_id>'
```

## Responses

### 200

Update your Zero Trust organization response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "allow_authenticate_via_warp": "false",
    "auth_domain": "test.cloudflareaccess.com",
    "auto_redirect_to_identity": false,
    "created_at": "2014-01-01T05:20:00.12345Z",
    "custom_pages": {
      "forbidden": "699d98642c564d2e855e9661899b7252",
      "identity_denied": "699d98642c564d2e855e9661899b7252"
    },
    "deny_unmatched_requests": "true",
    "deny_unmatched_requests_exempted_zone_names": [
      "example.com"
    ],
    "disable_end_user_app_creation": false,
    "is_ui_read_only": "false",
    "login_design": {
      "background_color": "#c5ed1b",
      "footer_text": "This is an example description.",
      "header_text": "This is an example description.",
      "logo_path": "https://example.com/logo.png",
      "text_color": "#c5ed1b"
    },
    "mfa_config": {
      "allowed_authenticators": [
        "totp",
        "biometrics",
        "security_key"
      ],
      "amr_matching_session_duration": "12h",
      "required_aaguids": "2fc0579f-8113-47ea-b116-bb5a8db9202a",
      "session_duration": "24h"
    },
    "mfa_piv_key_requirements": {
      "pin_policy": "always",
      "require_fips_device": true,
      "ssh_key_size": [
        256,
        2048
      ],
      "ssh_key_type": [
        "ecdsa",
        "rsa"
      ],
      "touch_policy": "always"
    },
    "mfa_required_for_all_apps": false,
    "name": "Widget Corps Internal Applications",
    "service_token_inactivity": {
      "action": "disable",
      "enabled": true,
      "inactivity_threshold_days": 30
    },
    "session_duration": "24h",
    "strict_service_token_auth": true,
    "ui_read_only_toggle_reason": "Temporarily turn off the UI read only lock to make a change via the UI",
    "updated_at": "2014-01-01T05:20:00.12345Z",
    "user_seat_expiration_inactive_time": "730h",
    "warp_auth_non_browser_401": false,
    "warp_auth_session_duration": "24h"
  }
}
```

- `errors` (`zero-trust-organization-update-your-zero-trust-organization.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-organization-update-your-zero-trust-organization.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-organization-update-your-zero-trust-organization.response.200.errors.message`; string, required)
  - `documentation_url` (`zero-trust-organization-update-your-zero-trust-organization.response.200.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-organization-update-your-zero-trust-organization.response.200.errors.source`; object, optional)
    - `pointer` (`zero-trust-organization-update-your-zero-trust-organization.response.200.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-organization-update-your-zero-trust-organization.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-organization-update-your-zero-trust-organization.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-organization-update-your-zero-trust-organization.response.200.messages.message`; string, required)
  - `documentation_url` (`zero-trust-organization-update-your-zero-trust-organization.response.200.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-organization-update-your-zero-trust-organization.response.200.messages.source`; object, optional)
    - `pointer` (`zero-trust-organization-update-your-zero-trust-organization.response.200.messages.source.pointer`; string, optional)
- `success` (`zero-trust-organization-update-your-zero-trust-organization.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result`; object, optional)
  - `allow_authenticate_via_warp` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.allow_authenticate_via_warp`; boolean, optional) — When set to true, users can authenticate via WARP for any application in your organization. Application settings will take precedence over this value.
    - default: `false` · example: `"false"`
  - `auth_domain` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.auth_domain`; string, optional) — The unique subdomain assigned to your Zero Trust organization. If omitted on creation, a unique subdomain is auto-generated in the format `adjective-noun-hex4` (e.g. `frosty-moon-7a3b.cloudflareaccess.com`).
    - example: `"test.cloudflareaccess.com"`
  - `auto_redirect_to_identity` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login.
    - default: `false`
  - `created_at` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `custom_pages` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.custom_pages`; object, optional)
    - `forbidden` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.custom_pages.forbidden`; string, optional) — The uid of the custom page to use when a user is denied access after failing a non-identity rule.
      - example: `"699d98642c564d2e855e9661899b7252"`
    - `identity_denied` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.custom_pages.identity_denied`; string, optional) — The uid of the custom page to use when a user is denied access.
      - example: `"699d98642c564d2e855e9661899b7252"`
  - `deny_unmatched_requests` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.deny_unmatched_requests`; boolean, optional) — Determines whether to deny all requests to Cloudflare-protected resources that lack an associated Access application. If enabled, you must explicitly configure an Access application and policy to allow traffic to your Cloudflare-protected resources. For domains you want to be public across all subdomains, add the domain to the `deny_unmatched_requests_exempted_zone_names` array.
    - example: `"true"`
  - `deny_unmatched_requests_exempted_zone_names` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.deny_unmatched_requests_exempted_zone_names`; array of string, optional) — Contains zone names to exempt from the `deny_unmatched_requests` feature. Requests to a subdomain in an exempted zone will block unauthenticated traffic by default if there is a configured Access application and policy that matches the request.
    - example: `["example.com"]`
  - `disable_end_user_app_creation` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.disable_end_user_app_creation`; boolean, optional) — Whether creation of end user applications is disabled for this organization.
    - default: `false` · example: `false`
  - `is_ui_read_only` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.is_ui_read_only`; boolean, optional) — Lock all settings as Read-Only in the Dashboard, regardless of user permission. Updates may only be made via the API or Terraform for this account when enabled.
    - default: `false` · example: `"false"`
  - `login_design` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.login_design`; object, optional)
    - `background_color` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.login_design.background_color`; string, optional) — The background color on your login page.
      - example: `"#c5ed1b"`
    - `footer_text` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.login_design.footer_text`; string, optional) — The text at the bottom of your login page.
      - example: `"This is an example description."`
    - `header_text` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.login_design.header_text`; string, optional) — The text at the top of your login page.
      - example: `"This is an example description."`
    - `logo_path` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.login_design.logo_path`; string, optional) — The URL of the logo on your login page.
      - example: `"https://example.com/logo.png"`
    - `text_color` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.login_design.text_color`; string, optional) — The text color on your login page.
      - example: `"#c5ed1b"`
  - `mfa_config` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings for an organization.
    - `allowed_authenticators` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with. The `piv_key` and `ssh_fido2_key` values are supported only for infrastructure applications.
      - one of `"totp"`, `"biometrics"`, `"security_key"`, `"piv_key"`, `"ssh_fido2_key"` · example: `["totp","biometrics","security_key"]`
    - `amr_matching_session_duration` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_config.amr_matching_session_duration`; string, optional) — Allows a user to skip MFA via Authentication Method Reference (AMR) matching when the AMR claim provided by the IdP the user used to authenticate contains "mfa". Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days).
      - example: `"12h"`
    - `required_aaguids` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_config.required_aaguids`; string, optional) — Specifies a Cloudflare List of required FIDO2 authenticator device AAGUIDs.
      - format: `uuid` · example: `"2fc0579f-8113-47ea-b116-bb5a8db9202a"`
    - `session_duration` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
      - example: `"24h"`
  - `mfa_piv_key_requirements` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_piv_key_requirements`; object, optional) — Configures PIV key requirements for MFA using hardware security keys.
    - `pin_policy` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_piv_key_requirements.pin_policy`; string, optional) — Defines when a PIN is required to use the SSH key. Valid values: `never` (no PIN required), `once` (PIN required once per session), `always` (PIN required for each use).
      - one of `"never"`, `"once"`, `"always"` · example: `"always"`
    - `require_fips_device` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_piv_key_requirements.require_fips_device`; boolean, optional) — Requires the PIV key to be stored on a FIPS 140-2 Level 1 or higher validated device.
      - example: `true`
    - `ssh_key_size` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_piv_key_requirements.ssh_key_size`; array of integer, optional) — Specifies the allowed SSH key sizes in bits. Valid sizes depend on key type. Ed25519 has a fixed key size and does not accept this parameter.
      - one of `256`, `384`, `521`, `2048`, `3072`, `4096` · example: `[256,2048]`
    - `ssh_key_type` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_piv_key_requirements.ssh_key_type`; array of string, optional) — Specifies the allowed SSH key types. Valid values are `ecdsa`, `ed25519`, and `rsa`.
      - one of `"ecdsa"`, `"ed25519"`, `"rsa"` · example: `["ecdsa","rsa"]`
    - `touch_policy` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_piv_key_requirements.touch_policy`; string, optional) — Defines when physical touch is required to use the SSH key. Valid values: `never` (no touch required), `always` (touch required for each use), `cached` (touch cached for 15 seconds).
      - one of `"never"`, `"always"`, `"cached"` · example: `"always"`
  - `mfa_required_for_all_apps` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.mfa_required_for_all_apps`; boolean, optional) — Determines whether global MFA settings apply to applications by default. The organization must have MFA enabled with at least one authentication method and a session duration configured. Note: 'allowed_authenticators' cannot contain only the infrastructure SSH authenticators ('piv_key' and 'ssh_fido2_key') if the organization has any non-infrastructure applications.
    - default: `false` · example: `false`
  - `name` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.name`; string, optional) — The name of your Zero Trust organization. When omitted on creation, defaults to the provided auth_domain; when both are omitted, defaults to the auto-generated subdomain slug (e.g. frosty-moon-7a3b).
    - example: `"Widget Corps Internal Applications"`
  - `service_token_inactivity` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.service_token_inactivity`; object, optional) — Configures automatic enforcement for inactive service tokens. A service token is inactive if it has not successfully authenticated with an Access application during the selected inactivity period. This setting applies to every service token in your Zero Trust account. Service tokens referenced by a policy or application are not deleted.
    - `action` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.service_token_inactivity.action`; string, required) — The action applied to an inactive service token.
      - one of `"disable"`, `"delete"` · example: `"disable"`
    - `enabled` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.service_token_inactivity.enabled`; boolean, required) — Whether automatic enforcement for inactive service tokens is enabled.
      - example: `true`
    - `inactivity_threshold_days` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.service_token_inactivity.inactivity_threshold_days`; integer, required) — The number of days a service token must be inactive before the configured action is applied.
      - maximum: `365` · minimum: `30` · example: `30`
  - `session_duration` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.session_duration`; string, optional) — The amount of time that tokens issued for applications will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
    - example: `"24h"`
  - `strict_service_token_auth` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.strict_service_token_auth`; boolean, optional) — Enables new behaviors for requests made with Access service tokens. Unauthorized requests emit audit logs, and return a 401 or 403 status code in the response instead of redirecting to the login page. Successful requests no longer receive a CF_Authorization cookie in the response. Zero Trust organizations created on or after October 5, 2026 will have this setting enabled by default, and cannot disable it.
    - example: `true`
  - `ui_read_only_toggle_reason` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.ui_read_only_toggle_reason`; string, optional) — A description of the reason why the UI read only field is being toggled.
    - example: `"Temporarily turn off the UI read only lock to make a change via the UI"`
  - `updated_at` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `user_seat_expiration_inactive_time` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.user_seat_expiration_inactive_time`; string, optional) — The amount of time a user seat is inactive before it expires. When the user seat exceeds the set time of inactivity, the user is removed as an active seat and no longer counts against your Teams seat count. Minimum value for this setting is 1 month (730h). Must be in the format `300ms` or `2h45m`. Valid time units are: `ns`, `us` (or `µs`), `ms`, `s`, `m`, `h`.
    - example: `"730h"`
  - `warp_auth_non_browser_401` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.warp_auth_non_browser_401`; boolean, optional) — When enabled, unsuccessful WARP authentication requests with a non-HTML Accept header return a 401 response instead of redirecting to the login page.
    - default: `false` · example: `false`
  - `warp_auth_session_duration` (`zero-trust-organization-update-your-zero-trust-organization.response.200.result.warp_auth_session_duration`; string, optional) — The amount of time that tokens issued for applications will be valid. Must be in the format `30m` or `2h45m`. Valid time units are: m, h.
    - example: `"24h"`

### 4XX

Update your Zero Trust organization response failure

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

- `errors` (`zero-trust-organization-update-your-zero-trust-organization.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-organization-update-your-zero-trust-organization.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-organization-update-your-zero-trust-organization.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-organization-update-your-zero-trust-organization.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/organization/methods/update/index.md
