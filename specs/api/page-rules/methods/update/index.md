---
title: "Update a Page Rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a Page Rule

Path: API Reference › Page Rules

`PUT /zones/{zone_id}/pagerules/{pagerule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/pagerules/{pagerule_id}`

Replaces the configuration of an existing Page Rule. The configuration of the updated Page Rule will exactly match the data passed in the API request.

Accepted token permissions (at least one required): `Zone Write`, `Page Rules Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `pagerule_id` (`page-rules-update-a-page-rule.path.pagerule_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`page-rules-update-a-page-rule.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `actions` (`page-rules-update-a-page-rule.actions`; zones\_actions (array), required) — The set of actions to perform if the targets of this rule match the request. Actions can redirect to another URL or override settings, but not both.
  - example: `[{"id":"browser_check","value":"on"}]`
  - one of the following:
    - `zones_always_use_https`
      - `id` (`zones_always_use_https.id`; string, optional) — If enabled, any `http://`` URL is converted to `https://` through a 301 redirect.
        - one of `"always_use_https"`
    - `zones_automatic_https_rewrites`
      - `id` (`zones_automatic_https_rewrites.id`; string, optional) — Turn on or off Automatic HTTPS Rewrites.
        - one of `"automatic_https_rewrites"`
      - `value` (`zones_automatic_https_rewrites.value`; string, optional) — The status of Automatic HTTPS Rewrites.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_browser_cache_ttl`
      - `id` (`zones_browser_cache_ttl.id`; string, optional) — Control how long resources cached by client browsers remain valid.
        - one of `"browser_cache_ttl"`
      - `value` (`zones_browser_cache_ttl.value`; integer, optional) — The number of seconds to cache resources for. Setting this to 0 enables "Respect Existing Headers".
        - maximum: `31536000` · minimum: `0` · example: `3600`
    - `zones_browser_check`
      - `id` (`zones_browser_check.id`; string, optional) — Inspect the visitor's browser for headers commonly associated with spammers and certain bots.
        - one of `"browser_check"`
      - `value` (`zones_browser_check.value`; string, optional) — The status of Browser Integrity Check.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_bypass_cache_on_cookie`
      - `id` (`zones_bypass_cache_on_cookie.id`; string, optional) — Bypass cache and fetch resources from the origin server if a regular expression matches against a cookie name present in the request.
        - one of `"bypass_cache_on_cookie"`
      - `value` (`zones_bypass_cache_on_cookie.value`; string, optional) — The regular expression to use for matching cookie names in the request. Refer to [Bypass Cache on Cookie setting](https://developers.cloudflare.com/rules/page-rules/reference/additional-reference/#bypass-cache-on-cookie-setting) to learn about limited regular expression support.
        - maxLength: `150` · minLength: `1` · example: `"bypass=.*|PHPSESSID=.*"`
    - `zones_cache_by_device_type`
      - `id` (`zones_cache_by_device_type.id`; string, optional) — Separate cached content based on the visitor's device type.
        - one of `"cache_by_device_type"`
      - `value` (`zones_cache_by_device_type.value`; string, optional) — The status of Cache By Device Type.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_cache_deception_armor`
      - `id` (`zones_cache_deception_armor.id`; string, optional) — Protect from web cache deception attacks while still allowing static assets to be cached. This setting verifies that the URL's extension matches the returned `Content-Type`.
        - one of `"cache_deception_armor"`
      - `value` (`zones_cache_deception_armor.value`; string, optional) — The status of Cache Deception Armor.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_cache_key_fields`
      - `id` (`zones_cache_key_fields.id`; string, optional) — Control specifically what variables to include when deciding which resources to cache. This allows customers to determine what to cache based on something other than just the URL.
        - one of `"cache_key_fields"`
      - `value` (`zones_cache_key_fields.value`; object, optional)
        - `cookie` (`zones_cache_key_fields.value.cookie`; object, optional) — Controls which cookies appear in the Cache Key.
          - `check_presence` (`zones_cache_key_fields.value.cookie.check_presence`; array of string, optional) — A list of cookies to check for the presence of, without including their actual values.
            - minLength: `1` · example: `["foo","bar"]`
          - `include` (`zones_cache_key_fields.value.cookie.include`; array of string, optional) — A list of cookies to include.
            - minLength: `1` · example: `["foo","bar"]`
        - `header` (`zones_cache_key_fields.value.header`; object, optional) — Controls which headers go into the Cache Key. Exactly one of `include` or `exclude` is expected.
          - `check_presence` (`zones_cache_key_fields.value.header.check_presence`; array of string, optional) — A list of headers to check for the presence of, without including their actual values.
            - minLength: `1` · example: `["foo","bar"]`
          - `exclude` (`zones_cache_key_fields.value.header.exclude`; array of string, optional) — A list of headers to ignore.
            - minLength: `1` · example: `["foo","bar"]`
          - `include` (`zones_cache_key_fields.value.header.include`; array of string, optional) — A list of headers to include.
            - minLength: `1` · example: `["foo","bar"]`
        - `host` (`zones_cache_key_fields.value.host`; object, optional) — Determines which host header to include in the Cache Key.
          - `resolved` (`zones_cache_key_fields.value.host.resolved`; boolean, optional) — Whether to include the Host header in the HTTP request sent to the origin.
        - `query_string` (`zones_cache_key_fields.value.query_string`; object, optional) — Controls which URL query string parameters go into the Cache Key. Exactly one of `include` or `exclude` is expected.
          - `exclude` (`zones_cache_key_fields.value.query_string.exclude`; one of, optional)
            - one of the following:
              - `string`: one of `"*"` — Ignore all query string parameters.
              - `array<string>` — A list of query string parameters to ignore.
          - `include` (`zones_cache_key_fields.value.query_string.include`; one of, optional)
            - one of the following:
              - `string`: one of `"*"` — Include all query string parameters.
              - `array<string>` — A list of query string parameters to include.
        - `user` (`zones_cache_key_fields.value.user`; object, optional) — Feature fields to add features about the end-user (client) into the Cache Key.
          - `device_type` (`zones_cache_key_fields.value.user.device_type`; boolean, optional) — Classifies a request as `mobile`, `desktop`, or `tablet` based on the User Agent.
          - `geo` (`zones_cache_key_fields.value.user.geo`; boolean, optional) — Includes the client's country, derived from the IP address.
          - `lang` (`zones_cache_key_fields.value.user.lang`; boolean, optional) — Includes the first language code contained in the `Accept-Language` header sent by the client.
    - `zones_cache_level`
      - `id` (`zones_cache_level.id`; string, optional) — Apply custom caching based on the option selected.
        - one of `"cache_level"`
      - `value` (`zones_cache_level.value`; string, optional) — * `bypass`: Cloudflare does not cache. * `basic`: Delivers resources from cache when there is no query string. * `simplified`: Delivers the same resource to everyone independent of the query string. * `aggressive`: Caches all static content that has a query string. * `cache_everything`: Treats all content as static and caches all file types beyond the [Cloudflare default cached content](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/#default-cached-file-extensions).
        - one of `"bypass"`, `"basic"`, `"simplified"`, `"aggressive"`, `"cache_everything"` · example: `"bypass"`
    - `zones_cache_on_cookie`
      - `id` (`zones_cache_on_cookie.id`; string, optional) — Apply the Cache Everything option (Cache Level setting) based on a regular expression match against a cookie name.
        - one of `"cache_on_cookie"`
      - `value` (`zones_cache_on_cookie.value`; string, optional) — The regular expression to use for matching cookie names in the request.
        - maxLength: `150` · minLength: `1` · example: `"bypass=.*|PHPSESSID=.*"`
    - `zones_cache_ttl_by_status`
      - `id` (`zones_cache_ttl_by_status.id`; string, optional) — Enterprise customers can set cache time-to-live (TTL) based on the response status from the origin web server. Cache TTL refers to the duration of a resource in the Cloudflare network before being marked as stale or discarded from cache. Status codes are returned by a resource's origin. Setting cache TTL based on response status overrides the default cache behavior (standard caching) for static files and overrides cache instructions sent by the origin web server. To cache non-static assets, set a Cache Level of Cache Everything using a Page Rule. Setting no-store Cache-Control or a low TTL (using `max-age`/`s-maxage`) increases requests to origin web servers and decreases performance.
        - one of `"cache_ttl_by_status"`
      - `value` (`zones_cache_ttl_by_status.value`; map of any of, optional) — A JSON object containing status codes and their corresponding TTLs. Each key-value pair in the cache TTL by status cache rule has the following syntax - `status_code`: An integer value such as 200 or 500. status_code matches the exact status code from the origin web server. Valid status codes are between 100-999. - `status_code_range`: Integer values for from and to. status_code_range matches any status code from the origin web server within the specified range. - `value`: An integer value that defines the duration an asset is valid in seconds or one of the following strings: no-store (equivalent to -1), no-cache (equivalent to 0).
        - example: `{"200-299":86400,"300-499":"no-cache","500-599":"no-store"}`
    - `zones_disable_apps`
      - `id` (`zones_disable_apps.id`; string, optional) — Turn off all active [Cloudflare Apps](https://developers.cloudflare.com/support/more-dashboard-apps/cloudflare-apps/) (deprecated).
        - one of `"disable_apps"`
    - `zones_disable_performance`
      - `id` (`zones_disable_performance.id`; string, optional) — Turn off [Rocket Loader](https://developers.cloudflare.com/speed/optimization/content/rocket-loader/), and [Polish](https://developers.cloudflare.com/images/polish/).
        - one of `"disable_performance"`
    - `zones_disable_security`
      - `id` (`zones_disable_security.id`; string, optional) — Turn off [Email Obfuscation](https://developers.cloudflare.com/waf/tools/scrape-shield/email-address-obfuscation/), [Rate Limiting (previous version, deprecated)](https://developers.cloudflare.com/waf/reference/legacy/old-rate-limiting/), [Scrape Shield](https://developers.cloudflare.com/waf/tools/scrape-shield/), [URL (Zone) Lockdown](https://developers.cloudflare.com/waf/tools/zone-lockdown/), and [WAF managed rules (previous version, deprecated)](https://developers.cloudflare.com/waf/reference/legacy/old-waf-managed-rules/).
        - one of `"disable_security"`
    - `zones_disable_zaraz`
      - `id` (`zones_disable_zaraz.id`; string, optional) — Turn off [Zaraz](https://developers.cloudflare.com/zaraz/).
        - one of `"disable_zaraz"`
    - `zones_edge_cache_ttl`
      - `id` (`zones_edge_cache_ttl.id`; string, optional) — Specify how long to cache a resource in the Cloudflare global network. *Edge Cache TTL* is not visible in response headers.
        - one of `"edge_cache_ttl"`
      - `value` (`zones_edge_cache_ttl.value`; integer, optional)
        - maximum: `31536000` · minimum: `1`
    - `zones_email_obfuscation`
      - `id` (`zones_email_obfuscation.id`; string, optional) — Turn on or off **Email Obfuscation**.
        - one of `"email_obfuscation"`
      - `value` (`zones_email_obfuscation.value`; string, optional) — The status of Email Obfuscation.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_explicit_cache_control`
      - `id` (`zones_explicit_cache_control.id`; string, optional) — Origin Cache Control is enabled by default for Free, Pro, and Business domains and disabled by default for Enterprise domains.
        - one of `"explicit_cache_control"`
      - `value` (`zones_explicit_cache_control.value`; string, optional) — The status of Origin Cache Control.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_forwarding_url`
      - `id` (`zones_forwarding_url.id`; string, optional) — Redirects one URL to another using an `HTTP 301/302` redirect. Refer to [Wildcard matching and referencing](https://developers.cloudflare.com/rules/page-rules/reference/wildcard-matching/).
        - one of `"forwarding_url"` · example: `"forwarding_url"`
      - `value` (`zones_forwarding_url.value`; object, optional)
        - `status_code` (`zones_forwarding_url.value.status_code`; integer, optional) — The status code to use for the URL redirect. 301 is a permanent redirect. 302 is a temporary redirect.
          - one of `301`, `302` · example: `"temporary"`
        - `url` (`zones_forwarding_url.value.url`; string, optional) — The URL to redirect the request to. Notes: ${num} refers to the position of '*' in the constraint value.
          - maxLength: `1500` · example: `"http://www.example.com/somewhere/$1/astring/$2/anotherstring/$3"`
    - `zones_host_header_override`
      - `id` (`zones_host_header_override.id`; string, optional) — Apply a specific host header.
        - one of `"host_header_override"`
      - `value` (`zones_host_header_override.value`; string, optional) — The hostname to use in the `Host` header
        - minLength: `1` · example: `"example.com"`
    - `zones_ip_geolocation`
      - `id` (`zones_ip_geolocation.id`; string, optional) — Cloudflare adds a CF-IPCountry HTTP header containing the country code that corresponds to the visitor.
        - one of `"ip_geolocation"` · example: `"ip_geolocation"`
      - `value` (`zones_ip_geolocation.value`; string, optional) — The status of adding the IP Geolocation Header.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_mirage`
      - `id` (`zones_mirage.id`; string, optional) — Cloudflare Mirage reduces bandwidth used by images in mobile browsers. It can accelerate loading of image-heavy websites on very slow mobile connections and HTTP/1.
        - one of `"mirage"` · example: `"mirage"`
      - `value` (`zones_mirage.value`; string, optional) — The status of Mirage.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_opportunistic_encryption`
      - `id` (`zones_opportunistic_encryption.id`; string, optional) — Opportunistic Encryption allows browsers to access HTTP URIs over an encrypted TLS channel. It's not a substitute for HTTPS, but provides additional security for otherwise vulnerable requests.
        - one of `"opportunistic_encryption"` · example: `"opportunistic_encryption"`
      - `value` (`zones_opportunistic_encryption.value`; string, optional) — The status of Opportunistic Encryption.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_origin_error_page_pass_thru`
      - `id` (`zones_origin_error_page_pass_thru.id`; string, optional) — Turn on or off Cloudflare error pages generated from issues sent from the origin server. If enabled, this setting triggers error pages issued by the origin.
        - one of `"origin_error_page_pass_thru"` · example: `"origin_error_page_pass_thru"`
      - `value` (`zones_origin_error_page_pass_thru.value`; string, optional) — The status of Origin Error Page Passthru.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_polish`
      - `id` (`zones_polish.id`; string, optional) — Apply options from the Polish feature of the Cloudflare Speed app.
        - one of `"polish"` · example: `"polish"`
      - `value` (`zones_polish.value`; string, optional) — The level of Polish you want applied to your origin.
        - one of `"off"`, `"lossless"`, `"lossy"` · example: `"lossless"`
    - `zones_resolve_override`
      - `id` (`zones_resolve_override.id`; string, optional) — Change the origin address to the value specified in this setting.
        - one of `"resolve_override"` · example: `"resolve_override"`
      - `value` (`zones_resolve_override.value`; string, optional) — The origin address you want to override with.
        - example: `"example.com"`
    - `zones_respect_strong_etag`
      - `id` (`zones_respect_strong_etag.id`; string, optional) — Turn on or off byte-for-byte equivalency checks between the Cloudflare cache and the origin server.
        - one of `"respect_strong_etag"`
      - `value` (`zones_respect_strong_etag.value`; string, optional) — The status of Respect Strong ETags
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_response_buffering`
      - `id` (`zones_response_buffering.id`; string, optional) — Turn on or off whether Cloudflare should wait for an entire file from the origin server before forwarding it to the site visitor. By default, Cloudflare sends packets to the client as they arrive from the origin server.
        - one of `"response_buffering"`
      - `value` (`zones_response_buffering.value`; string, optional) — The status of Response Buffering
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_rocket_loader`
      - `id` (`zones_rocket_loader.id`; string, optional) — Turn on or off Rocket Loader in the Cloudflare Speed app.
        - one of `"rocket_loader"`
      - `value` (`zones_rocket_loader.value`; string, optional) — The status of Rocket Loader
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_security_level`
      - `id` (`zones_security_level.id`; string, optional) — Control options for the **Security Level** feature from the **Security** app.
        - one of `"security_level"`
      - `value` (`zones_security_level.value`; string, optional)
        - one of `"off"`, `"essentially_off"`, `"low"`, `"medium"`, `"high"`, `"under_attack"` · example: `"under_attack"`
    - `zones_sort_query_string_for_cache`
      - `id` (`zones_sort_query_string_for_cache.id`; string, optional) — Turn on or off the reordering of query strings. When query strings have the same structure, caching improves.
        - one of `"sort_query_string_for_cache"` · example: `"sort_query_string_for_cache"`
      - `value` (`zones_sort_query_string_for_cache.value`; string, optional) — The status of Query String Sort
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_ssl`
      - `id` (`zones_ssl.id`; string, optional) — Control options for the SSL feature of the Edge Certificates tab in the Cloudflare SSL/TLS app.
        - one of `"ssl"`
      - `value` (`zones_ssl.value`; string, optional) — The encryption mode that Cloudflare uses to connect to your origin server.
        - one of `"off"`, `"flexible"`, `"full"`, `"strict"`, `"origin_pull"` · example: `"full"`
    - `zones_true_client_ip_header`
      - `id` (`zones_true_client_ip_header.id`; string, optional) — Turn on or off the True-Client-IP Header feature of the Cloudflare Network app.
        - one of `"true_client_ip_header"` · example: `"true_client_ip_header"`
      - `value` (`zones_true_client_ip_header.value`; string, optional) — The status of True Client IP Header.
        - one of `"on"`, `"off"` · example: `"on"`
    - `zones_waf`
      - `id` (`zones_waf.id`; string, optional) — Turn on or off [WAF managed rules (previous version, deprecated)](https://developers.cloudflare.com/waf/reference/legacy/old-waf-managed-rules/). You cannot enable or disable individual WAF managed rules via Page Rules.
        - one of `"waf"` · example: `"waf"`
      - `value` (`zones_waf.value`; string, optional) — The status of WAF managed rules (previous version).
        - one of `"on"`, `"off"` · example: `"on"`
  - discriminator: `id`
- `targets` (`page-rules-update-a-page-rule.targets`; zones\_targets (array), required) — The rule targets to evaluate on each request.
  - example: `[{"constraint":{"operator":"matches","value":"*example.com/images/*"},"target":"url"}]`
  - one of the following:
    - `zones_url_target`
      - `constraint` (`zones_url_target.constraint`; object, optional) — The constraint of a target.
        - `operator` (`zones_url_target.constraint.operator`; string, required) — The matches operator can use asterisks and pipes as wildcard and 'or' operators.
          - one of `"matches"`, `"contains"`, `"equals"`, `"not_equal"`, `"not_contain"` · default: `"contains"`
        - `value` (`zones_url_target.constraint.value`; string, required) — The URL pattern to match against the current request. The pattern may contain up to four asterisks ('*') as placeholders.
          - pattern: `^(https?://)?(([-a-zA-Z0-9*]*\.)+[-a-zA-Z0-9]{2,20})(:(8080|8443|443|80))?(/[\S]+)?$` · example: `"*example.com/images/*"`
      - `target` (`zones_url_target.target`; string, optional) — A target based on the URL of the request.
        - one of `"url"` · example: `"url"`
- `priority` (`page-rules-update-a-page-rule.priority`; integer, optional) — The priority of the rule, used to define which Page Rule is processed over another. A higher number indicates a higher priority. For example, if you have a catch-all Page Rule (rule A: `/images/*`) but want a more specific Page Rule to take precedence (rule B: `/images/special/*`), specify a higher priority for rule B so it overrides rule A.
  - default: `1`
- `status` (`page-rules-update-a-page-rule.status`; string, optional) — The status of the Page Rule.
  - one of `"active"`, `"disabled"` · default: `"disabled"` · example: `"active"`

## Example request

```json
{
  "actions": [
    {
      "id": "browser_check",
      "value": "on"
    }
  ],
  "priority": 1,
  "status": "active",
  "targets": [
    {
      "constraint": {
        "operator": "matches",
        "value": "*example.com/images/*"
      },
      "target": "url"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf page-rules update <pagerule-id> \
    --actions <actions> \
    --targets <targets>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/pagerules/$PAGERULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"actions":[{"id":"browser_check","value":"on"}],"targets":[{"constraint":{"operator":"matches","value":"*example.com/images/*"},"target":"url"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const pageRule = await client.pageRules.update('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  actions: [{ id: 'browser_check' }],
  targets: [{}],
});

console.log(pageRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page_rule = client.page_rules.update(
    pagerule_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    actions=[{
        "id": "browser_check"
    }],
    targets=[{}],
)
print(page_rule.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/page_rules"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  pageRule, err := client.PageRules.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    page_rules.PageRuleUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Actions: cloudflare.F([]page_rules.PageRuleUpdateParamsActionUnion{zones.BrowserCheckParam{
        ID: cloudflare.F(zones.BrowserCheckIDBrowserCheck),
      }}),
      Targets: cloudflare.F([]page_rules.TargetParam{page_rules.TargetParam{

      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", pageRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_page_rule" "example_page_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  target = "example.com/*"
  priority = 1
  status = "active"
  actions = {
    forwarding_url = {
      url = "https://example.com/foo"
      status_code = 301
    }
  }
}

# Import an existing cloudflare_page_rule:
# terraform import cloudflare_page_rule.example '<zone_id>/<pagerule_id>'
```

## Responses

### 200

Update a Page Rule response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "actions": [
      {
        "id": "browser_check",
        "value": "on"
      }
    ],
    "created_on": "2014-01-01T05:20:00.12345Z",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "priority": 1,
    "status": "active",
    "targets": [
      {
        "constraint": {
          "operator": "matches",
          "value": "*example.com/images/*"
        },
        "target": "url"
      }
    ]
  }
}
```

- `errors` (`page-rules-update-a-page-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`page-rules-update-a-page-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-rules-update-a-page-rule.response.200.errors.message`; string, required)
  - `documentation_url` (`page-rules-update-a-page-rule.response.200.errors.documentation_url`; string, optional)
  - `source` (`page-rules-update-a-page-rule.response.200.errors.source`; object, optional)
    - `pointer` (`page-rules-update-a-page-rule.response.200.errors.source.pointer`; string, optional)
- `messages` (`page-rules-update-a-page-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`page-rules-update-a-page-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-rules-update-a-page-rule.response.200.messages.message`; string, required)
  - `documentation_url` (`page-rules-update-a-page-rule.response.200.messages.documentation_url`; string, optional)
  - `source` (`page-rules-update-a-page-rule.response.200.messages.source`; object, optional)
    - `pointer` (`page-rules-update-a-page-rule.response.200.messages.source.pointer`; string, optional)
- `success` (`page-rules-update-a-page-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`page-rules-update-a-page-rule.response.200.result`; object, optional)
  - `actions` (`page-rules-update-a-page-rule.response.200.result.actions`; zones\_actions (array), required) — The set of actions to perform if the targets of this rule match the request. Actions can redirect to another URL or override settings, but not both.
    - example: `[{"id":"browser_check","value":"on"}]`
    - one of the following:
      - `zones_always_use_https`
        - `id` (`zones_always_use_https.id`; string, optional) — If enabled, any `http://`` URL is converted to `https://` through a 301 redirect.
          - one of `"always_use_https"`
      - `zones_automatic_https_rewrites`
        - `id` (`zones_automatic_https_rewrites.id`; string, optional) — Turn on or off Automatic HTTPS Rewrites.
          - one of `"automatic_https_rewrites"`
        - `value` (`zones_automatic_https_rewrites.value`; string, optional) — The status of Automatic HTTPS Rewrites.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_browser_cache_ttl`
        - `id` (`zones_browser_cache_ttl.id`; string, optional) — Control how long resources cached by client browsers remain valid.
          - one of `"browser_cache_ttl"`
        - `value` (`zones_browser_cache_ttl.value`; integer, optional) — The number of seconds to cache resources for. Setting this to 0 enables "Respect Existing Headers".
          - maximum: `31536000` · minimum: `0` · example: `3600`
      - `zones_browser_check`
        - `id` (`zones_browser_check.id`; string, optional) — Inspect the visitor's browser for headers commonly associated with spammers and certain bots.
          - one of `"browser_check"`
        - `value` (`zones_browser_check.value`; string, optional) — The status of Browser Integrity Check.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_bypass_cache_on_cookie`
        - `id` (`zones_bypass_cache_on_cookie.id`; string, optional) — Bypass cache and fetch resources from the origin server if a regular expression matches against a cookie name present in the request.
          - one of `"bypass_cache_on_cookie"`
        - `value` (`zones_bypass_cache_on_cookie.value`; string, optional) — The regular expression to use for matching cookie names in the request. Refer to [Bypass Cache on Cookie setting](https://developers.cloudflare.com/rules/page-rules/reference/additional-reference/#bypass-cache-on-cookie-setting) to learn about limited regular expression support.
          - maxLength: `150` · minLength: `1` · example: `"bypass=.*|PHPSESSID=.*"`
      - `zones_cache_by_device_type`
        - `id` (`zones_cache_by_device_type.id`; string, optional) — Separate cached content based on the visitor's device type.
          - one of `"cache_by_device_type"`
        - `value` (`zones_cache_by_device_type.value`; string, optional) — The status of Cache By Device Type.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_cache_deception_armor`
        - `id` (`zones_cache_deception_armor.id`; string, optional) — Protect from web cache deception attacks while still allowing static assets to be cached. This setting verifies that the URL's extension matches the returned `Content-Type`.
          - one of `"cache_deception_armor"`
        - `value` (`zones_cache_deception_armor.value`; string, optional) — The status of Cache Deception Armor.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_cache_key_fields`
        - `id` (`zones_cache_key_fields.id`; string, optional) — Control specifically what variables to include when deciding which resources to cache. This allows customers to determine what to cache based on something other than just the URL.
          - one of `"cache_key_fields"`
        - `value` (`zones_cache_key_fields.value`; object, optional)
          - `cookie` (`zones_cache_key_fields.value.cookie`; object, optional) — Controls which cookies appear in the Cache Key.
            - `check_presence` (`zones_cache_key_fields.value.cookie.check_presence`; array of string, optional) — A list of cookies to check for the presence of, without including their actual values.
              - minLength: `1` · example: `["foo","bar"]`
            - `include` (`zones_cache_key_fields.value.cookie.include`; array of string, optional) — A list of cookies to include.
              - minLength: `1` · example: `["foo","bar"]`
          - `header` (`zones_cache_key_fields.value.header`; object, optional) — Controls which headers go into the Cache Key. Exactly one of `include` or `exclude` is expected.
            - `check_presence` (`zones_cache_key_fields.value.header.check_presence`; array of string, optional) — A list of headers to check for the presence of, without including their actual values.
              - minLength: `1` · example: `["foo","bar"]`
            - `exclude` (`zones_cache_key_fields.value.header.exclude`; array of string, optional) — A list of headers to ignore.
              - minLength: `1` · example: `["foo","bar"]`
            - `include` (`zones_cache_key_fields.value.header.include`; array of string, optional) — A list of headers to include.
              - minLength: `1` · example: `["foo","bar"]`
          - `host` (`zones_cache_key_fields.value.host`; object, optional) — Determines which host header to include in the Cache Key.
            - `resolved` (`zones_cache_key_fields.value.host.resolved`; boolean, optional) — Whether to include the Host header in the HTTP request sent to the origin.
          - `query_string` (`zones_cache_key_fields.value.query_string`; object, optional) — Controls which URL query string parameters go into the Cache Key. Exactly one of `include` or `exclude` is expected.
            - `exclude` (`zones_cache_key_fields.value.query_string.exclude`; one of, optional)
              - one of the following:
                - `string`: one of `"*"` — Ignore all query string parameters.
                - `array<string>` — A list of query string parameters to ignore.
            - `include` (`zones_cache_key_fields.value.query_string.include`; one of, optional)
              - one of the following:
                - `string`: one of `"*"` — Include all query string parameters.
                - `array<string>` — A list of query string parameters to include.
          - `user` (`zones_cache_key_fields.value.user`; object, optional) — Feature fields to add features about the end-user (client) into the Cache Key.
            - `device_type` (`zones_cache_key_fields.value.user.device_type`; boolean, optional) — Classifies a request as `mobile`, `desktop`, or `tablet` based on the User Agent.
            - `geo` (`zones_cache_key_fields.value.user.geo`; boolean, optional) — Includes the client's country, derived from the IP address.
            - `lang` (`zones_cache_key_fields.value.user.lang`; boolean, optional) — Includes the first language code contained in the `Accept-Language` header sent by the client.
      - `zones_cache_level`
        - `id` (`zones_cache_level.id`; string, optional) — Apply custom caching based on the option selected.
          - one of `"cache_level"`
        - `value` (`zones_cache_level.value`; string, optional) — * `bypass`: Cloudflare does not cache. * `basic`: Delivers resources from cache when there is no query string. * `simplified`: Delivers the same resource to everyone independent of the query string. * `aggressive`: Caches all static content that has a query string. * `cache_everything`: Treats all content as static and caches all file types beyond the [Cloudflare default cached content](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/#default-cached-file-extensions).
          - one of `"bypass"`, `"basic"`, `"simplified"`, `"aggressive"`, `"cache_everything"` · example: `"bypass"`
      - `zones_cache_on_cookie`
        - `id` (`zones_cache_on_cookie.id`; string, optional) — Apply the Cache Everything option (Cache Level setting) based on a regular expression match against a cookie name.
          - one of `"cache_on_cookie"`
        - `value` (`zones_cache_on_cookie.value`; string, optional) — The regular expression to use for matching cookie names in the request.
          - maxLength: `150` · minLength: `1` · example: `"bypass=.*|PHPSESSID=.*"`
      - `zones_cache_ttl_by_status`
        - `id` (`zones_cache_ttl_by_status.id`; string, optional) — Enterprise customers can set cache time-to-live (TTL) based on the response status from the origin web server. Cache TTL refers to the duration of a resource in the Cloudflare network before being marked as stale or discarded from cache. Status codes are returned by a resource's origin. Setting cache TTL based on response status overrides the default cache behavior (standard caching) for static files and overrides cache instructions sent by the origin web server. To cache non-static assets, set a Cache Level of Cache Everything using a Page Rule. Setting no-store Cache-Control or a low TTL (using `max-age`/`s-maxage`) increases requests to origin web servers and decreases performance.
          - one of `"cache_ttl_by_status"`
        - `value` (`zones_cache_ttl_by_status.value`; map of any of, optional) — A JSON object containing status codes and their corresponding TTLs. Each key-value pair in the cache TTL by status cache rule has the following syntax - `status_code`: An integer value such as 200 or 500. status_code matches the exact status code from the origin web server. Valid status codes are between 100-999. - `status_code_range`: Integer values for from and to. status_code_range matches any status code from the origin web server within the specified range. - `value`: An integer value that defines the duration an asset is valid in seconds or one of the following strings: no-store (equivalent to -1), no-cache (equivalent to 0).
          - example: `{"200-299":86400,"300-499":"no-cache","500-599":"no-store"}`
      - `zones_disable_apps`
        - `id` (`zones_disable_apps.id`; string, optional) — Turn off all active [Cloudflare Apps](https://developers.cloudflare.com/support/more-dashboard-apps/cloudflare-apps/) (deprecated).
          - one of `"disable_apps"`
      - `zones_disable_performance`
        - `id` (`zones_disable_performance.id`; string, optional) — Turn off [Rocket Loader](https://developers.cloudflare.com/speed/optimization/content/rocket-loader/), and [Polish](https://developers.cloudflare.com/images/polish/).
          - one of `"disable_performance"`
      - `zones_disable_security`
        - `id` (`zones_disable_security.id`; string, optional) — Turn off [Email Obfuscation](https://developers.cloudflare.com/waf/tools/scrape-shield/email-address-obfuscation/), [Rate Limiting (previous version, deprecated)](https://developers.cloudflare.com/waf/reference/legacy/old-rate-limiting/), [Scrape Shield](https://developers.cloudflare.com/waf/tools/scrape-shield/), [URL (Zone) Lockdown](https://developers.cloudflare.com/waf/tools/zone-lockdown/), and [WAF managed rules (previous version, deprecated)](https://developers.cloudflare.com/waf/reference/legacy/old-waf-managed-rules/).
          - one of `"disable_security"`
      - `zones_disable_zaraz`
        - `id` (`zones_disable_zaraz.id`; string, optional) — Turn off [Zaraz](https://developers.cloudflare.com/zaraz/).
          - one of `"disable_zaraz"`
      - `zones_edge_cache_ttl`
        - `id` (`zones_edge_cache_ttl.id`; string, optional) — Specify how long to cache a resource in the Cloudflare global network. *Edge Cache TTL* is not visible in response headers.
          - one of `"edge_cache_ttl"`
        - `value` (`zones_edge_cache_ttl.value`; integer, optional)
          - maximum: `31536000` · minimum: `1`
      - `zones_email_obfuscation`
        - `id` (`zones_email_obfuscation.id`; string, optional) — Turn on or off **Email Obfuscation**.
          - one of `"email_obfuscation"`
        - `value` (`zones_email_obfuscation.value`; string, optional) — The status of Email Obfuscation.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_explicit_cache_control`
        - `id` (`zones_explicit_cache_control.id`; string, optional) — Origin Cache Control is enabled by default for Free, Pro, and Business domains and disabled by default for Enterprise domains.
          - one of `"explicit_cache_control"`
        - `value` (`zones_explicit_cache_control.value`; string, optional) — The status of Origin Cache Control.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_forwarding_url`
        - `id` (`zones_forwarding_url.id`; string, optional) — Redirects one URL to another using an `HTTP 301/302` redirect. Refer to [Wildcard matching and referencing](https://developers.cloudflare.com/rules/page-rules/reference/wildcard-matching/).
          - one of `"forwarding_url"` · example: `"forwarding_url"`
        - `value` (`zones_forwarding_url.value`; object, optional)
          - `status_code` (`zones_forwarding_url.value.status_code`; integer, optional) — The status code to use for the URL redirect. 301 is a permanent redirect. 302 is a temporary redirect.
            - one of `301`, `302` · example: `"temporary"`
          - `url` (`zones_forwarding_url.value.url`; string, optional) — The URL to redirect the request to. Notes: ${num} refers to the position of '*' in the constraint value.
            - maxLength: `1500` · example: `"http://www.example.com/somewhere/$1/astring/$2/anotherstring/$3"`
      - `zones_host_header_override`
        - `id` (`zones_host_header_override.id`; string, optional) — Apply a specific host header.
          - one of `"host_header_override"`
        - `value` (`zones_host_header_override.value`; string, optional) — The hostname to use in the `Host` header
          - minLength: `1` · example: `"example.com"`
      - `zones_ip_geolocation`
        - `id` (`zones_ip_geolocation.id`; string, optional) — Cloudflare adds a CF-IPCountry HTTP header containing the country code that corresponds to the visitor.
          - one of `"ip_geolocation"` · example: `"ip_geolocation"`
        - `value` (`zones_ip_geolocation.value`; string, optional) — The status of adding the IP Geolocation Header.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_mirage`
        - `id` (`zones_mirage.id`; string, optional) — Cloudflare Mirage reduces bandwidth used by images in mobile browsers. It can accelerate loading of image-heavy websites on very slow mobile connections and HTTP/1.
          - one of `"mirage"` · example: `"mirage"`
        - `value` (`zones_mirage.value`; string, optional) — The status of Mirage.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_opportunistic_encryption`
        - `id` (`zones_opportunistic_encryption.id`; string, optional) — Opportunistic Encryption allows browsers to access HTTP URIs over an encrypted TLS channel. It's not a substitute for HTTPS, but provides additional security for otherwise vulnerable requests.
          - one of `"opportunistic_encryption"` · example: `"opportunistic_encryption"`
        - `value` (`zones_opportunistic_encryption.value`; string, optional) — The status of Opportunistic Encryption.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_origin_error_page_pass_thru`
        - `id` (`zones_origin_error_page_pass_thru.id`; string, optional) — Turn on or off Cloudflare error pages generated from issues sent from the origin server. If enabled, this setting triggers error pages issued by the origin.
          - one of `"origin_error_page_pass_thru"` · example: `"origin_error_page_pass_thru"`
        - `value` (`zones_origin_error_page_pass_thru.value`; string, optional) — The status of Origin Error Page Passthru.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_polish`
        - `id` (`zones_polish.id`; string, optional) — Apply options from the Polish feature of the Cloudflare Speed app.
          - one of `"polish"` · example: `"polish"`
        - `value` (`zones_polish.value`; string, optional) — The level of Polish you want applied to your origin.
          - one of `"off"`, `"lossless"`, `"lossy"` · example: `"lossless"`
      - `zones_resolve_override`
        - `id` (`zones_resolve_override.id`; string, optional) — Change the origin address to the value specified in this setting.
          - one of `"resolve_override"` · example: `"resolve_override"`
        - `value` (`zones_resolve_override.value`; string, optional) — The origin address you want to override with.
          - example: `"example.com"`
      - `zones_respect_strong_etag`
        - `id` (`zones_respect_strong_etag.id`; string, optional) — Turn on or off byte-for-byte equivalency checks between the Cloudflare cache and the origin server.
          - one of `"respect_strong_etag"`
        - `value` (`zones_respect_strong_etag.value`; string, optional) — The status of Respect Strong ETags
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_response_buffering`
        - `id` (`zones_response_buffering.id`; string, optional) — Turn on or off whether Cloudflare should wait for an entire file from the origin server before forwarding it to the site visitor. By default, Cloudflare sends packets to the client as they arrive from the origin server.
          - one of `"response_buffering"`
        - `value` (`zones_response_buffering.value`; string, optional) — The status of Response Buffering
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_rocket_loader`
        - `id` (`zones_rocket_loader.id`; string, optional) — Turn on or off Rocket Loader in the Cloudflare Speed app.
          - one of `"rocket_loader"`
        - `value` (`zones_rocket_loader.value`; string, optional) — The status of Rocket Loader
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_security_level`
        - `id` (`zones_security_level.id`; string, optional) — Control options for the **Security Level** feature from the **Security** app.
          - one of `"security_level"`
        - `value` (`zones_security_level.value`; string, optional)
          - one of `"off"`, `"essentially_off"`, `"low"`, `"medium"`, `"high"`, `"under_attack"` · example: `"under_attack"`
      - `zones_sort_query_string_for_cache`
        - `id` (`zones_sort_query_string_for_cache.id`; string, optional) — Turn on or off the reordering of query strings. When query strings have the same structure, caching improves.
          - one of `"sort_query_string_for_cache"` · example: `"sort_query_string_for_cache"`
        - `value` (`zones_sort_query_string_for_cache.value`; string, optional) — The status of Query String Sort
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_ssl`
        - `id` (`zones_ssl.id`; string, optional) — Control options for the SSL feature of the Edge Certificates tab in the Cloudflare SSL/TLS app.
          - one of `"ssl"`
        - `value` (`zones_ssl.value`; string, optional) — The encryption mode that Cloudflare uses to connect to your origin server.
          - one of `"off"`, `"flexible"`, `"full"`, `"strict"`, `"origin_pull"` · example: `"full"`
      - `zones_true_client_ip_header`
        - `id` (`zones_true_client_ip_header.id`; string, optional) — Turn on or off the True-Client-IP Header feature of the Cloudflare Network app.
          - one of `"true_client_ip_header"` · example: `"true_client_ip_header"`
        - `value` (`zones_true_client_ip_header.value`; string, optional) — The status of True Client IP Header.
          - one of `"on"`, `"off"` · example: `"on"`
      - `zones_waf`
        - `id` (`zones_waf.id`; string, optional) — Turn on or off [WAF managed rules (previous version, deprecated)](https://developers.cloudflare.com/waf/reference/legacy/old-waf-managed-rules/). You cannot enable or disable individual WAF managed rules via Page Rules.
          - one of `"waf"` · example: `"waf"`
        - `value` (`zones_waf.value`; string, optional) — The status of WAF managed rules (previous version).
          - one of `"on"`, `"off"` · example: `"on"`
    - discriminator: `id`
  - `created_on` (`page-rules-update-a-page-rule.response.200.result.created_on`; string, required) — The timestamp of when the Page Rule was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`page-rules-update-a-page-rule.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_on` (`page-rules-update-a-page-rule.response.200.result.modified_on`; string, required) — The timestamp of when the Page Rule was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `priority` (`page-rules-update-a-page-rule.response.200.result.priority`; integer, required) — The priority of the rule, used to define which Page Rule is processed over another. A higher number indicates a higher priority. For example, if you have a catch-all Page Rule (rule A: `/images/*`) but want a more specific Page Rule to take precedence (rule B: `/images/special/*`), specify a higher priority for rule B so it overrides rule A.
    - default: `1`
  - `status` (`page-rules-update-a-page-rule.response.200.result.status`; string, required) — The status of the Page Rule.
    - one of `"active"`, `"disabled"` · default: `"disabled"` · example: `"active"`
  - `targets` (`page-rules-update-a-page-rule.response.200.result.targets`; zones\_targets (array), required) — The rule targets to evaluate on each request.
    - example: `[{"constraint":{"operator":"matches","value":"*example.com/images/*"},"target":"url"}]`
    - one of the following:
      - `zones_url_target`
        - `constraint` (`zones_url_target.constraint`; object, optional) — The constraint of a target.
          - `operator` (`zones_url_target.constraint.operator`; string, required) — The matches operator can use asterisks and pipes as wildcard and 'or' operators.
            - one of `"matches"`, `"contains"`, `"equals"`, `"not_equal"`, `"not_contain"` · default: `"contains"`
          - `value` (`zones_url_target.constraint.value`; string, required) — The URL pattern to match against the current request. The pattern may contain up to four asterisks ('*') as placeholders.
            - pattern: `^(https?://)?(([-a-zA-Z0-9*]*\.)+[-a-zA-Z0-9]{2,20})(:(8080|8443|443|80))?(/[\S]+)?$` · example: `"*example.com/images/*"`
        - `target` (`zones_url_target.target`; string, optional) — A target based on the URL of the request.
          - one of `"url"` · example: `"url"`

### 4XX

Update a Page Rule response failure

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

- `errors` (`page-rules-update-a-page-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`page-rules-update-a-page-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`page-rules-update-a-page-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`page-rules-update-a-page-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/page-rules/methods/update/index.md
