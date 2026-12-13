---
title: "Create a device settings profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a device settings profile

Path: API Reference › Zero Trust › Devices › Profiles › Custom

`POST /accounts/{account_id}/devices/policy`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/policy`

Creates a device settings profile to be applied to certain devices matching the criteria.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`devices-create-device-settings-policy.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `name` (`devices-create-device-settings-policy.name`; string, required) — The name of the device settings profile.
  - maxLength: `100` · example: `"Allow Developers"`
- `allow_mode_switch` (`devices-create-device-settings-policy.allow_mode_switch`; boolean, optional) — Whether to allow the user to switch WARP between modes.
  - default: `false` · example: `true`
- `allow_updates` (`devices-create-device-settings-policy.allow_updates`; boolean, optional) — Whether to receive update notifications when a new version of the client is available.
  - default: `false` · example: `true`
- `allowed_to_leave` (`devices-create-device-settings-policy.allowed_to_leave`; boolean, optional) — Whether to allow devices to leave the organization.
  - default: `true` · example: `true`
- `always_exclude` (`devices-create-device-settings-policy.always_exclude`; array of object, optional, nullable, deprecated) — Deprecated and unused. This field is ignored by the server.
- `always_include` (`devices-create-device-settings-policy.always_include`; array of object, optional, nullable, deprecated) — Deprecated and unused. This field is ignored by the server.
- `auto_connect` (`devices-create-device-settings-policy.auto_connect`; number, optional) — The amount of time in seconds to reconnect after having been disabled.
  - default: `0` · example: `0`
- `browser_extension_config` (`devices-create-device-settings-policy.browser_extension_config`; object, optional, nullable) — Browser extension proxy settings. Required when profile_type is browser_extension and invalid for WARP profiles.
  - `proxy_control` (`devices-create-device-settings-policy.browser_extension_config.proxy_control`; string, required) — Whether the user may disable the browser extension proxy.
    - one of `"unlocked"`, `"locked"`
  - `proxy_enabled` (`devices-create-device-settings-policy.browser_extension_config.proxy_enabled`; boolean, required) — Whether the browser extension proxy is active.
- `captive_portal` (`devices-create-device-settings-policy.captive_portal`; number, optional) — Turn on the captive portal after the specified amount of time.
  - default: `180` · example: `180`
- `default` (`devices-create-device-settings-policy.default`; boolean, optional) — Whether the policy is the account default. WARP group profiles cannot set this field.
  - default: `false` · example: `false`
- `description` (`devices-create-device-settings-policy.description`; string, optional) — A description of the policy.
  - maxLength: `500` · default: `""` · example: `"Policy for test teams."`
- `disable_auto_fallback` (`devices-create-device-settings-policy.disable_auto_fallback`; boolean, optional) — If the `dns_server` field of a fallback domain is not present, the client will fall back to a best guess of the default/system DNS resolvers unless this policy option is set to `true`.
  - default: `false` · example: `true`
- `dns_search_suffixes` (`devices-create-device-settings-policy.dns_search_suffixes`; array of object, optional) — List of DNS search suffixes to apply to clients. Suffixes are evaluated in order. Use an empty array to clear.
  - default: `[]`
  - `suffix` (`devices-create-device-settings-policy.dns_search_suffixes.suffix`; string, required) — The DNS search suffix to append when resolving short hostnames.
    - example: `"internal.corp"`
  - `description` (`devices-create-device-settings-policy.dns_search_suffixes.description`; string, optional) — A description of the DNS search suffix.
    - example: `"Example internal domains"`
- `enable_device_credential_authentication` (`devices-create-device-settings-policy.enable_device_credential_authentication`; boolean, optional) — Determines whether the WARP client can silently reauthenticate the user with device credentials (Microsoft Entra) instead of prompting for browser-based reauthentication.
  - default: `false` · example: `false`
- `enable_netbt` (`devices-create-device-settings-policy.enable_netbt`; boolean, optional) — Determines whether NetBIOS over TCP/IP (NetBT) is enabled on the WARP tunnel interface. (Windows only). NetBT is disabled by default for security reasons.
  - default: `false` · example: `false`
- `enabled` (`devices-create-device-settings-policy.enabled`; boolean, optional) — Whether the policy will be applied to matching devices.
  - default: `true` · example: `true`
