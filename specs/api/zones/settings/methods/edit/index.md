---
title: "Edit zone setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit zone setting

Path: API Reference › Zones › Settings

`PATCH /zones/{zone_id}/settings/{setting_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/{setting_id}`

Updates a single zone setting by the identifier

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-settings-edit-single-setting.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `setting_id` (`zone-settings-edit-single-setting.path.setting_id`; string, required) — Setting name
  - example: `"always_online"`

## Request body

_Required._

One of the following:

- `object`
  - `enabled` (`zone-settings-edit-single-setting.1.enabled`; boolean, optional) — ssl-recommender enrollment setting.
    - default: `false`
- `object`
  - `value` (`zone-settings-edit-single-setting.2.value`; zones\_setting\_value, optional)
    - one of the following: `zones_0rtt_value`, `zones_advanced_ddos_value`, `zones_cache-rules_aegis_value`, `zones_always_online_value`, `zones_always_use_https_value`, `zones_automatic_https_rewrites_value`, `zones_brotli_value`, `zones_browser_cache_ttl_value`, `zones_browser_check_value`, `zones_cache_level_value`, `zones_challenge_ttl_value`, `zones_china_network_enabled_value`, `zones_content_converter_value`, `zones_ciphers_value`, `zones_cname_flattening_value`, `zones_development_mode_value`, `zones_early_hints_value`, `zones_edge_cache_ttl_value`, `zones_email_obfuscation_value`, `zones_h2_prioritization_value`, `zones_hotlink_protection_value`, `zones_http2_value`, `zones_http3_value`, `zones_image_resizing_value`, `zones_ip_geolocation_value`, `zones_ipv6_value`, `zones_max_upload_value`, `zones_min_tls_version_value`, `zones_mirage_value`, `zones_nel_value`, `zones_opportunistic_encryption_value`, `zones_opportunistic_onion_value`, `zones_orange_to_orange_value`, `zones_origin_error_page_pass_thru_value`, `zones_cache-rules_origin_h2_max_streams_value`, `zones_cache-rules_origin_max_http_version_value`, `zones_polish_value`, `zones_prefetch_preload_value`, `zones_pre_render_value`, `zones_privacy_pass_value`, `zones_proxy_read_timeout_value`, `zones_pseudo_ipv4_value`, `zones_redirects_for_ai_training_value`, `zones_replace_insecure_js_value`, `zones_response_buffering_value`, `zones_rocket_loader_value`, `zones_automatic_platform_optimization`, `zones_search_for_agents_value`, `zones_security_header_value`, `zones_security_level_value`, `zones_server_side_exclude_value`, `zones_sha1_support_value`, `zones_sort_query_string_for_cache_value`, `zones_ssl_value`, `zones_tls_1_2_only_value`, `zones_tls_1_3_value`, `zones_tls_client_auth_value`, `zones_true_client_ip_header_value`, `zones_waf_value`, `zones_webmcp_enabled_value`, `zones_webmcp_mcp_url_value`, `zones_webmcp_packs_value`, `zones_webp_value`, `zones_avif_value`, `zones_websockets_value`

## Example request

```json
{
  "enabled": false
}
```

## Code samples

### cf CLI

```cf
cf zones settings edit <setting-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/$SETTING_ID \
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

const response = await client.zones.settings.edit('always_online', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zones.settings.edit(
    setting_id="always_online",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Zones.Settings.Edit(
    context.TODO(),
    "always_online",
    zones.SettingEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: zones.SettingEditParamsBodyEnabled{

      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

### Terraform

```terraform
# Basic on/off setting
resource "cloudflare_zone_setting" "always_online" {
  zone_id    = "023e105f4ecef8ad9ca31a8372d0c353"
  setting_id = "always_online"
  value      = "on"
}

# String value with specific choices
resource "cloudflare_zone_setting" "min_tls_version" {
  zone_id    = "023e105f4ecef8ad9ca31a8372d0c353"
  setting_id = "min_tls_version"
  value      = "1.2"
}

# Numeric value
resource "cloudflare_zone_setting" "browser_cache_ttl" {
  zone_id    = "023e105f4ecef8ad9ca31a8372d0c353"
  setting_id = "browser_cache_ttl"
  value      = 14400  # 4 hours in seconds
}

# Array/List value
resource "cloudflare_zone_setting" "ciphers" {
  zone_id    = "023e105f4ecef8ad9ca31a8372d0c353"
  setting_id = "ciphers"
  value = [
    "ECDHE-ECDSA-AES128-GCM-SHA256",
    "ECDHE-ECDSA-CHACHA20-POLY1305"
  ]
}

