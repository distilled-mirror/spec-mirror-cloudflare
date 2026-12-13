---
title: "List device settings profiles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List device settings profiles

Path: API Reference › Zero Trust › Devices › Profiles › Custom

`GET /accounts/{account_id}/devices/policies`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/policies`

Fetches a list of the device settings profiles for an account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`devices-list-device-settings-policies.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `profile_type` (`devices-list-device-settings-policies.query.profile_type`; string, optional) — Filter profiles by client type. When omitted, only WARP profiles are returned.
  - one of `"warp"`, `"browser_extension"` · default: `"warp"` · example: `"warp"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/policies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const settingsPolicy of client.zeroTrust.devices.policies.custom.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(settingsPolicy.gateway_unique_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.policies.custom.list(
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page.gateway_unique_id)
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
  page, err := client.ZeroTrust.Devices.Policies.Custom.List(context.TODO(), zero_trust.DevicePolicyCustomListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_device_custom_profile" "example_zero_trust_device_custom_profile" {
  account_id = "699d98642c564d2e855e9661899b7252"
  policy_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_zero_trust_device_custom_profiles" "example_zero_trust_device_custom_profiles" {
  account_id = "699d98642c564d2e855e9661899b7252"
}
```

## Responses

### 200

List device settings profiles response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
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
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`devices-list-device-settings-policies.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-list-device-settings-policies.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-list-device-settings-policies.response.200.errors.message`; string, required)
- `messages` (`devices-list-device-settings-policies.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-list-device-settings-policies.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-list-device-settings-policies.response.200.messages.message`; string, required)
- `result` (`devices-list-device-settings-policies.response.200.result`; array of object, required)
  - `allow_mode_switch` (`devices-list-device-settings-policies.response.200.result.allow_mode_switch`; boolean, optional) — Whether to allow the user to switch WARP between modes.
    - default: `false` · example: `true`
  - `allow_updates` (`devices-list-device-settings-policies.response.200.result.allow_updates`; boolean, optional) — Whether to receive update notifications when a new version of the client is available.
    - default: `false` · example: `true`
  - `allowed_to_leave` (`devices-list-device-settings-policies.response.200.result.allowed_to_leave`; boolean, optional) — Whether to allow devices to leave the organization.
    - default: `true` · example: `true`
  - `auto_connect` (`devices-list-device-settings-policies.response.200.result.auto_connect`; number, optional) — The amount of time in seconds to reconnect after having been disabled.
    - default: `0` · example: `0`
  - `browser_extension_config` (`devices-list-device-settings-policies.response.200.result.browser_extension_config`; object, optional, nullable) — Browser extension proxy settings. Required when profile_type is browser_extension and invalid for WARP profiles.
    - `proxy_control` (`devices-list-device-settings-policies.response.200.result.browser_extension_config.proxy_control`; string, required) — Whether the user may disable the browser extension proxy.
      - one of `"unlocked"`, `"locked"`
    - `proxy_enabled` (`devices-list-device-settings-policies.response.200.result.browser_extension_config.proxy_enabled`; boolean, required) — Whether the browser extension proxy is active.
  - `captive_portal` (`devices-list-device-settings-policies.response.200.result.captive_portal`; number, optional) — Turn on the captive portal after the specified amount of time.
    - default: `180` · example: `180`
  - `default` (`devices-list-device-settings-policies.response.200.result.default`; boolean, optional) — Whether the policy is the account default. WARP group profiles cannot set this field.
    - default: `false` · example: `false`
  - `description` (`devices-list-device-settings-policies.response.200.result.description`; string, optional) — A description of the profile.
    - maxLength: `500` · example: `"Policy for test teams."`
  - `disable_auto_fallback` (`devices-list-device-settings-policies.response.200.result.disable_auto_fallback`; boolean, optional) — If the `dns_server` field of a fallback domain is not present, the client will fall back to a best guess of the default/system DNS resolvers unless this policy option is set to `true`.
    - default: `false` · example: `true`
  - `dns_search_suffixes` (`devices-list-device-settings-policies.response.200.result.dns_search_suffixes`; array of object, optional) — List of DNS search suffixes to apply to clients. Suffixes are evaluated in order. Use an empty array to clear.
    - default: `[]`
    - `suffix` (`devices-list-device-settings-policies.response.200.result.dns_search_suffixes.suffix`; string, required) — The DNS search suffix to append when resolving short hostnames.
      - example: `"internal.corp"`
    - `description` (`devices-list-device-settings-policies.response.200.result.dns_search_suffixes.description`; string, optional) — A description of the DNS search suffix.
      - example: `"Example internal domains"`
  - `enable_device_credential_authentication` (`devices-list-device-settings-policies.response.200.result.enable_device_credential_authentication`; boolean, optional) — Determines whether the WARP client can silently reauthenticate the user with device credentials (Microsoft Entra) instead of prompting for browser-based reauthentication.
    - default: `false` · example: `false`
  - `enable_netbt` (`devices-list-device-settings-policies.response.200.result.enable_netbt`; boolean, optional) — Determines whether NetBIOS over TCP/IP (NetBT) is enabled on the WARP tunnel interface. (Windows only). NetBT is disabled by default for security reasons.
    - default: `false` · example: `false`
  - `enabled` (`devices-list-device-settings-policies.response.200.result.enabled`; boolean, optional) — Whether the policy will be applied to matching devices.
    - default: `true` · example: `true`
  - `exclude` (`devices-list-device-settings-policies.response.200.result.exclude`; teams-devices\_exclude (array), optional) — List of routes excluded in the WARP client's tunnel.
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
  - `exclude_office_ips` (`devices-list-device-settings-policies.response.200.result.exclude_office_ips`; boolean, optional) — Whether to add Microsoft IPs to Split Tunnel exclusions.
    - default: `false` · example: `true`
  - `fallback_domains` (`devices-list-device-settings-policies.response.200.result.fallback_domains`; array of object, optional)
    - default: `[{"suffix":"intranet"},{"suffix":"internal"},{"suffix":"private"},{"suffix":"localdomain"},{"suffix":"domain"},{"suffix":"lan"},{"suffix":"home"},{"suffix":"host"},{"suffix":"corp"},{"suffix":"local"},{"suffix":"localhost"},{"suffix":"home.arpa"},{"suffix":"invalid"},{"suffix":"test"}]`
    - `suffix` (`devices-list-device-settings-policies.response.200.result.fallback_domains.suffix`; string, required) — The domain suffix to match when resolving locally.
      - example: `"example.com"`
    - `description` (`devices-list-device-settings-policies.response.200.result.fallback_domains.description`; string, optional) — A description of the fallback domain, displayed in the client UI.
      - maxLength: `100` · example: `"Domain bypass for local development"`
    - `dns_server` (`devices-list-device-settings-policies.response.200.result.fallback_domains.dns_server`; array of string, optional) — A list of IP addresses to handle domain resolution.
  - `gateway_unique_id` (`devices-list-device-settings-policies.response.200.result.gateway_unique_id`; string, optional)
    - example: `"699d98642c564d2e855e9661899b7252"`
  - `global_acceleration` (`devices-list-device-settings-policies.response.200.result.global_acceleration`; object, optional, nullable) — Global Acceleration settings for China. When configured, WARP clients connect to the Global Accelerator addresses instead of the default ones. Please contact your account representative to enable this feature on your account. See https://developers.cloudflare.com/china-network/concepts/global-acceleration/.
    - `api_endpoints` (`devices-list-device-settings-policies.response.200.result.global_acceleration.api_endpoints`; array of string, required) — IP:port entries for the API endpoints.
      - example: `["198.51.100.1:443"]`
    - `enabled` (`devices-list-device-settings-policies.response.200.result.global_acceleration.enabled`; boolean, required) — Global acceleration settings are used only when "enabled".
      - example: `true`
    - `masque_endpoints` (`devices-list-device-settings-policies.response.200.result.global_acceleration.masque_endpoints`; array of string, required) — IP:port entries for the MASQUE tunnel endpoints. Either wireguard_endpoints or masque_endpoints must be provided.
      - example: `["198.51.100.1:443"]`
    - `wireguard_endpoints` (`devices-list-device-settings-policies.response.200.result.global_acceleration.wireguard_endpoints`; array of string, required) — IP:port entries for the WireGuard tunnel endpoints. Either wireguard_endpoints or masque_endpoints must be provided.
      - example: `["198.51.100.1:2408"]`
    - `allow_manual_override` (`devices-list-device-settings-policies.response.200.result.global_acceleration.allow_manual_override`; boolean, optional) — Whether WARP users may manually override the automatic Global Acceleration decision. Defaults to true when not provided.
      - default: `true` · example: `true`
    - `autoswitch` (`devices-list-device-settings-policies.response.200.result.global_acceleration.autoswitch`; boolean, optional) — Automatically switch Global Acceleration regions based on device location. Defaults to false when not provided.
      - default: `false` · example: `true`
  - `include` (`devices-list-device-settings-policies.response.200.result.include`; teams-devices\_include (array), optional) — List of routes included in the WARP client's tunnel.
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
  - `lan_allow_minutes` (`devices-list-device-settings-policies.response.200.result.lan_allow_minutes`; number, optional) — The amount of time in minutes a user is allowed access to their LAN. A value of 0 will allow LAN access until the next WARP reconnection, such as a reboot or a laptop waking from sleep. Note that this field is omitted from the response if null or unset.
    - example: `30`
  - `lan_allow_subnet_size` (`devices-list-device-settings-policies.response.200.result.lan_allow_subnet_size`; number, optional) — The size of the subnet for the local access network. Note that this field is omitted from the response if null or unset.
    - example: `24`
  - `match` (`devices-list-device-settings-policies.response.200.result.match`; string, optional) — The wirefilter expression to match devices. Available values: "identity.email", "identity.groups.id", "identity.groups.name", "identity.groups.email", "identity.service_token_uuid", "identity.saml_attributes", "network", "os.name", "os.version", "device.tags".
    - maxLength: `10000` · example: `"identity.email == \"test@cloudflare.com\""`
  - `name` (`devices-list-device-settings-policies.response.200.result.name`; string, optional) — The name of the device settings profile.
    - maxLength: `100` · example: `"Allow Developers"`
  - `policy_id` (`devices-list-device-settings-policies.response.200.result.policy_id`; string, optional)
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `precedence` (`devices-list-device-settings-policies.response.200.result.precedence`; number, optional) — The precedence of the policy. Lower values indicate higher precedence. Policies will be evaluated in ascending order of this field.
    - example: `100`
  - `profile_type` (`devices-list-device-settings-policies.response.200.result.profile_type`; string, optional) — The client type to which the device settings profile applies. This field is set when the profile is created, cannot be changed, and is ignored on updates.
    - one of `"warp"`, `"browser_extension"` · default: `"warp"` · example: `"warp"`
  - `register_interface_ip_with_dns` (`devices-list-device-settings-policies.response.200.result.register_interface_ip_with_dns`; boolean, optional) — Determines if the operating system will register WARP's local interface IP with your on-premises DNS server.
    - default: `true` · example: `true`
  - `sccm_vpn_boundary_support` (`devices-list-device-settings-policies.response.200.result.sccm_vpn_boundary_support`; boolean, optional) — Determines whether the WARP client indicates to SCCM that it is inside a VPN boundary. (Windows only).
    - default: `false` · example: `false`
  - `service_mode_v2` (`devices-list-device-settings-policies.response.200.result.service_mode_v2`; object, optional)
    - `mode` (`devices-list-device-settings-policies.response.200.result.service_mode_v2.mode`; string, optional) — The mode to run the WARP client under.
      - example: `"proxy"`
    - `port` (`devices-list-device-settings-policies.response.200.result.service_mode_v2.port`; number, optional) — The port number when used with proxy mode.
      - example: `3000`
  - `support_url` (`devices-list-device-settings-policies.response.200.result.support_url`; string, optional) — The URL to launch when the Send Feedback button is clicked.
    - default: `""` · example: `"https://1.1.1.1/help"`
  - `switch_locked` (`devices-list-device-settings-policies.response.200.result.switch_locked`; boolean, optional) — Whether to allow the user to turn off the WARP switch and disconnect the client.
    - default: `false` · example: `true`
  - `target_tests` (`devices-list-device-settings-policies.response.200.result.target_tests`; array of object, optional, deprecated)
    - `id` (`devices-list-device-settings-policies.response.200.result.target_tests.id`; string, optional) — The id of the DEX test targeting this policy.
    - `name` (`devices-list-device-settings-policies.response.200.result.target_tests.name`; string, optional) — The name of the DEX test targeting this policy.
  - `tunnel_protocol` (`devices-list-device-settings-policies.response.200.result.tunnel_protocol`; string, optional) — Determines which tunnel protocol to use.
    - default: `""` · example: `"wireguard"`
  - `uninstall_protection` (`devices-list-device-settings-policies.response.200.result.uninstall_protection`; boolean, optional) — Determines whether uninstalling the WARP client requires an override code. (Windows only).
    - default: `false` · example: `false`
  - `virtual_networks` (`devices-list-device-settings-policies.response.200.result.virtual_networks`; object, optional, nullable) — Virtual network access settings for the device.
    - `allowed` (`devices-list-device-settings-policies.response.200.result.virtual_networks.allowed`; array of string, required) — List of virtual network IDs the device is allowed to access. When virtual_networks is set, at least one entry is required.
      - format: `uuid` · example: `["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"]`
    - `default` (`devices-list-device-settings-policies.response.200.result.virtual_networks.default`; string, required) — The default virtual network ID. Must be included in the `allowed` list.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `success` (`devices-list-device-settings-policies.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`devices-list-device-settings-policies.response.200.result_info`; object, optional)
  - `count` (`devices-list-device-settings-policies.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`devices-list-device-settings-policies.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`devices-list-device-settings-policies.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`devices-list-device-settings-policies.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

List device settings profiles response failure.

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

- `errors` (`devices-list-device-settings-policies.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-list-device-settings-policies.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-list-device-settings-policies.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-list-device-settings-policies.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/profiles/custom/methods/list/index.md