- `exclude` (`devices-create-device-settings-policy.exclude`; array of object, optional) — List of routes excluded in the WARP client's tunnel. Both 'exclude' and 'include' cannot be set in the same request.
  - `address` (`devices-create-device-settings-policy.exclude.address`; string, optional) — The address in CIDR format to exclude from the tunnel. If `address` is present, `host` must not be present.
    - example: `"192.0.2.0/24"`
  - `description` (`devices-create-device-settings-policy.exclude.description`; string, optional, nullable) — A description of the Split Tunnel item, displayed in the client UI. Null is treated as an empty description.
    - maxLength: `100` · example: `"Exclude testing domains from the tunnel"`
  - `host` (`devices-create-device-settings-policy.exclude.host`; string, optional) — The domain name to exclude from the tunnel. If `host` is present, `address` must not be present.
    - example: `"*.example.com"`
- `exclude_office_ips` (`devices-create-device-settings-policy.exclude_office_ips`; boolean, optional) — Whether to add Microsoft IPs to Split Tunnel exclusions.
  - default: `false` · example: `true`
- `fallback_domains` (`devices-create-device-settings-policy.fallback_domains`; array of object, optional)
  - default: `[{"suffix":"intranet"},{"suffix":"internal"},{"suffix":"private"},{"suffix":"localdomain"},{"suffix":"domain"},{"suffix":"lan"},{"suffix":"home"},{"suffix":"host"},{"suffix":"corp"},{"suffix":"local"},{"suffix":"localhost"},{"suffix":"home.arpa"},{"suffix":"invalid"},{"suffix":"test"}]`
  - `suffix` (`devices-create-device-settings-policy.fallback_domains.suffix`; string, required) — The domain suffix to match when resolving locally.
    - example: `"example.com"`
  - `description` (`devices-create-device-settings-policy.fallback_domains.description`; string, optional, nullable) — A description of the fallback domain, displayed in the client UI. Null is treated as an empty description.
    - maxLength: `100` · example: `"Domain bypass for local development"`
  - `dns_server` (`devices-create-device-settings-policy.fallback_domains.dns_server`; array of string, optional, nullable) — A list of IP addresses to handle domain resolution. Null is treated as an empty list.
- `global_acceleration` (`devices-create-device-settings-policy.global_acceleration`; object, optional, nullable) — Global Acceleration settings for China. When configured, WARP clients connect to the Global Accelerator addresses instead of the default ones. Please contact your account representative to enable this feature on your account. See https://developers.cloudflare.com/china-network/concepts/global-acceleration/.
  - `api_endpoints` (`devices-create-device-settings-policy.global_acceleration.api_endpoints`; array of string, required) — IP:port entries for the API endpoints.
    - example: `["198.51.100.1:443"]`
  - `enabled` (`devices-create-device-settings-policy.global_acceleration.enabled`; boolean, required) — Global acceleration settings are used only when "enabled".
    - example: `true`
  - `masque_endpoints` (`devices-create-device-settings-policy.global_acceleration.masque_endpoints`; array of string, required) — IP:port entries for the MASQUE tunnel endpoints. Either wireguard_endpoints or masque_endpoints must be provided.
    - example: `["198.51.100.1:443"]`
  - `wireguard_endpoints` (`devices-create-device-settings-policy.global_acceleration.wireguard_endpoints`; array of string, required) — IP:port entries for the WireGuard tunnel endpoints. Either wireguard_endpoints or masque_endpoints must be provided.
    - example: `["198.51.100.1:2408"]`
  - `allow_manual_override` (`devices-create-device-settings-policy.global_acceleration.allow_manual_override`; boolean, optional) — Whether WARP users may manually override the automatic Global Acceleration decision. Defaults to true when not provided.
    - default: `true` · example: `true`
  - `autoswitch` (`devices-create-device-settings-policy.global_acceleration.autoswitch`; boolean, optional) — Automatically switch Global Acceleration regions based on device location. Defaults to false when not provided.
    - default: `false` · example: `true`
- `include` (`devices-create-device-settings-policy.include`; array of object, optional) — List of routes included in the WARP client's tunnel. Both 'exclude' and 'include' cannot be set in the same request.
  - `address` (`devices-create-device-settings-policy.include.address`; string, optional) — The address in CIDR format to include in the tunnel. If `address` is present, `host` must not be present.
    - example: `"192.0.2.0/24"`
  - `description` (`devices-create-device-settings-policy.include.description`; string, optional, nullable) — A description of the Split Tunnel item, displayed in the client UI. Null is treated as an empty description.
    - maxLength: `100` · example: `"Include testing domains in the tunnel"`
  - `host` (`devices-create-device-settings-policy.include.host`; string, optional) — The domain name to include in the tunnel. If `host` is present, `address` must not be present.
    - example: `"*.example.com"`