# Nested object value
resource "cloudflare_zone_setting" "security_header" {
  zone_id    = "023e105f4ecef8ad9ca31a8372d0c353"
  setting_id = "security_header"
  value = {
    strict_transport_security = {
      enabled            = true
      include_subdomains = true
      max_age            = 86400
      nosniff            = true
      preload            = false
    }
  }
}

# Special case: ssl_recommender uses 'enabled' instead of 'value'
resource "cloudflare_zone_setting" "ssl_recommender" {
  zone_id    = "023e105f4ecef8ad9ca31a8372d0c353"
  setting_id = "ssl_recommender"
  enabled    = true
}

# Import an existing cloudflare_zone_setting:
# terraform import cloudflare_zone_setting.example '<zone_id>/<setting_id>'
```

## Responses

### 200

Edit zone setting response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "0rtt",
    "value": "on"
  }
}
```

- `errors` (`zone-settings-edit-single-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-edit-single-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-edit-single-setting.response.200.errors.message`; string, required)
- `messages` (`zone-settings-edit-single-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-edit-single-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-edit-single-setting.response.200.messages.message`; string, required)
- `success` (`zone-settings-edit-single-setting.response.200.success`; boolean, required) — Whether the API call was successful
  - example: `true`
- `result` (`zone-settings-edit-single-setting.response.200.result`; zones\_setting, optional)
  - one of the following:
    - `zones_0rtt`
      - `id` (`zones_0rtt.id`; string, required) — ID of the zone setting.
        - one of `"0rtt"` · example: `"0rtt"`
      - `value` (`zones_0rtt.value`; string, required) — Value of the 0-RTT setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_0rtt.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_0rtt.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_advanced_ddos`
      - `id` (`zones_advanced_ddos.id`; string, required) — ID of the zone setting.
        - one of `"advanced_ddos"` · example: `"advanced_ddos"`
      - `value` (`zones_advanced_ddos.value`; string, required) — Value of the zone setting. Notes: Defaults to on for Business+ plans
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_advanced_ddos.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_advanced_ddos.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_cache-rules_aegis`
      - `id` (`zones_cache-rules_aegis.id`; string, required) — ID of the zone setting.
        - one of `"aegis"` · example: `"aegis"`
      - `modified_on` (`zones_cache-rules_aegis.modified_on`; string, optional, nullable) — Last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
      - `value` (`zones_cache-rules_aegis.value`; object, optional) — Value of the zone setting.
        - `enabled` (`zones_cache-rules_aegis.value.enabled`; boolean, optional) — Whether the feature is enabled or not.
        - `pool_id` (`zones_cache-rules_aegis.value.pool_id`; string, optional) — Egress pool id which refers to a grouping of dedicated egress IPs through which Cloudflare will connect to origin.
          - example: `"pool-id"`
    - `zones_always_online`
      - `id` (`zones_always_online.id`; string, required) — ID of the zone setting.
        - one of `"always_online"` · example: `"always_online"`
      - `value` (`zones_always_online.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"on"`
      - `editable` (`zones_always_online.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_always_online.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_always_use_https-2`
      - `id` (`zones_always_use_https-2.id`; string, required) — ID of the zone setting.
        - one of `"always_use_https"` · example: `"always_use_https"`
      - `value` (`zones_always_use_https-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_always_use_https-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_always_use_https-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_automatic_https_rewrites-2`
      - `id` (`zones_automatic_https_rewrites-2.id`; string, required) — ID of the zone setting.
        - one of `"automatic_https_rewrites"` · example: `"automatic_https_rewrites"`
      - `value` (`zones_automatic_https_rewrites-2.value`; string, required) — Value of the zone setting. Notes: Default value depends on the zone's plan level.
        - one of `"on"`, `"off"` · default: `"on"`
      - `editable` (`zones_automatic_https_rewrites-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_automatic_https_rewrites-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_brotli`
      - `id` (`zones_brotli.id`; string, required) — ID of the zone setting.
        - one of `"brotli"` · example: `"brotli"`
      - `value` (`zones_brotli.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_brotli.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_brotli.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_browser_cache_ttl-2`
      - `id` (`zones_browser_cache_ttl-2.id`; string, required) — ID of the zone setting.
        - one of `"browser_cache_ttl"` · example: `"browser_cache_ttl"`
      - `value` (`zones_browser_cache_ttl-2.value`; integer, required) — Value of the zone setting in seconds. Minimum values by plan: - Free: 1 second - Pro: 1 second - Business: 1 second - Enterprise: 1 second Setting a TTL of 0 is equivalent to selecting `Respect Existing Headers` and is allowed for all plans.
        - maximum: `31536000` · minimum: `0` · default: `14400`
      - `editable` (`zones_browser_cache_ttl-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_browser_cache_ttl-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_browser_check-2`
      - `id` (`zones_browser_check-2.id`; string, required) — ID of the zone setting.
        - one of `"browser_check"` · example: `"browser_check"`
      - `value` (`zones_browser_check-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"on"`
      - `editable` (`zones_browser_check-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_browser_check-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_cache_level-2`
      - `id` (`zones_cache_level-2.id`; string, required) — ID of the zone setting.
        - one of `"cache_level"` · example: `"cache_level"`
      - `value` (`zones_cache_level-2.value`; string, required) — Value of the zone setting.
        - one of `"aggressive"`, `"basic"`, `"simplified"` · default: `"aggressive"`
      - `editable` (`zones_cache_level-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_cache_level-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_challenge_ttl`
      - `id` (`zones_challenge_ttl.id`; string, required) — ID of the zone setting.
        - one of `"challenge_ttl"` · example: `"challenge_ttl"`
      - `value` (`zones_challenge_ttl.value`; number, required) — Value of the zone setting.
        - one of `300`, `900`, `1800`, `2700`, `3600`, `7200`, `10800`, `14400`, `28800`, `57600`, `86400`, `604800`, `2592000`, `31536000` · default: `1800`
      - `editable` (`zones_challenge_ttl.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_challenge_ttl.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_china_network_enabled`
      - `id` (`zones_china_network_enabled.id`; string, required) — ID of the zone setting.
        - one of `"china_network_enabled"` · example: `"china_network_enabled"`
      - `value` (`zones_china_network_enabled.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_china_network_enabled.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_china_network_enabled.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_content_converter`
      - `id` (`zones_content_converter.id`; string, required) — ID of the zone setting.
        - one of `"content_converter"` · example: `"content_converter"`
      - `value` (`zones_content_converter.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_content_converter.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_content_converter.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_ciphers`
      - `id` (`zones_ciphers.id`; string, required) — ID of the zone setting.
        - one of `"ciphers"` · example: `"ciphers"`
      - `value` (`zones_ciphers.value`; array of string, required) — Value of the zone setting.
        - default: `[]` · example: `["ECDHE-RSA-AES128-GCM-SHA256","AES128-SHA"]`
      - `editable` (`zones_ciphers.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_ciphers.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_cname_flattening`
      - `id` (`zones_cname_flattening.id`; string, required) — How to flatten the cname destination.
        - one of `"cname_flattening"`
      - `value` (`zones_cname_flattening.value`; string, required, deprecated) — Value of the cname flattening setting.
        - one of `"flatten_at_root"`, `"flatten_all"` · default: `"flatten_at_root"`
      - `editable` (`zones_cname_flattening.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_cname_flattening.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_development_mode`
      - `id` (`zones_development_mode.id`; string, required) — ID of the zone setting.
        - one of `"development_mode"` · example: `"development_mode"`
      - `value` (`zones_development_mode.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_development_mode.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_development_mode.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
      - `time_remaining` (`zones_development_mode.time_remaining`; number, optional) — Value of the zone setting. Notes: The interval (in seconds) from when development mode expires (positive integer) or last expired (negative integer) for the domain. If development mode has never been enabled, this value is false.
        - example: `3600`
    - `zones_early_hints`
      - `id` (`zones_early_hints.id`; string, required) — ID of the zone setting.
        - one of `"early_hints"` · example: `"early_hints"`
      - `value` (`zones_early_hints.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_early_hints.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_early_hints.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_edge_cache_ttl-2`
      - `id` (`zones_edge_cache_ttl-2.id`; string, required) — ID of the zone setting.
        - one of `"edge_cache_ttl"` · example: `"edge_cache_ttl"`
      - `value` (`zones_edge_cache_ttl-2.value`; number, required) — Value of the zone setting. Notes: The minimum TTL available depends on the plan level of the zone. (Enterprise = 30, Business = 1800, Pro = 3600, Free = 7200)
        - one of `30`, `60`, `300`, `1200`, `1800`, `3600`, `7200`, `10800`, `14400`, `18000`, `28800`, `43200`, `57600`, `72000`, `86400`, `172800`, `259200`, `345600`, `432000`, `518400`, `604800` · default: `7200`
      - `editable` (`zones_edge_cache_ttl-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_edge_cache_ttl-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_email_obfuscation-2`
      - `id` (`zones_email_obfuscation-2.id`; string, required) — ID of the zone setting.
        - one of `"email_obfuscation"` · example: `"email_obfuscation"`
      - `value` (`zones_email_obfuscation-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"on"`
      - `editable` (`zones_email_obfuscation-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_email_obfuscation-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_h2_prioritization`
      - `id` (`zones_h2_prioritization.id`; string, required) — ID of the zone setting.
        - one of `"h2_prioritization"` · example: `"h2_prioritization"`
      - `value` (`zones_h2_prioritization.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"`, `"custom"` · default: `"off"`
      - `editable` (`zones_h2_prioritization.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_h2_prioritization.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_hotlink_protection`
      - `id` (`zones_hotlink_protection.id`; string, required) — ID of the zone setting.
        - one of `"hotlink_protection"` · example: `"hotlink_protection"`
      - `value` (`zones_hotlink_protection.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_hotlink_protection.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_hotlink_protection.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_http2`
      - `id` (`zones_http2.id`; string, required) — ID of the zone setting.
        - one of `"http2"` · example: `"http2"`
      - `value` (`zones_http2.value`; string, required) — Value of the HTTP2 setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_http2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_http2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_http3`
      - `id` (`zones_http3.id`; string, required) — ID of the zone setting.
        - one of `"http3"` · example: `"http3"`
      - `value` (`zones_http3.value`; string, required) — Value of the HTTP3 setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_http3.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_http3.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_image_resizing`
      - `id` (`zones_image_resizing.id`; string, required) — ID of the zone setting.
        - one of `"image_resizing"` · example: `"image_resizing"`
      - `value` (`zones_image_resizing.value`; string, required) — Whether the feature is enabled, disabled, or enabled in `open proxy` mode.
        - one of `"on"`, `"off"`, `"open"` · default: `"off"`
      - `editable` (`zones_image_resizing.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_image_resizing.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_ip_geolocation-2`
      - `id` (`zones_ip_geolocation-2.id`; string, required) — ID of the zone setting.
        - one of `"ip_geolocation"` · example: `"ip_geolocation"`
      - `value` (`zones_ip_geolocation-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"on"`
      - `editable` (`zones_ip_geolocation-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_ip_geolocation-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_ipv6`
      - `id` (`zones_ipv6.id`; string, required) — ID of the zone setting.
        - one of `"ipv6"` · example: `"ipv6"`
      - `value` (`zones_ipv6.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_ipv6.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_ipv6.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_max_upload`
      - `id` (`zones_max_upload.id`; string, required) — identifier of the zone setting.
        - one of `"max_upload"` · example: `"max_upload"`
      - `value` (`zones_max_upload.value`; integer, required) — Value of the zone setting. Notes: The size depends on the plan level of the zone. (Enterprise = 5000, Business = 200, Pro = 100, Free = 100)
        - one of `100`, `125`, `150`, `175`, `200`, `225`, `250`, `275`, `300`, `325`, `350`, `375`, `400`, `425`, `450`, `475`, `500`, `1000`, `1500`, `2000`, `2500`, `3000`, `3500`, `4000`, `4500`, `5000` · default: `100`
      - `editable` (`zones_max_upload.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_max_upload.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_min_tls_version`
      - `id` (`zones_min_tls_version.id`; string, required) — ID of the zone setting.
        - one of `"min_tls_version"` · example: `"min_tls_version"`
      - `value` (`zones_min_tls_version.value`; string, required) — Value of the zone setting.
        - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"` · default: `"1.0"`
      - `editable` (`zones_min_tls_version.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_min_tls_version.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_mirage-2`
      - `id` (`zones_mirage-2.id`; string, required) — ID of the zone setting.
        - one of `"mirage"` · example: `"mirage"`
      - `value` (`zones_mirage-2.value`; string, required, deprecated) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_mirage-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_mirage-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_nel`
      - `id` (`zones_nel.id`; string, required) — Zone setting identifier.
        - one of `"nel"` · example: `"nel"`
      - `value` (`zones_nel.value`; object, required) — Value of the zone setting.
        - default: `{"enabled":false}`
        - `enabled` (`zones_nel.value.enabled`; boolean, optional)
          - default: `false` · example: `false`
      - `editable` (`zones_nel.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_nel.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_opportunistic_encryption-2`
      - `id` (`zones_opportunistic_encryption-2.id`; string, required) — ID of the zone setting.
        - one of `"opportunistic_encryption"` · example: `"opportunistic_encryption"`
      - `value` (`zones_opportunistic_encryption-2.value`; string, required) — Value of the zone setting. Notes: Default value depends on the zone's plan level.
        - one of `"on"`, `"off"` · default: `"on"`
      - `editable` (`zones_opportunistic_encryption-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_opportunistic_encryption-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_opportunistic_onion`
      - `id` (`zones_opportunistic_onion.id`; string, required) — ID of the zone setting.
        - one of `"opportunistic_onion"` · example: `"opportunistic_onion"`
      - `value` (`zones_opportunistic_onion.value`; string, required) — Value of the zone setting. Notes: Default value depends on the zone's plan level.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_opportunistic_onion.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_opportunistic_onion.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_orange_to_orange`
      - `id` (`zones_orange_to_orange.id`; string, required) — ID of the zone setting.
        - one of `"orange_to_orange"` · example: `"orange_to_orange"`
      - `value` (`zones_orange_to_orange.value`; string, required, deprecated) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"on"`
      - `editable` (`zones_orange_to_orange.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_orange_to_orange.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_origin_error_page_pass_thru-2`
      - `id` (`zones_origin_error_page_pass_thru-2.id`; string, required) — ID of the zone setting.
        - one of `"origin_error_page_pass_thru"` · example: `"origin_error_page_pass_thru"`
      - `value` (`zones_origin_error_page_pass_thru-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_origin_error_page_pass_thru-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_origin_error_page_pass_thru-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_cache-rules_origin_h2_max_streams`
      - `id` (`zones_cache-rules_origin_h2_max_streams.id`; string, required) — Value of the zone setting.
        - one of `"origin_h2_max_streams"` · example: `"origin_h2_max_streams"`
      - `modified_on` (`zones_cache-rules_origin_h2_max_streams.modified_on`; string, optional, nullable) — Last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
      - `value` (`zones_cache-rules_origin_h2_max_streams.value`; integer, optional) — Value of the Origin H2 Max Streams Setting.
        - maximum: `1000` · minimum: `1` · example: `50`
    - `zones_cache-rules_origin_max_http_version`
      - `id` (`zones_cache-rules_origin_max_http_version.id`; string, required) — Value of the zone setting.
        - one of `"origin_max_http_version"` · example: `"origin_max_http_version"`
      - `modified_on` (`zones_cache-rules_origin_max_http_version.modified_on`; string, optional, nullable) — Last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
      - `value` (`zones_cache-rules_origin_max_http_version.value`; string, optional) — Value of the Origin Max HTTP Version Setting.
        - one of `"2"`, `"1"`
    - `zones_polish-2`
      - `id` (`zones_polish-2.id`; string, required) — ID of the zone setting.
        - one of `"polish"` · example: `"polish"`
      - `value` (`zones_polish-2.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"lossless"`, `"lossy"` · default: `"off"`
      - `editable` (`zones_polish-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_polish-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_prefetch_preload`
      - `id` (`zones_prefetch_preload.id`; string, required) — ID of the zone setting.
        - one of `"prefetch_preload"` · example: `"prefetch_preload"`
      - `value` (`zones_prefetch_preload.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_prefetch_preload.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_prefetch_preload.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_pre_render`
      - `id` (`zones_pre_render.id`; string, required) — ID of the zone setting.
        - one of `"pre_render"` · example: `"pre_render"`
      - `value` (`zones_pre_render.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_pre_render.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_pre_render.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_privacy_pass`
      - `id` (`zones_privacy_pass.id`; string, required) — ID of the zone setting.
        - one of `"privacy_pass"` · example: `"privacy_pass"`
      - `value` (`zones_privacy_pass.value`; string, required, deprecated) — Value of the Privacy Pass v1 (deprecated) zone setting
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_privacy_pass.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_privacy_pass.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_proxy_read_timeout`
      - `id` (`zones_proxy_read_timeout.id`; string, required) — ID of the zone setting.
        - one of `"proxy_read_timeout"` · example: `"proxy_read_timeout"`
      - `value` (`zones_proxy_read_timeout.value`; number, required) — Value of the zone setting, in seconds. Notes: Value must be between 1 and 6000
        - default: `125`
      - `editable` (`zones_proxy_read_timeout.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_proxy_read_timeout.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_pseudo_ipv4`
      - `id` (`zones_pseudo_ipv4.id`; string, required) — Value of the Pseudo IPv4 setting.
        - one of `"pseudo_ipv4"` · default: `"pseudo_ipv4"`
      - `value` (`zones_pseudo_ipv4.value`; string, required) — Value of the Pseudo IPv4 setting.
        - one of `"off"`, `"add_header"`, `"overwrite_header"` · default: `"off"`
      - `editable` (`zones_pseudo_ipv4.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_pseudo_ipv4.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_redirects_for_ai_training`
      - `id` (`zones_redirects_for_ai_training.id`; string, required) — ID of the zone setting.
        - one of `"redirects_for_ai_training"` · example: `"redirects_for_ai_training"`
      - `value` (`zones_redirects_for_ai_training.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_redirects_for_ai_training.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_redirects_for_ai_training.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_replace_insecure_js`
      - `id` (`zones_replace_insecure_js.id`; string, required) — ID of the zone setting.
        - one of `"replace_insecure_js"` · example: `"replace_insecure_js"`
      - `value` (`zones_replace_insecure_js.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_replace_insecure_js.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_replace_insecure_js.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_response_buffering-2`
      - `id` (`zones_response_buffering-2.id`; string, required) — ID of the zone setting.
        - one of `"response_buffering"` · example: `"response_buffering"`
      - `value` (`zones_response_buffering-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_response_buffering-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_response_buffering-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_rocket_loader-2`
      - `id` (`zones_rocket_loader-2.id`; string, required) — ID of the zone setting.
        - one of `"rocket_loader"` · example: `"rocket_loader"`
      - `value` (`zones_rocket_loader-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_rocket_loader-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_rocket_loader-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_schemas-automatic_platform_optimization`
      - `id` (`zones_schemas-automatic_platform_optimization.id`; string, required) — ID of the zone setting.
        - one of `"automatic_platform_optimization"` · example: `"automatic_platform_optimization"`
      - `value` (`zones_schemas-automatic_platform_optimization.value`; object, required)
        - `cache_by_device_type` (`zones_schemas-automatic_platform_optimization.value.cache_by_device_type`; boolean, required) — Indicates whether or not [cache by device type](https://developers.cloudflare.com/automatic-platform-optimization/reference/cache-device-type/) is enabled.
          - example: `false`
        - `cf` (`zones_schemas-automatic_platform_optimization.value.cf`; boolean, required) — Indicates whether or not Cloudflare proxy is enabled.
          - default: `false` · example: `true`
        - `enabled` (`zones_schemas-automatic_platform_optimization.value.enabled`; boolean, required) — Indicates whether or not Automatic Platform Optimization is enabled.
          - default: `false` · example: `true`
        - `hostnames` (`zones_schemas-automatic_platform_optimization.value.hostnames`; array of string, required) — An array of hostnames where Automatic Platform Optimization for WordPress is activated.
          - format: `hostname` · example: `["www.example.com","example.com","shop.example.com"]`
        - `wordpress` (`zones_schemas-automatic_platform_optimization.value.wordpress`; boolean, required) — Indicates whether or not site is powered by WordPress.
          - default: `false` · example: `true`
        - `wp_plugin` (`zones_schemas-automatic_platform_optimization.value.wp_plugin`; boolean, required) — Indicates whether or not [Cloudflare for WordPress plugin](https://wordpress.org/plugins/cloudflare/) is installed.
          - default: `false` · example: `true`
      - `editable` (`zones_schemas-automatic_platform_optimization.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_schemas-automatic_platform_optimization.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_search_for_agents`
      - `id` (`zones_search_for_agents.id`; string, required) — ID of the zone setting.
        - one of `"search_for_agents"` · example: `"search_for_agents"`
      - `value` (`zones_search_for_agents.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_search_for_agents.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_search_for_agents.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_security_header`
      - `id` (`zones_security_header.id`; string, required) — ID of the zone's security header.
        - one of `"security_header"` · example: `"security_header"`
      - `value` (`zones_security_header.value`; object, required)
        - default: `{"strict_transport_security":{"enabled":true,"include_subdomains":true,"max_age":86400,"nosniff":true,"preload":false}}`
        - `strict_transport_security` (`zones_security_header.value.strict_transport_security`; object, optional) — Strict Transport Security.
          - `enabled` (`zones_security_header.value.strict_transport_security.enabled`; boolean, optional) — Whether or not strict transport security is enabled.
            - example: `true`
          - `include_subdomains` (`zones_security_header.value.strict_transport_security.include_subdomains`; boolean, optional) — Include all subdomains for strict transport security.
            - example: `true`
          - `max_age` (`zones_security_header.value.strict_transport_security.max_age`; number, optional) — Max age in seconds of the strict transport security.
            - example: `86400`
          - `nosniff` (`zones_security_header.value.strict_transport_security.nosniff`; boolean, optional) — Whether or not to include 'X-Content-Type-Options: nosniff' header.
            - example: `true`
          - `preload` (`zones_security_header.value.strict_transport_security.preload`; boolean, optional) — Enable automatic preload of the HSTS configuration.
            - example: `true`
      - `editable` (`zones_security_header.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_security_header.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_security_level-2`
      - `id` (`zones_security_level-2.id`; string, required) — ID of the zone setting.
        - one of `"security_level"` · example: `"security_level"`
      - `value` (`zones_security_level-2.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"essentially_off"`, `"low"`, `"medium"`, `"high"`, `"under_attack"` · default: `"medium"`
      - `editable` (`zones_security_level-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_security_level-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_server_side_exclude`
      - `id` (`zones_server_side_exclude.id`; string, required) — ID of the zone setting.
        - one of `"server_side_exclude"` · example: `"server_side_exclude"`
      - `value` (`zones_server_side_exclude.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"on"`
      - `editable` (`zones_server_side_exclude.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_server_side_exclude.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_sha1_support`
      - `id` (`zones_sha1_support.id`; string, required) — Zone setting identifier.
        - one of `"sha1_support"` · example: `"sha1_support"`
      - `value` (`zones_sha1_support.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_sha1_support.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_sha1_support.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_sort_query_string_for_cache-2`
      - `id` (`zones_sort_query_string_for_cache-2.id`; string, required) — ID of the zone setting.
        - one of `"sort_query_string_for_cache"` · example: `"sort_query_string_for_cache"`
      - `value` (`zones_sort_query_string_for_cache-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_sort_query_string_for_cache-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_sort_query_string_for_cache-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_ssl-2`
      - `id` (`zones_ssl-2.id`; string, required) — ID of the zone setting.
        - one of `"ssl"` · example: `"ssl"`
      - `value` (`zones_ssl-2.value`; string, required) — Value of the zone setting. Notes: Depends on the zone's plan level
        - one of `"off"`, `"flexible"`, `"full"`, `"strict"` · default: `"off"`
      - `editable` (`zones_ssl-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_ssl-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_ssl_recommender`
      - `enabled` (`zones_ssl_recommender.enabled`; boolean, optional) — ssl-recommender enrollment setting.
        - default: `false`
      - `id` (`zones_ssl_recommender.id`; string, optional) — Enrollment value for SSL/TLS Recommender.
        - one of `"ssl_recommender"` · example: `"ssl_recommender"`
    - `zones_tls_1_2_only`
      - `id` (`zones_tls_1_2_only.id`; string, required) — Zone setting identifier.
        - one of `"tls_1_2_only"` · example: `"tls_1_2_only"`
      - `value` (`zones_tls_1_2_only.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_tls_1_2_only.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_tls_1_2_only.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_tls_1_3`
      - `id` (`zones_tls_1_3.id`; string, required) — ID of the zone setting.
        - one of `"tls_1_3"` · example: `"tls_1_3"`
      - `value` (`zones_tls_1_3.value`; string, required) — Value of the zone setting. Notes: Default value depends on the zone's plan level.
        - one of `"on"`, `"off"`, `"zrt"` · default: `"off"`
      - `editable` (`zones_tls_1_3.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_tls_1_3.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_tls_client_auth`
      - `id` (`zones_tls_client_auth.id`; string, required) — ID of the zone setting.
        - one of `"tls_client_auth"` · example: `"tls_client_auth"`
      - `value` (`zones_tls_client_auth.value`; string, required) — value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_tls_client_auth.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_tls_client_auth.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_transformations`
      - `id` (`zones_transformations.id`; string, required) — ID of the zone setting. Shared between Image Transformations and Video Transformations.
        - one of `"transformations"` · example: `"transformations"`
      - `value` (`zones_transformations.value`; string, required) — Whether the feature is enabled, disabled, or enabled in `open proxy` mode.
        - one of `"on"`, `"off"`, `"open"` · default: `"off"`
      - `editable` (`zones_transformations.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_transformations.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_transformations_allowed_origins`
      - `id` (`zones_transformations_allowed_origins.id`; string, required) — ID of the zone setting. Shared between Image Transformations and Video Transformations.
        - one of `"transformations_allowed_origins"` · example: `"transformations_allowed_origins"`
      - `value` (`zones_transformations_allowed_origins.value`; string, required) — Comma-separated list of allowed origins. Refer to the [Image Transformations](https://developers.cloudflare.com/images/transform-images/sources/) and [Video Transformations](https://developers.cloudflare.com/stream/transform-videos/#getting-started) documentation for more information.
      - `editable` (`zones_transformations_allowed_origins.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_transformations_allowed_origins.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_true_client_ip_header-2`
      - `id` (`zones_true_client_ip_header-2.id`; string, required) — ID of the zone setting.
        - one of `"true_client_ip_header"` · example: `"true_client_ip_header"`
      - `value` (`zones_true_client_ip_header-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_true_client_ip_header-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_true_client_ip_header-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_waf-2`
      - `id` (`zones_waf-2.id`; string, required) — ID of the zone setting.
        - one of `"waf"` · example: `"waf"`
      - `value` (`zones_waf-2.value`; string, required) — Value of the zone setting.
        - one of `"on"`, `"off"` · default: `"off"`
      - `editable` (`zones_waf-2.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_waf-2.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_webmcp_enabled`
      - `id` (`zones_webmcp_enabled.id`; string, required) — ID of the zone setting.
        - one of `"webmcp_enabled"` · example: `"webmcp_enabled"`
      - `value` (`zones_webmcp_enabled.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_webmcp_enabled.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_webmcp_enabled.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_webmcp_mcp_url`
      - `id` (`zones_webmcp_mcp_url.id`; string, required) — ID of the zone setting.
        - one of `"webmcp_mcp_url"` · example: `"webmcp_mcp_url"`
      - `value` (`zones_webmcp_mcp_url.value`; string, required) — Root-relative path (with optional query string) of this zone's MCP endpoint, for example "/api/mcp". Surfaced to the injected bridge as the data-mcp-url attribute. Absolute and protocol-relative URLs, fragments, and characters outside RFC 3986 paths and queries are rejected. An empty value clears the override so the bridge uses /mcp.
        - maxLength: `2048` · pattern: `^(/((%[0-9A-Fa-f]{2}|[A-Za-z0-9._~!$&'()*+,;=:@?-])(%[0-9A-Fa-f]{2}|[A-Za-z0-9._~!$&'()*+,;=:@?/-])*)?)?$` · default: `""` · example: `"/mcp"`
      - `editable` (`zones_webmcp_mcp_url.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_webmcp_mcp_url.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_webmcp_packs`
      - `id` (`zones_webmcp_packs.id`; string, required) — ID of the zone setting.
        - one of `"webmcp_packs"` · example: `"webmcp_packs"`
      - `value` (`zones_webmcp_packs.value`; string, required) — Comma-separated list of WebMCP tool-pack names to activate for this zone (for example, "c2pa,mcp-server-client"), surfaced to the injected bridge as the data-packs attribute. An empty value clears the override so the bridge uses its built-in default pack set.
        - maxLength: `256` · pattern: `^([a-z0-9]+(-[a-z0-9]+)*(,[a-z0-9]+(-[a-z0-9]+)*)*)?$` · default: `""`
      - `editable` (`zones_webmcp_packs.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_webmcp_packs.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_webp`
      - `id` (`zones_webp.id`; string, required) — ID of the zone setting.
        - one of `"webp"` · example: `"webp"`
      - `value` (`zones_webp.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_webp.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_webp.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_avif`
      - `id` (`zones_avif.id`; string, required) — ID of the zone setting.
        - one of `"avif"` · example: `"avif"`
      - `value` (`zones_avif.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_avif.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_avif.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `zones_websockets`
      - `id` (`zones_websockets.id`; string, required) — ID of the zone setting.
        - one of `"websockets"` · example: `"websockets"`
      - `value` (`zones_websockets.value`; string, required) — Value of the zone setting.
        - one of `"off"`, `"on"` · default: `"off"`
      - `editable` (`zones_websockets.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
        - one of `true`, `false`
      - `modified_on` (`zones_websockets.modified_on`; string, optional, nullable) — last time this setting was modified.
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Edit zone settings info response failure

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
  "result": {},
  "success": false
}
```

- `errors` (`zone-settings-edit-single-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-settings-edit-single-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-settings-edit-single-setting.response.4XX.result`; object, required, nullable)
- `success` (`zone-settings-edit-single-setting.response.4XX.success`; boolean, required) — Whether the API call was successful
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/settings/methods/edit/index.md