- `lan_allow_minutes` (`devices-create-device-settings-policy.lan_allow_minutes`; number, optional, nullable) — The amount of time in minutes a user is allowed access to their LAN. A value of 0 will allow LAN access until the next WARP reconnection, such as a reboot or a laptop waking from sleep. Set to null to unset.
  - example: `30`
- `lan_allow_subnet_size` (`devices-create-device-settings-policy.lan_allow_subnet_size`; number, optional, nullable) — The size of the subnet for the local access network. Set to null to unset.
  - example: `24`
- `match` (`devices-create-device-settings-policy.match`; string, optional) — The wirefilter expression to match devices. Available values: "identity.email", "identity.groups.id", "identity.groups.name", "identity.groups.email", "identity.service_token_uuid", "identity.saml_attributes", "network", "os.name", "os.version", "device.tags".
  - maxLength: `10000` · example: `"identity.email == \"test@cloudflare.com\""`
- `precedence` (`devices-create-device-settings-policy.precedence`; number, optional) — The precedence of the policy. Lower values indicate higher precedence. Policies will be evaluated in ascending order of this field.
  - example: `100`
- `profile_type` (`devices-create-device-settings-policy.profile_type`; string, optional) — The client type to which the device settings profile applies. This field is set when the profile is created, cannot be changed, and is ignored on updates.
  - one of `"warp"`, `"browser_extension"` · default: `"warp"` · example: `"warp"`
- `register_interface_ip_with_dns` (`devices-create-device-settings-policy.register_interface_ip_with_dns`; boolean, optional) — Determines if the operating system will register WARP's local interface IP with your on-premises DNS server.
  - default: `true` · example: `true`
- `sccm_vpn_boundary_support` (`devices-create-device-settings-policy.sccm_vpn_boundary_support`; boolean, optional) — Determines whether the WARP client indicates to SCCM that it is inside a VPN boundary. (Windows only).
  - default: `false` · example: `false`
- `service_mode_v2` (`devices-create-device-settings-policy.service_mode_v2`; object, optional)
  - `mode` (`devices-create-device-settings-policy.service_mode_v2.mode`; string, optional) — The mode to run the WARP client under.
    - example: `"proxy"`
  - `port` (`devices-create-device-settings-policy.service_mode_v2.port`; number, optional) — The port number when used with proxy mode.
    - example: `3000`
- `speed_test_settings` (`devices-create-device-settings-policy.speed_test_settings`; object, optional, nullable, deprecated) — Deprecated and unused. This field is ignored by the server.
- `support_url` (`devices-create-device-settings-policy.support_url`; string, optional) — The URL to launch when the Send Feedback button is clicked.
  - default: `""` · example: `"https://1.1.1.1/help"`
- `switch_locked` (`devices-create-device-settings-policy.switch_locked`; boolean, optional) — Whether to allow the user to turn off the WARP switch and disconnect the client.
  - default: `false` · example: `true`
- `tunnel_protocol` (`devices-create-device-settings-policy.tunnel_protocol`; string, optional) — Determines which tunnel protocol to use.
  - default: `""` · example: `"wireguard"`
- `uninstall_protection` (`devices-create-device-settings-policy.uninstall_protection`; boolean, optional) — Determines whether uninstalling the WARP client requires an override code. (Windows only).
  - default: `false` · example: `false`
- `virtual_networks` (`devices-create-device-settings-policy.virtual_networks`; object, optional, nullable) — Virtual network access settings for the device.
  - `allowed` (`devices-create-device-settings-policy.virtual_networks.allowed`; array of string, required) — List of virtual network IDs the device is allowed to access. When virtual_networks is set, at least one entry is required.
    - format: `uuid` · example: `["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"]`
  - `default` (`devices-create-device-settings-policy.virtual_networks.default`; string, required) — The default virtual network ID. Must be included in the `allowed` list.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Example request

```json
{
  "allow_mode_switch": true,
  "allow_updates": true,
  "allowed_to_leave": true,
  "always_exclude": [
    {}
  ],
  "always_include": [
    {}
  ],
  "auto_connect": 0,
  "browser_extension_config": {
    "proxy_control": "unlocked",
    "proxy_enabled": true
  },
  "captive_portal": 180,
  "default": false,
  "description": "Policy for test teams.",
  "disable_auto_fallback": true,
  "dns_search_suffixes": [],
  "enable_device_credential_authentication": false,
  "enable_netbt": false,
  "enabled": true,
  "exclude": [
    {
      "address": "192.0.2.0/24",
      "description": "Exclude testing domains from the tunnel",
      "host": "*.example.com"
    }
  ],
  "exclude_office_ips": true,
  "fallback_domains": [
    {
      "suffix": "intranet"
    },
    {
      "suffix": "internal"
    },
    {
      "suffix": "private"
    },
    {
      "suffix": "localdomain"
    },
    {
      "suffix": "domain"
    },
    {
      "suffix": "lan"
    },
    {
      "suffix": "home"
    },
    {
      "suffix": "host"
    },
    {
      "suffix": "corp"
    },
    {
      "suffix": "local"
    },
    {
      "suffix": "localhost"
    },
    {
      "suffix": "home.arpa"
    },
    {
      "suffix": "invalid"
    },
    {
      "suffix": "test"
    }
  ],
  "global_acceleration": {
    "allow_manual_override": true,
    "api_endpoints": [
      "198.51.100.1:443"
    ],
    "autoswitch": true,
    "enabled": true,
    "masque_endpoints": [
      "198.51.100.1:443"
    ],
    "wireguard_endpoints": [
      "198.51.100.1:2408"
    ]
  },
  "include": [
    {
      "address": "192.0.2.0/24",
      "description": "Include testing domains in the tunnel",
      "host": "*.example.com"
    }
  ],
  "lan_allow_minutes": 30,
  "lan_allow_subnet_size": 24,
  "match": "identity.email == \"test@cloudflare.com\"",
  "name": "Allow Developers",
  "precedence": 100,
  "profile_type": "warp",
  "register_interface_ip_with_dns": true,
  "sccm_vpn_boundary_support": false,
  "service_mode_v2": {
    "mode": "proxy",
    "port": 3000
  },
  "speed_test_settings": {},
  "support_url": "https://1.1.1.1/help",
  "switch_locked": true,
  "tunnel_protocol": "wireguard",
  "uninstall_protection": false,
  "virtual_networks": {
    "allowed": [
      "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    ],
    "default": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/policy \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Allow Developers"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const settingsPolicy = await client.zeroTrust.devices.policies.custom.create({
  account_id: '699d98642c564d2e855e9661899b7252',
  name: 'Allow Developers',
});

console.log(settingsPolicy.gateway_unique_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
settings_policy = client.zero_trust.devices.policies.custom.create(
    account_id="699d98642c564d2e855e9661899b7252",
    name="Allow Developers",
)
print(settings_policy.gateway_unique_id)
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
  settingsPolicy, err := client.ZeroTrust.Devices.Policies.Custom.New(context.TODO(), zero_trust.DevicePolicyCustomNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Name: cloudflare.F("Allow Developers"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", settingsPolicy.GatewayUniqueID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_custom_profile" "example_zero_trust_device_custom_profile" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "Allow Developers"
  allow_mode_switch = true
  allow_updates = true
  allowed_to_leave = true
  auto_connect = 0
  browser_extension_config = {
    proxy_control = "unlocked"
    proxy_enabled = true
  }
  captive_portal = 180
  default = false
  description = "Policy for test teams."
  disable_auto_fallback = true
  dns_search_suffixes = [{
    suffix = "internal.corp"
    description = "Example internal domains"
  }]
  enable_device_credential_authentication = false
  enabled = true
  exclude = [{
    address = "192.0.2.0/24"
    description = "Exclude testing domains from the tunnel"
  }]
  exclude_office_ips = true
  global_acceleration = {
    api_endpoints = ["198.51.100.1:443"]
    enabled = true
    masque_endpoints = ["198.51.100.1:443"]
    wireguard_endpoints = ["198.51.100.1:2408"]
    allow_manual_override = true
    autoswitch = true
  }
  include = [{
    address = "192.0.2.0/24"
    description = "Include testing domains in the tunnel"
  }]
  lan_allow_minutes = 30
  lan_allow_subnet_size = 24
  match = "identity.email == \"test@cloudflare.com\""
  precedence = 100
  profile_type = "warp"
  register_interface_ip_with_dns = true
  sccm_vpn_boundary_support = false
  service_mode_v2 = {
    mode = "proxy"
    port = 3000
  }
  support_url = "https://1.1.1.1/help"
  switch_locked = true
  tunnel_protocol = "wireguard"
  uninstall_protection = false
  virtual_networks = {
    allowed = ["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"]
    default = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}

# Import an existing cloudflare_zero_trust_device_custom_profile:
# terraform import cloudflare_zero_trust_device_custom_profile.example '<account_id>/<policy_id>'
```

## Responses

### 200

Create a device settings profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "allow_mode_switch": true,
    "allow_updates": true,
    "allowed_to_leave": true,
    "auto_connect": 0,
    "browser_extension_config": {
      "proxy_control": "unlocked",
      "proxy_enabled": true
    },
    "captive_portal": 180,
    "default": false,
    "description": "Policy for test teams.",
    "disable_auto_fallback": true,
    "dns_search_suffixes": [],
    "enable_device_credential_authentication": false,
    "enable_netbt": false,
    "enabled": true,
    "exclude": [
      {
        "address": "10.0.0.0/8"
      },
      {
        "address": "100.64.0.0/10"
      },
      {
        "address": "169.254.0.0/16",
        "description": "DHCP Unspecified"
      },
      {
        "address": "172.16.0.0/12"
      },
      {
        "address": "192.0.0.0/24"
      },
      {
        "address": "192.168.0.0/16"
      },
      {
        "address": "224.0.0.0/24"
      },
      {
        "address": "240.0.0.0/4"
      },
      {
        "address": "255.255.255.255/32",
        "description": "DHCP Broadcast"
      },
      {
        "address": "fe80::/10",
        "description": "IPv6 Link Local"
      },
      {
        "address": "fd00::/8"
      },
      {
        "address": "ff01::/16"
      },
      {
        "address": "ff02::/16"
      },
      {
        "address": "ff03::/16"
      },
      {
        "address": "ff04::/16"
      },
      {
        "address": "ff05::/16"
      }
    ],
    "exclude_office_ips": true,
    "fallback_domains": [
      {
        "suffix": "intranet"
      },
      {
        "suffix": "internal"
      },
      {
        "suffix": "private"
      },
      {
        "suffix": "localdomain"
      },
      {
        "suffix": "domain"
      },
      {
        "suffix": "lan"
      },
      {
        "suffix": "home"
      },
      {
        "suffix": "host"
      },
      {
        "suffix": "corp"
      },
      {
        "suffix": "local"
      },
      {
        "suffix": "localhost"
      },
      {
        "suffix": "home.arpa"
      },
      {
        "suffix": "invalid"
      },
      {
        "suffix": "test"
      }
    ],
    "gateway_unique_id": "699d98642c564d2e855e9661899b7252",
    "global_acceleration": {
      "allow_manual_override": true,
      "api_endpoints": [
        "198.51.100.1:443"
      ],
      "autoswitch": true,
      "enabled": true,
      "masque_endpoints": [
        "198.51.100.1:443"
      ],
      "wireguard_endpoints": [
        "198.51.100.1:2408"
      ]
    },
    "include": [
      {
        "address": "192.0.2.0/24",
        "description": "Include testing domains in the tunnel"
      }
    ],
    "lan_allow_minutes": 30,
    "lan_allow_subnet_size": 24,
    "match": "identity.email == \"test@cloudflare.com\"",
    "name": "Allow Developers",
    "policy_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "precedence": 100,
    "profile_type": "warp",
    "register_interface_ip_with_dns": true,
    "sccm_vpn_boundary_support": false,
    "service_mode_v2": {
      "mode": "proxy",
      "port": 3000
    },
    "support_url": "https://1.1.1.1/help",
    "switch_locked": true,
    "target_tests": [
      {
        "id": "string",
        "name": "string"
      }
    ],
    "tunnel_protocol": "wireguard",
    "uninstall_protection": false,
    "virtual_networks": {
      "allowed": [
        "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      ],
      "default": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  },
  "success": true
}
```

- `errors` (`devices-create-device-settings-policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-create-device-settings-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-create-device-settings-policy.response.200.errors.message`; string, required)
- `messages` (`devices-create-device-settings-policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-create-device-settings-policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-create-device-settings-policy.response.200.messages.message`; string, required)
- `result` (`devices-create-device-settings-policy.response.200.result`; object, required)
  - `allow_mode_switch` (`devices-create-device-settings-policy.response.200.result.allow_mode_switch`; boolean, optional) — Whether to allow the user to switch WARP between modes.
    - default: `false` · example: `true`
  - `allow_updates` (`devices-create-device-settings-policy.response.200.result.allow_updates`; boolean, optional) — Whether to receive update notifications when a new version of the client is available.
    - default: `false` · example: `true`
  - `allowed_to_leave` (`devices-create-device-settings-policy.response.200.result.allowed_to_leave`; boolean, optional) — Whether to allow devices to leave the organization.
    - default: `true` · example: `true`
  - `auto_connect` (`devices-create-device-settings-policy.response.200.result.auto_connect`; number, optional) — The amount of time in seconds to reconnect after having been disabled.
    - default: `0` · example: `0`
  - `browser_extension_config` (`devices-create-device-settings-policy.response.200.result.browser_extension_config`; object, optional, nullable) — Browser extension proxy settings. Required when profile_type is browser_extension and invalid for WARP profiles.
    - `proxy_control` (`devices-create-device-settings-policy.response.200.result.browser_extension_config.proxy_control`; string, required) — Whether the user may disable the browser extension proxy.
      - one of `"unlocked"`, `"locked"`
    - `proxy_enabled` (`devices-create-device-settings-policy.response.200.result.browser_extension_config.proxy_enabled`; boolean, required) — Whether the browser extension proxy is active.
  - `captive_portal` (`devices-create-device-settings-policy.response.200.result.captive_portal`; number, optional) — Turn on the captive portal after the specified amount of time.
    - default: `180` · example: `180`
  - `default` (`devices-create-device-settings-policy.response.200.result.default`; boolean, optional) — Whether the policy is the account default. WARP group profiles cannot set this field.
    - default: `false` · example: `false`
  - `description` (`devices-create-device-settings-policy.response.200.result.description`; string, optional) — A description of the profile.
    - maxLength: `500` · example: `"Policy for test teams."`
  - `disable_auto_fallback` (`devices-create-device-settings-policy.response.200.result.disable_auto_fallback`; boolean, optional) — If the `dns_server` field of a fallback domain is not present, the client will fall back to a best guess of the default/system DNS resolvers unless this policy option is set to `true`.
    - default: `false` · example: `true`
  - `dns_search_suffixes` (`devices-create-device-settings-policy.response.200.result.dns_search_suffixes`; array of object, optional) — List of DNS search suffixes to apply to clients. Suffixes are evaluated in order. Use an empty array to clear.
    - default: `[]`
    - `suffix` (`devices-create-device-settings-policy.response.200.result.dns_search_suffixes.suffix`; string, required) — The DNS search suffix to append when resolving short hostnames.
      - example: `"internal.corp"`
    - `description` (`devices-create-device-settings-policy.response.200.result.dns_search_suffixes.description`; string, optional) — A description of the DNS search suffix.
      - example: `"Example internal domains"`
  - `enable_device_credential_authentication` (`devices-create-device-settings-policy.response.200.result.enable_device_credential_authentication`; boolean, optional) — Determines whether the WARP client can silently reauthenticate the user with device credentials (Microsoft Entra) instead of prompting for browser-based reauthentication.
    - default: `false` · example: `false`
  - `enable_netbt` (`devices-create-device-settings-policy.response.200.result.enable_netbt`; boolean, optional) — Determines whether NetBIOS over TCP/IP (NetBT) is enabled on the WARP tunnel interface. (Windows only). NetBT is disabled by default for security reasons.
    - default: `false` · example: `false`
  - `enabled` (`devices-create-device-settings-policy.response.200.result.enabled`; boolean, optional) — Whether the policy will be applied to matching devices.
    - default: `true` · example: `true`
  - `exclude` (`devices-create-device-settings-policy.response.200.result.exclude`; teams-devices\_exclude (array), optional) — List of routes excluded in the WARP client's tunnel.
    - default: `[{"address":"10.0.0.0/8"},{"address":"100.64.0.0/10"},{"address":"169.254.0.0/16","description":"DHCP Unspecified"},{"address":"172.16.0.0/12"},{"address":"192.0.0.0/24"},{"address":"192.168.0.0/16"},{"address":"224.0.0.0/24"},{"address":"240.0.0.0/4"},{"address":"255.255.255.255/32","description":"DHCP Broadcast"},{"address":"fe80::/10","description":"IPv6 Link Local"},{"address":"fd00::/8"},{"address":"ff01::/16"},{"address":"ff02::/16"},{"address":"ff03::/16"},{"address":"ff04::/16"},{"address":"ff05::/16"}]`
    - every option has:
      - `description` (`<option>.description`; string, optional) — A description of the Split Tunnel item, displayed in the client UI.
        - maxLength: `100` · example: `"Exclude testing domains from the tunnel"`
    - one of the following, each adding:
      - `teams-devices_exclude_split_tunnel_with_address`
        - `address` (`teams-devices_exclude_split_tunnel_with_address.address`; string, required) — The address in CIDR format to exclude from the tunnel. If `address` is present, `host` must not be present.
          - example: `"192.0.2.0/24"`
      - `teams-devices_exclude_split_tunnel_with_host`
        - `host` (`teams-devices_exclude_split_tunnel_with_host.host`; string, required) — The domain name to exclude from the tunnel. If `host` is present, `address` must not be present.
          - example: `"*.example.com"`
  - `exclude_office_ips` (`devices-create-device-settings-policy.response.200.result.exclude_office_ips`; boolean, optional) — Whether to add Microsoft IPs to Split Tunnel exclusions.
    - default: `false` · example: `true`
  - `fallback_domains` (`devices-create-device-settings-policy.response.200.result.fallback_domains`; array of object, optional)
    - default: `[{"suffix":"intranet"},{"suffix":"internal"},{"suffix":"private"},{"suffix":"localdomain"},{"suffix":"domain"},{"suffix":"lan"},{"suffix":"home"},{"suffix":"host"},{"suffix":"corp"},{"suffix":"local"},{"suffix":"localhost"},{"suffix":"home.arpa"},{"suffix":"invalid"},{"suffix":"test"}]`
    - `suffix` (`devices-create-device-settings-policy.response.200.result.fallback_domains.suffix`; string, required) — The domain suffix to match when resolving locally.
      - example: `"example.com"`
    - `description` (`devices-create-device-settings-policy.response.200.result.fallback_domains.description`; string, optional) — A description of the fallback domain, displayed in the client UI.
      - maxLength: `100` · example: `"Domain bypass for local development"`
    - `dns_server` (`devices-create-device-settings-policy.response.200.result.fallback_domains.dns_server`; array of string, optional) — A list of IP addresses to handle domain resolution.
  - `gateway_unique_id` (`devices-create-device-settings-policy.response.200.result.gateway_unique_id`; string, optional)
    - example: `"699d98642c564d2e855e9661899b7252"`
  - `global_acceleration` (`devices-create-device-settings-policy.response.200.result.global_acceleration`; object, optional, nullable) — Global Acceleration settings for China. When configured, WARP clients connect to the Global Accelerator addresses instead of the default ones. Please contact your account representative to enable this feature on your account. See https://developers.cloudflare.com/china-network/concepts/global-acceleration/.
    - `api_endpoints` (`devices-create-device-settings-policy.response.200.result.global_acceleration.api_endpoints`; array of string, required) — IP:port entries for the API endpoints.
      - example: `["198.51.100.1:443"]`
    - `enabled` (`devices-create-device-settings-policy.response.200.result.global_acceleration.enabled`; boolean, required) — Global acceleration settings are used only when "enabled".
      - example: `true`
    - `masque_endpoints` (`devices-create-device-settings-policy.response.200.result.global_acceleration.masque_endpoints`; array of string, required) — IP:port entries for the MASQUE tunnel endpoints. Either wireguard_endpoints or masque_endpoints must be provided.
      - example: `["198.51.100.1:443"]`
    - `wireguard_endpoints` (`devices-create-device-settings-policy.response.200.result.global_acceleration.wireguard_endpoints`; array of string, required) — IP:port entries for the WireGuard tunnel endpoints. Either wireguard_endpoints or masque_endpoints must be provided.
      - example: `["198.51.100.1:2408"]`
    - `allow_manual_override` (`devices-create-device-settings-policy.response.200.result.global_acceleration.allow_manual_override`; boolean, optional) — Whether WARP users may manually override the automatic Global Acceleration decision. Defaults to true when not provided.
      - default: `true` · example: `true`
    - `autoswitch` (`devices-create-device-settings-policy.response.200.result.global_acceleration.autoswitch`; boolean, optional) — Automatically switch Global Acceleration regions based on device location. Defaults to false when not provided.
      - default: `false` · example: `true`
  - `include` (`devices-create-device-settings-policy.response.200.result.include`; teams-devices\_include (array), optional) — List of routes included in the WARP client's tunnel.
    - every option has:
      - `description` (`<option>.description`; string, optional) — A description of the Split Tunnel item, displayed in the client UI.
        - maxLength: `100` · example: `"Include testing domains in the tunnel"`
    - one of the following, each adding:
      - `teams-devices_include_split_tunnel_with_address`
        - `address` (`teams-devices_include_split_tunnel_with_address.address`; string, required) — The address in CIDR format to include in the tunnel. If `address` is present, `host` must not be present.
          - example: `"192.0.2.0/24"`
      - `teams-devices_include_split_tunnel_with_host`
        - `host` (`teams-devices_include_split_tunnel_with_host.host`; string, required) — The domain name to include in the tunnel. If `host` is present, `address` must not be present.
          - example: `"*.example.com"`
  - `lan_allow_minutes` (`devices-create-device-settings-policy.response.200.result.lan_allow_minutes`; number, optional) — The amount of time in minutes a user is allowed access to their LAN. A value of 0 will allow LAN access until the next WARP reconnection, such as a reboot or a laptop waking from sleep. Note that this field is omitted from the response if null or unset.
    - example: `30`
  - `lan_allow_subnet_size` (`devices-create-device-settings-policy.response.200.result.lan_allow_subnet_size`; number, optional) — The size of the subnet for the local access network. Note that this field is omitted from the response if null or unset.
    - example: `24`
  - `match` (`devices-create-device-settings-policy.response.200.result.match`; string, optional) — The wirefilter expression to match devices. Available values: "identity.email", "identity.groups.id", "identity.groups.name", "identity.groups.email", "identity.service_token_uuid", "identity.saml_attributes", "network", "os.name", "os.version", "device.tags".
    - maxLength: `10000` · example: `"identity.email == \"test@cloudflare.com\""`
  - `name` (`devices-create-device-settings-policy.response.200.result.name`; string, optional) — The name of the device settings profile.
    - maxLength: `100` · example: `"Allow Developers"`
  - `policy_id` (`devices-create-device-settings-policy.response.200.result.policy_id`; string, optional)
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `precedence` (`devices-create-device-settings-policy.response.200.result.precedence`; number, optional) — The precedence of the policy. Lower values indicate higher precedence. Policies will be evaluated in ascending order of this field.
    - example: `100`
  - `profile_type` (`devices-create-device-settings-policy.response.200.result.profile_type`; string, optional) — The client type to which the device settings profile applies. This field is set when the profile is created, cannot be changed, and is ignored on updates.
    - one of `"warp"`, `"browser_extension"` · default: `"warp"` · example: `"warp"`
  - `register_interface_ip_with_dns` (`devices-create-device-settings-policy.response.200.result.register_interface_ip_with_dns`; boolean, optional) — Determines if the operating system will register WARP's local interface IP with your on-premises DNS server.
    - default: `true` · example: `true`
  - `sccm_vpn_boundary_support` (`devices-create-device-settings-policy.response.200.result.sccm_vpn_boundary_support`; boolean, optional) — Determines whether the WARP client indicates to SCCM that it is inside a VPN boundary. (Windows only).
    - default: `false` · example: `false`
  - `service_mode_v2` (`devices-create-device-settings-policy.response.200.result.service_mode_v2`; object, optional)
    - `mode` (`devices-create-device-settings-policy.response.200.result.service_mode_v2.mode`; string, optional) — The mode to run the WARP client under.
      - example: `"proxy"`
    - `port` (`devices-create-device-settings-policy.response.200.result.service_mode_v2.port`; number, optional) — The port number when used with proxy mode.
      - example: `3000`
  - `support_url` (`devices-create-device-settings-policy.response.200.result.support_url`; string, optional) — The URL to launch when the Send Feedback button is clicked.
    - default: `""` · example: `"https://1.1.1.1/help"`
  - `switch_locked` (`devices-create-device-settings-policy.response.200.result.switch_locked`; boolean, optional) — Whether to allow the user to turn off the WARP switch and disconnect the client.
    - default: `false` · example: `true`
  - `target_tests` (`devices-create-device-settings-policy.response.200.result.target_tests`; array of object, optional, deprecated)
    - `id` (`devices-create-device-settings-policy.response.200.result.target_tests.id`; string, optional) — The id of the DEX test targeting this policy.
    - `name` (`devices-create-device-settings-policy.response.200.result.target_tests.name`; string, optional) — The name of the DEX test targeting this policy.
  - `tunnel_protocol` (`devices-create-device-settings-policy.response.200.result.tunnel_protocol`; string, optional) — Determines which tunnel protocol to use.
    - default: `""` · example: `"wireguard"`
  - `uninstall_protection` (`devices-create-device-settings-policy.response.200.result.uninstall_protection`; boolean, optional) — Determines whether uninstalling the WARP client requires an override code. (Windows only).
    - default: `false` · example: `false`
  - `virtual_networks` (`devices-create-device-settings-policy.response.200.result.virtual_networks`; object, optional, nullable) — Virtual network access settings for the device.
    - `allowed` (`devices-create-device-settings-policy.response.200.result.virtual_networks.allowed`; array of string, required) — List of virtual network IDs the device is allowed to access. When virtual_networks is set, at least one entry is required.
      - format: `uuid` · example: `["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"]`
    - `default` (`devices-create-device-settings-policy.response.200.result.virtual_networks.default`; string, required) — The default virtual network ID. Must be included in the `allowed` list.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `success` (`devices-create-device-settings-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create a device settings profile response failure.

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

- `errors` (`devices-create-device-settings-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-create-device-settings-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-create-device-settings-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-create-device-settings-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/custom/methods/create/index.md
