---
title: "Update a Zero Trust Gateway rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a Zero Trust Gateway rule

Path: API Reference › Zero Trust › Gateway › Rules

`PUT /accounts/{account_id}/gateway/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/rules/{rule_id}`

Update a configured Zero Trust Gateway rule.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rule_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.path.rule_id`; string, required) — Identify the API resource with a UUID.
  - format: `uuid` · maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `action` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.action`; string, required) — Specify the action to perform when the associated traffic, identity, and device posture expressions either absent or evaluate to `true`.
  - one of `"on"`, `"off"`, `"allow"`, `"block"`, `"scan"`, `"noscan"`, `"safesearch"`, `"ytrestricted"`, `"isolate"`, `"noisolate"`, `"override"`, `"l4_override"`, `"egress"`, `"resolve"`, `"quarantine"`, `"redirect"`, `"forward"` · example: `"allow"`
- `name` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.name`; string, required) — Specify the rule name.
  - example: `"block bad websites"`
- `description` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.description`; string, optional) — Specify the rule description.
  - default: `""` · example: `"Block bad websites based on their host name."`
- `device_posture` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.device_posture`; string, optional) — Specify the wirefilter expression used for device posture check. The API automatically formats and sanitizes expressions before storing them. To prevent Terraform state drift, use the formatted expression returned in the API response. Reference a device-posture-section policy profile with expand("<profile_id>"). The profile must belong to the same account and support the rule's filters.
  - default: `""` · example: `"any(device_posture.checks.passed[*] in {\"1308749e-fcfb-4ebc-b051-fe022b632644\"})"`
- `enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.enabled`; boolean, optional) — Specify whether the rule is enabled.
  - default: `false` · example: `true`
- `expiration` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.expiration`; object, optional, nullable) — Defines the expiration time stamp and default duration of a DNS policy. Takes precedence over the policy's `schedule` configuration, if any. This does not apply to HTTP or network policies. Settable only for `dns` rules.
  - `expires_at` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.expiration.expires_at`; string, required) — Show the timestamp when the policy expires and stops applying. The value must follow RFC 3339 and include a UTC offset. The system accepts non-zero offsets but converts them to the equivalent UTC+00:00 value and returns timestamps with a trailing Z. Expiration policies ignore client timezones and expire globally at the specified expires_at time.
    - format: `date-time` · example: `"2014-01-01T05:20:20Z"`
  - `duration` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.expiration.duration`; integer, optional) — Defines the default duration a policy active in minutes. Must set in order to use the `reset_expiration` endpoint on this rule.
    - minimum: `5` · example: `10`
- `filters` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.filters`; array of string, optional) — Specify the protocol or layer to evaluate the traffic, identity, and device posture expressions. Can only contain a single value.
  - one of `"http"`, `"dns"`, `"l4"`, `"egress"`, `"dns_resolver"` · example: `["http"]`
- `identity` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.identity`; string, optional) — Specify the wirefilter expression used for identity matching. The API automatically formats and sanitizes expressions before storing them. To prevent Terraform state drift, use the formatted expression returned in the API response. Reference an identity-section policy profile with expand("<profile_id>"). The profile must belong to the same account and support the rule's filters.
  - default: `""` · example: `"any(identity.groups.name[*] in {\"finance\"})"`
- `precedence` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.precedence`; integer, optional) — Set the order of your rules. Lower values indicate higher precedence. At each processing phase, evaluate applicable rules in ascending order of this value. Refer to [Order of enforcement](http://developers.cloudflare.com/learning-paths/secure-internet-traffic/understand-policies/order-of-enforcement/#manage-precedence-with-terraform) to manage precedence via Terraform.
- `rule_settings` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings`; object, optional) — Defines settings for this rule. Settings apply only to specific rule types and must use compatible selectors. If Terraform detects drift, confirm the setting supports your rule type and check whether the API modifies the value. Use API-returned values in your configuration to prevent drift.
  - `add_headers` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.add_headers`; map of array\<string\>, optional, nullable) — Add custom headers to allowed requests as key-value pairs. Use header names as keys that map to arrays of header values. Header values may contain `@{selector.name}` variable references that are interpolated at the edge. Use `@@{` to escape a literal `@{`. A maximum of 20 header operations (add + set + delete) is allowed per policy. Each header name may not exceed 256 bytes and each header value may not exceed 4 KB. Settable only for `http` rules with the action set to `allow`.
    - example: `{"My-Next-Header":["foo","bar"],"X-Custom-Header-Name":["somecustomvalue"]}`
  - `allow_child_bypass` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.allow_child_bypass`; boolean, optional, nullable) — Set to enable MSP children to bypass this rule. Only parent MSP accounts can set this. this rule. Settable for all types of rules.
    - example: `false`
  - `biso_admin_controls` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls`; object, optional) — Configure browser isolation behavior. Settable only for `http` rules with the action set to `isolate`.
    - `copy` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.copy`; string, optional) — Configure copy behavior. If set to remote_only, users cannot copy isolated content from the remote browser to the local clipboard. If this field is absent, copying remains enabled. Applies only when version == "v2".
      - one of `"enabled"`, `"disabled"`, `"remote_only"` · example: `"remote_only"`
    - `dcp` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.dcp`; boolean, optional) — Set to false to enable copy-pasting. Only applies when `version == "v1"`.
    - `dd` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.dd`; boolean, optional) — Set to false to enable downloading. Only applies when `version == "v1"`.
    - `dk` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.dk`; boolean, optional) — Set to false to enable keyboard usage. Only applies when `version == "v1"`.
    - `download` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.download`; string, optional) — Configure download behavior. When set to remote_only, users can view downloads but cannot save them. If this field is absent, downloading remains enabled. Applies only when version == "v2".
      - one of `"enabled"`, `"disabled"`, `"remote_only"` · example: `"enabled"`
    - `dp` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.dp`; boolean, optional) — Set to false to enable printing. Only applies when `version == "v1"`.
      - example: `false`
    - `du` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.du`; boolean, optional) — Set to false to enable uploading. Only applies when `version == "v1"`.
    - `keyboard` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.keyboard`; string, optional) — Configure keyboard usage behavior. When set to enable_read_only_actions, only approved browser commands (find, copy, print, zoom, and select-all) may execute; other keyboard input is blocked from reaching the page. Copy and print remain subject to their independent controls. If this field is absent, keyboard usage remains enabled. Applies only when version == "v2". The enable_read_only_actions value requires an explicit version of "v2".
      - one of `"enabled"`, `"disabled"`, `"enable_read_only_actions"` · example: `"enabled"`
    - `paste` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.paste`; string, optional) — Configure paste behavior. If set to remote_only, users cannot paste content from the local clipboard into isolated pages. If this field is absent, pasting remains enabled. Applies only when version == "v2".
      - one of `"enabled"`, `"disabled"`, `"remote_only"` · example: `"enabled"`
    - `printing` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.printing`; string, optional) — Configure print behavior. Default, Printing is enabled. Applies only when version == "v2".
      - one of `"enabled"`, `"disabled"` · example: `"enabled"`
    - `upload` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.upload`; string, optional) — Configure upload behavior. If this field is absent, uploading remains enabled. Applies only when version == "v2".
      - one of `"enabled"`, `"disabled"` · example: `"enabled"`
    - `version` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.version`; string, optional) — Indicate which version of the browser isolation controls should apply.
      - one of `"v1"`, `"v2"` · default: `"v1"`
    - `wm_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.biso_admin_controls.wm_id`; string, optional) — Specify the watermark ID (UUID) to apply to the isolated browser session. When present, enables watermark rendering in the isolated browser.
      - format: `uuid` · maxLength: `36` · minLength: `1` · example: `"475345dc-5299-4b6e-8f6a-3d3e4c8e9f1a"`
  - `block_page` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.block_page`; object, optional, nullable) — Configure custom block page settings. If missing or null, use the account settings. Settable only for `http` rules with the action set to `block`.
    - `target_uri` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.block_page.target_uri`; string, required) — Specify the URI to which the user is redirected.
      - format: `uri`
    - `include_context` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.block_page.include_context`; boolean, optional) — Specify whether to pass the context information as query parameters.
  - `block_page_enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.block_page_enabled`; boolean, optional) — Enable the custom block page. Settable only for `dns` rules with action `block`.
    - example: `true`
  - `block_reason` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.block_reason`; string, optional, nullable) — Explain why the rule blocks the request. The custom block page shows this text (if enabled). Settable only for `dns`, `l4`, and `http` rules when the action set to `block`.
    - example: `"This website is a security risk"`
  - `bypass_parent_rule` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.bypass_parent_rule`; boolean, optional, nullable) — Set to enable MSP accounts to bypass their parent's rules. Only MSP child accounts can set this. Settable for all types of rules.
    - example: `false`
  - `check_session` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.check_session`; object, optional, nullable) — Configure session check behavior. Settable only for `l4` and `http` rules with the action set to `allow`.
    - `duration` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.check_session.duration`; string, optional) — Sets the required session freshness threshold. The API returns a normalized version of this value.
      - example: `"300s"`
    - `enforce` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.check_session.enforce`; boolean, optional) — Enable session enforcement.
      - example: `true`
  - `delete_headers` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.delete_headers`; array of string, optional, nullable) — Remove headers from allowed requests by name. A maximum of 20 header operations (add + set + delete) is allowed per policy. Each header name may not exceed 256 bytes. Settable only for `http` rules with the action set to `allow`.
    - example: `["X-Old-Header","X-Remove-Me"]`
  - `dns_resolvers` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers`; object, optional, nullable) — Configure custom resolvers to route queries that match the resolver policy. Unused with 'resolve_dns_through_cloudflare' or 'resolve_dns_internally' settings. DNS queries get routed to the address closest to their origin. Only valid when a rule's action set to 'resolve'. Settable only for `dns_resolver` rules.
    - `ipv4` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv4`; array of object, optional)
      - `ip` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv4.ip`; string, required) — Specify the IPv4 address of the upstream resolver.
        - example: `"2.2.2.2"`
      - `port` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv4.port`; integer, optional) — Specify a port number to use for the upstream resolver. Defaults to 53 if unspecified.
        - example: `5053`
      - `route_through_private_network` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv4.route_through_private_network`; boolean, optional) — Indicate whether to connect to this resolver over a private network. Must set when vnet_id set.
        - example: `true`
      - `vnet_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv4.vnet_id`; string, optional) — Specify an optional virtual network for this resolver. Uses default virtual network id if omitted.
        - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `ipv6` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv6`; array of object, optional)
      - `ip` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv6.ip`; string, required) — Specify the IPv6 address of the upstream resolver.
        - example: `"2001:DB8::"`
      - `port` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv6.port`; integer, optional) — Specify a port number to use for the upstream resolver. Defaults to 53 if unspecified.
        - example: `5053`
      - `route_through_private_network` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv6.route_through_private_network`; boolean, optional) — Indicate whether to connect to this resolver over a private network. Must set when vnet_id set.
        - example: `true`
      - `vnet_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.dns_resolvers.ipv6.vnet_id`; string, optional) — Specify an optional virtual network for this resolver. Uses default virtual network id if omitted.
        - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `egress` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.egress`; object, optional, nullable) — Configure how Gateway Proxy traffic egresses. You can enable this setting for rules with Egress actions and filters, or omit it to indicate local egress via WARP IPs. Settable only for `egress` rules.
    - `ipv4` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.egress.ipv4`; string, optional) — Specify the IPv4 address to use for egress.
      - example: `"192.0.2.2"`
    - `ipv4_fallback` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.egress.ipv4_fallback`; string, optional) — Specify the fallback IPv4 address to use for egress when the primary IPv4 fails. Set '0.0.0.0' to indicate local egress via WARP IPs.
      - example: `"192.0.2.3"`
    - `ipv6` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.egress.ipv6`; string, optional) — Specify the IPv6 range to use for egress.
      - example: `"2001:DB8::/64"`
  - `forensic_copy` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.forensic_copy`; object, optional, nullable) — Configure whether a copy of the HTTP request will be sent to storage when the rule matches.
    - `enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.forensic_copy.enabled`; boolean, optional) — Enable sending the copy to storage.
  - `forward` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.forward`; object, optional, nullable) — Forward matching HTTP requests to a Worker. Required for `http` rules with the action set to `forward`.
    - `worker_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.forward.worker_id`; string, required) — Specify the public Worker ID of the target Worker.
      - pattern: `^[0-9a-f]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
  - `ignore_cname_category_matches` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.ignore_cname_category_matches`; boolean, optional) — Ignore category matches at CNAME domains in a response. When off, evaluate categories in this rule against all CNAME domain categories in the response. Settable only for `dns` and `dns_resolver` rules.
    - example: `true`
  - `insecure_disable_dnssec_validation` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.insecure_disable_dnssec_validation`; boolean, optional) — Specify whether to disable DNSSEC validation (for Allow actions) [INSECURE]. Settable only for `dns` rules.
    - example: `false`
  - `ip_categories` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.ip_categories`; boolean, optional) — Enable IPs in DNS resolver category blocks. The system blocks only domain name categories unless you enable this setting. Settable only for `dns` and `dns_resolver` rules.
    - example: `true`
  - `ip_indicator_feeds` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.ip_indicator_feeds`; boolean, optional) — Indicates whether to include IPs in DNS resolver indicator feed blocks. Default, indicator feeds block only domain names. Settable only for `dns` and `dns_resolver` rules.
    - example: `true`
  - `l4override` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.l4override`; object, optional, nullable) — Send matching traffic to the supplied destination IP address and port. Settable only for `l4` rules with the action set to `l4_override`.
    - `ip` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.l4override.ip`; string, optional) — Defines the IPv4 or IPv6 address.
      - example: `"1.1.1.1"`
    - `port` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.l4override.port`; integer, optional) — Defines a port number to use for TCP/UDP overrides.
  - `notification_settings` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.notification_settings`; object, optional, nullable) — Configure a notification to display on the user's device when this rule matched. Settable for all types of rules with the action set to `block`.
    - `enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.notification_settings.enabled`; boolean, optional) — Enable notification.
    - `include_context` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.notification_settings.include_context`; boolean, optional) — Indicates whether to pass the context information as query parameters.
    - `msg` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.notification_settings.msg`; string, optional) — Customize the message shown in the notification.
    - `support_url` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.notification_settings.support_url`; string, optional) — Defines an optional URL to direct users to additional information. If unset, the notification opens a block page.
  - `override_host` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.override_host`; string, optional) — Defines a hostname for override, for the matching DNS queries. Settable only for `dns` rules with the action set to `override`.
    - example: `"example.com"`
  - `override_ips` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.override_ips`; array of string, optional, nullable) — Defines a an IP or set of IPs for overriding matched DNS queries. Settable only for `dns` rules with the action set to `override`.
    - example: `["1.1.1.1","2.2.2.2"]`
  - `payload_log` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.payload_log`; object, optional, nullable) — Configure DLP payload logging. Settable only for `http` rules.
    - `enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.payload_log.enabled`; boolean, optional) — Enable DLP payload logging for this rule.
      - example: `true`
  - `quarantine` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.quarantine`; object, optional, nullable) — Configure settings that apply to quarantine rules. Settable only for `http` rules.
    - `file_types` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.quarantine.file_types`; array of string, optional) — Specify the types of files to sandbox.
      - one of `"exe"`, `"pdf"`, `"doc"`, `"docm"`, `"docx"`, `"rtf"`, `"ppt"`, `"pptx"`, `"xls"`, `"xlsm"`, `"xlsx"`, `"zip"`, `"rar"`
  - `redirect` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.redirect`; object, optional, nullable) — Apply settings to redirect rules. Settable only for `http` rules with the action set to `redirect`.
    - `target_uri` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.redirect.target_uri`; string, required) — Specify the URI to which the user is redirected.
      - format: `uri`
    - `include_context` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.redirect.include_context`; boolean, optional) — Specify whether to pass the context information as query parameters.
    - `preserve_path_and_query` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.redirect.preserve_path_and_query`; boolean, optional) — Specify whether to append the path and query parameters from the original request to target_uri.
  - `resolve_dns_internally` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.resolve_dns_internally`; object, optional, nullable) — Configure to forward the query to the internal DNS service, passing the specified 'view_id' as input. Not used when 'dns_resolvers' is specified or 'resolve_dns_through_cloudflare' is set. Only valid when a rule's action set to 'resolve'. Settable only for `dns_resolver` rules.
    - `fallback` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.resolve_dns_internally.fallback`; string, optional) — Specify the fallback behavior to apply when the internal DNS response code differs from 'NOERROR' or when the response data contains only CNAME records for 'A' or 'AAAA' queries.
      - one of `"none"`, `"public_dns"`
    - `view_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.resolve_dns_internally.view_id`; string, optional) — Specify the internal DNS view identifier to pass to the internal DNS service.
  - `resolve_dns_through_cloudflare` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.resolve_dns_through_cloudflare`; boolean, optional, nullable) — Enable to send queries that match the policy to Cloudflare's default 1.1.1.1 DNS resolver. Cannot set when 'dns_resolvers' specified or 'resolve_dns_internally' is set. Only valid when a rule's action set to 'resolve'. Settable only for `dns_resolver` rules.
    - example: `true`
  - `set_headers` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.set_headers`; map of array\<string\>, optional, nullable) — Replace existing headers on allowed requests with the specified key-value pairs. If a header does not exist, it is added. Header values may contain `@{selector.name}` variable references that are interpolated at the edge. Use `@@{` to escape a literal `@{`. A maximum of 20 header operations (add + set + delete) is allowed per policy. Each header name may not exceed 256 bytes and each header value may not exceed 4 KB. Settable only for `http` rules with the action set to `allow`.
    - example: `{"X-User-Identity":["user=@{identity.name}"]}`
  - `untrusted_cert` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.untrusted_cert`; object, optional, nullable) — Configure behavior when an upstream certificate is invalid or an SSL error occurs. Settable only for `http` rules with the action set to `allow`.
    - `action` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.rule_settings.untrusted_cert.action`; string, optional) — Defines the action performed when an untrusted certificate seen. The default action an error with HTTP code 526.
      - one of `"pass_through"`, `"block"`, `"error"` · example: `"error"`
- `schedule` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule`; object, optional, nullable) — Defines the schedule for activating DNS policies. Settable only for `dns` and `dns_resolver` rules.
  - `fri` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule.fri`; string, optional) — Specify the time intervals when the rule is active on Fridays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Fridays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
    - example: `"08:00-12:30,13:30-17:00"`
  - `mon` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule.mon`; string, optional) — Specify the time intervals when the rule is active on Mondays, in the increasing order from 00:00-24:00(capped at maximum of 6 time splits). If this parameter omitted, the rule is deactivated on Mondays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
    - example: `"08:00-12:30,13:30-17:00"`
  - `sat` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule.sat`; string, optional) — Specify the time intervals when the rule is active on Saturdays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Saturdays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
    - example: `"08:00-12:30,13:30-17:00"`
  - `sun` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule.sun`; string, optional) — Specify the time intervals when the rule is active on Sundays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Sundays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
    - example: `"08:00-12:30,13:30-17:00"`
  - `thu` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule.thu`; string, optional) — Specify the time intervals when the rule is active on Thursdays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Thursdays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
    - example: `"08:00-12:30,13:30-17:00"`
  - `time_zone` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule.time_zone`; string, optional) — Specify the time zone for rule evaluation. When a [valid time zone city name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List) is provided, Gateway always uses the current time for that time zone. When this parameter is omitted, Gateway uses the time zone determined from the user's IP address. Colo time zone is used when the user's IP address does not resolve to a location.
    - default: `""` · example: `"America/New York"`
  - `tue` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule.tue`; string, optional) — Specify the time intervals when the rule is active on Tuesdays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Tuesdays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
    - example: `"08:00-12:30,13:30-17:00"`
  - `wed` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.schedule.wed`; string, optional) — Specify the time intervals when the rule is active on Wednesdays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Wednesdays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
    - example: `"08:00-12:30,13:30-17:00"`
- `traffic` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.traffic`; string, optional) — Specify the wirefilter expression used for traffic matching. The API automatically formats and sanitizes expressions before storing them. To prevent Terraform state drift, use the formatted expression returned in the API response. Reference a traffic-section policy profile with expand("<profile_id>"). The profile must belong to the same account and support the rule's filters.
  - default: `""` · example: `"http.request.uri matches \".*a/partial/uri.*\" and http.request.host in $01302951-49f9-47c9-a400-0297e60b6a10"`

## Example request

```json
{
  "action": "allow",
  "description": "Block bad websites based on their host name.",
  "device_posture": "any(device_posture.checks.passed[*] in {\"1308749e-fcfb-4ebc-b051-fe022b632644\"})",
  "enabled": true,
  "expiration": {
    "duration": 10,
    "expires_at": "2014-01-01T05:20:20Z"
  },
  "filters": [
    "http"
  ],
  "identity": "any(identity.groups.name[*] in {\"finance\"})",
  "name": "block bad websites",
  "precedence": 0,
  "rule_settings": {
    "add_headers": {
      "My-Next-Header": [
        "foo",
        "bar"
      ],
      "X-Custom-Header-Name": [
        "somecustomvalue"
      ]
    },
    "allow_child_bypass": false,
    "biso_admin_controls": {
      "copy": "remote_only",
      "dcp": true,
      "dd": true,
      "dk": true,
      "download": "enabled",
      "dp": false,
      "du": true,
      "keyboard": "enabled",
      "paste": "enabled",
      "printing": "enabled",
      "upload": "enabled",
      "version": "v1",
      "wm_id": "475345dc-5299-4b6e-8f6a-3d3e4c8e9f1a"
    },
    "block_page": {
      "include_context": true,
      "target_uri": "http://example.com"
    },
    "block_page_enabled": true,
    "block_reason": "This website is a security risk",
    "bypass_parent_rule": false,
    "check_session": {
      "duration": "300s",
      "enforce": true
    },
    "delete_headers": [
      "X-Old-Header",
      "X-Remove-Me"
    ],
    "dns_resolvers": {
      "ipv4": [
        {
          "ip": "2.2.2.2",
          "port": 5053,
          "route_through_private_network": true,
          "vnet_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
        }
      ],
      "ipv6": [
        {
          "ip": "2001:DB8::",
          "port": 5053,
          "route_through_private_network": true,
          "vnet_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
        }
      ]
    },
    "egress": {
      "ipv4": "192.0.2.2",
      "ipv4_fallback": "192.0.2.3",
      "ipv6": "2001:DB8::/64"
    },
    "forensic_copy": {
      "enabled": true
    },
    "forward": {
      "worker_id": "0123456789abcdef0123456789abcdef"
    },
    "ignore_cname_category_matches": true,
    "insecure_disable_dnssec_validation": false,
    "ip_categories": true,
    "ip_indicator_feeds": true,
    "l4override": {
      "ip": "1.1.1.1",
      "port": 0
    },
    "notification_settings": {
      "enabled": true,
      "include_context": true,
      "msg": "string",
      "support_url": "string"
    },
    "override_host": "example.com",
    "override_ips": [
      "1.1.1.1",
      "2.2.2.2"
    ],
    "payload_log": {
      "enabled": true
    },
    "quarantine": {
      "file_types": [
        "exe"
      ]
    },
    "redirect": {
      "include_context": true,
      "preserve_path_and_query": true,
      "target_uri": "http://example.com"
    },
    "resolve_dns_internally": {
      "fallback": "none",
      "view_id": "string"
    },
    "resolve_dns_through_cloudflare": true,
    "set_headers": {
      "X-User-Identity": [
        "user=@{identity.name}"
      ]
    },
    "untrusted_cert": {
      "action": "error"
    }
  },
  "schedule": {
    "fri": "08:00-12:30,13:30-17:00",
    "mon": "08:00-12:30,13:30-17:00",
    "sat": "08:00-12:30,13:30-17:00",
    "sun": "08:00-12:30,13:30-17:00",
    "thu": "08:00-12:30,13:30-17:00",
    "time_zone": "America/New York",
    "tue": "08:00-12:30,13:30-17:00",
    "wed": "08:00-12:30,13:30-17:00"
  },
  "traffic": "http.request.uri matches \".*a/partial/uri.*\" and http.request.host in $01302951-49f9-47c9-a400-0297e60b6a10"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust gateway rules update <rule-id> \
    --action <action> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"allow","name":"block bad websites"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const gatewayRule = await client.zeroTrust.gateway.rules.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '699d98642c564d2e855e9661899b7252',
    action: 'allow',
    name: 'block bad websites',
  },
);

console.log(gatewayRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
gateway_rule = client.zero_trust.gateway.rules.update(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
    action="allow",
    name="block bad websites",
)
print(gateway_rule.id)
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
  gatewayRule, err := client.ZeroTrust.Gateway.Rules.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.GatewayRuleUpdateParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      Action: cloudflare.F(zero_trust.GatewayRuleUpdateParamsActionAllow),
      Name: cloudflare.F("block bad websites"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", gatewayRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_gateway_policy" "example_zero_trust_gateway_policy" {
  account_id = "699d98642c564d2e855e9661899b7252"
  action = "allow"
  name = "block bad websites"
  description = "Block bad websites based on their host name."
  device_posture = "any(device_posture.checks.passed[*] in {\"1308749e-fcfb-4ebc-b051-fe022b632644\"})"
  enabled = true
  expiration = {
    expires_at = "2014-01-01T05:20:20Z"
    duration = 10
  }
  filters = ["http"]
  identity = "any(identity.groups.name[*] in {\"finance\"})"
  precedence = 0
  rule_settings = {
    add_headers = {
      My-Next-Header = ["foo", "bar"]
      X-Custom-Header-Name = ["somecustomvalue"]
    }
    allow_child_bypass = false
    biso_admin_controls = {
      copy = "remote_only"
      dcp = true
      dd = true
      dk = true
      download = "enabled"
      dp = false
      du = true
      keyboard = "enabled"
      paste = "enabled"
      printing = "enabled"
      upload = "enabled"
      version = "v1"
      wm_id = "475345dc-5299-4b6e-8f6a-3d3e4c8e9f1a"
    }
    block_page = {
      target_uri = "https://example.com"
      include_context = true
    }
    block_page_enabled = true
    block_reason = "This website is a security risk"
    bypass_parent_rule = false
    check_session = {
      duration = "300s"
      enforce = true
    }
    delete_headers = ["X-Old-Header", "X-Remove-Me"]
    dns_resolvers = {
      ipv4 = [{
        ip = "2.2.2.2"
        port = 5053
        route_through_private_network = true
        vnet_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      }]
      ipv6 = [{
        ip = "2001:DB8::"
        port = 5053
        route_through_private_network = true
        vnet_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      }]
    }
    egress = {
      ipv4 = "192.0.2.2"
      ipv4_fallback = "192.0.2.3"
      ipv6 = "2001:DB8::/64"
    }
    forensic_copy = {
      enabled = true
    }
    forward = {
      worker_id = "0123456789abcdef0123456789abcdef"
    }
    ignore_cname_category_matches = true
    insecure_disable_dnssec_validation = false
    ip_categories = true
    ip_indicator_feeds = true
    l4override = {
      ip = "1.1.1.1"
      port = 0
    }
    notification_settings = {
      enabled = true
      include_context = true
      msg = "msg"
      support_url = "support_url"
    }
    override_host = "example.com"
    override_ips = ["1.1.1.1", "2.2.2.2"]
    payload_log = {
      enabled = true
    }
    quarantine = {
      file_types = ["exe"]
    }
    redirect = {
      target_uri = "https://example.com"
      include_context = true
      preserve_path_and_query = true
    }
    resolve_dns_internally = {
      fallback = "none"
      view_id = "view_id"
    }
    resolve_dns_through_cloudflare = true
    set_headers = {
      X-User-Identity = ["user=@{identity.name}"]
    }
    untrusted_cert = {
      action = "error"
    }
  }
  schedule = {
    fri = "08:00-12:30,13:30-17:00"
    mon = "08:00-12:30,13:30-17:00"
    sat = "08:00-12:30,13:30-17:00"
    sun = "08:00-12:30,13:30-17:00"
    thu = "08:00-12:30,13:30-17:00"
    time_zone = "America/New York"
    tue = "08:00-12:30,13:30-17:00"
    wed = "08:00-12:30,13:30-17:00"
  }
  traffic = "http.request.uri matches \".*a/partial/uri.*\" and http.request.host in $01302951-49f9-47c9-a400-0297e60b6a10"
}

# Import an existing cloudflare_zero_trust_gateway_policy:
# terraform import cloudflare_zero_trust_gateway_policy.example '<account_id>/<rule_id>'
```

## Responses

### 200

Update a Zero Trust Gateway rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "action": "allow",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "deleted_at": "2019-08-24T14:15:22Z",
    "description": "Block bad websites based on their host name.",
    "device_posture": "any(device_posture.checks.passed[*] in {\"1308749e-fcfb-4ebc-b051-fe022b632644\"})",
    "enabled": true,
    "expiration": {
      "duration": 10,
      "expired": false,
      "expires_at": "2014-01-01T05:20:20Z"
    },
    "filters": [
      "http"
    ],
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "identity": "any(identity.groups.name[*] in {\"finance\"})",
    "name": "block bad websites",
    "precedence": 0,
    "read_only": true,
    "rule_settings": {
      "add_headers": {
        "My-Next-Header": [
          "foo",
          "bar"
        ],
        "X-Custom-Header-Name": [
          "somecustomvalue"
        ]
      },
      "allow_child_bypass": false,
      "biso_admin_controls": {
        "copy": "remote_only",
        "dcp": true,
        "dd": true,
        "dk": true,
        "download": "enabled",
        "dp": false,
        "du": true,
        "keyboard": "enabled",
        "paste": "enabled",
        "printing": "enabled",
        "upload": "enabled",
        "version": "v1",
        "wm_id": "475345dc-5299-4b6e-8f6a-3d3e4c8e9f1a"
      },
      "block_page": {
        "include_context": true,
        "target_uri": "http://example.com"
      },
      "block_page_enabled": true,
      "block_reason": "This website is a security risk",
      "bypass_parent_rule": false,
      "check_session": {
        "duration": "300s",
        "enforce": true
      },
      "delete_headers": [
        "X-Old-Header",
        "X-Remove-Me"
      ],
      "dns_resolvers": {
        "ipv4": [
          {
            "ip": "2.2.2.2",
            "port": 5053,
            "route_through_private_network": true,
            "vnet_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
          }
        ],
        "ipv6": [
          {
            "ip": "2001:DB8::",
            "port": 5053,
            "route_through_private_network": true,
            "vnet_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
          }
        ]
      },
      "egress": {
        "ipv4": "192.0.2.2",
        "ipv4_fallback": "192.0.2.3",
        "ipv6": "2001:DB8::/64"
      },
      "forensic_copy": {
        "enabled": true
      },
      "forward": {
        "worker_id": "0123456789abcdef0123456789abcdef"
      },
      "ignore_cname_category_matches": true,
      "insecure_disable_dnssec_validation": false,
      "ip_categories": true,
      "ip_indicator_feeds": true,
      "l4override": {
        "ip": "1.1.1.1",
        "port": 0
      },
      "notification_settings": {
        "enabled": true,
        "include_context": true,
        "msg": "string",
        "support_url": "string"
      },
      "override_host": "example.com",
      "override_ips": [
        "1.1.1.1",
        "2.2.2.2"
      ],
      "payload_log": {
        "enabled": true
      },
      "quarantine": {
        "file_types": [
          "exe"
        ]
      },
      "redirect": {
        "include_context": true,
        "preserve_path_and_query": true,
        "target_uri": "http://example.com"
      },
      "resolve_dns_internally": {
        "fallback": "none",
        "view_id": "string"
      },
      "resolve_dns_through_cloudflare": true,
      "set_headers": {
        "X-User-Identity": [
          "user=@{identity.name}"
        ]
      },
      "untrusted_cert": {
        "action": "error"
      }
    },
    "schedule": {
      "fri": "08:00-12:30,13:30-17:00",
      "mon": "08:00-12:30,13:30-17:00",
      "sat": "08:00-12:30,13:30-17:00",
      "sun": "08:00-12:30,13:30-17:00",
      "thu": "08:00-12:30,13:30-17:00",
      "time_zone": "America/New York",
      "tue": "08:00-12:30,13:30-17:00",
      "wed": "08:00-12:30,13:30-17:00"
    },
    "sharable": true,
    "source_account": "string",
    "traffic": "http.request.uri matches \".*a/partial/uri.*\" and http.request.host in $01302951-49f9-47c9-a400-0297e60b6a10",
    "updated_at": "2014-01-01T05:20:00.12345Z",
    "version": 1,
    "warning_status": "string"
  }
}
```

- `errors` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result`; object, optional)
  - `action` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.action`; string, required) — Specify the action to perform when the associated traffic, identity, and device posture expressions either absent or evaluate to `true`.
    - one of `"on"`, `"off"`, `"allow"`, `"block"`, `"scan"`, `"noscan"`, `"safesearch"`, `"ytrestricted"`, `"isolate"`, `"noisolate"`, `"override"`, `"l4_override"`, `"egress"`, `"resolve"`, `"quarantine"`, `"redirect"`, `"forward"` · example: `"allow"`
  - `enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.enabled`; boolean, required) — Specify whether the rule is enabled.
    - default: `false` · example: `true`
  - `filters` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.filters`; array of string, required) — Specify the protocol or layer to evaluate the traffic, identity, and device posture expressions. Can only contain a single value.
    - one of `"http"`, `"dns"`, `"l4"`, `"egress"`, `"dns_resolver"` · example: `["http"]`
  - `name` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.name`; string, required) — Specify the rule name.
    - example: `"block bad websites"`
  - `precedence` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.precedence`; integer, required) — Set the order of your rules. Lower values indicate higher precedence. At each processing phase, evaluate applicable rules in ascending order of this value. Refer to [Order of enforcement](http://developers.cloudflare.com/learning-paths/secure-internet-traffic/understand-policies/order-of-enforcement/#manage-precedence-with-terraform) to manage precedence via Terraform.
  - `traffic` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.traffic`; string, required) — Specify the wirefilter expression used for traffic matching. The API automatically formats and sanitizes expressions before storing them. To prevent Terraform state drift, use the formatted expression returned in the API response. Reference a traffic-section policy profile with expand("<profile_id>"). The profile must belong to the same account and support the rule's filters.
    - default: `""` · example: `"http.request.uri matches \".*a/partial/uri.*\" and http.request.host in $01302951-49f9-47c9-a400-0297e60b6a10"`
  - `created_at` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `deleted_at` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.deleted_at`; string, optional, nullable) — Indicate the date of deletion, if any.
    - format: `date-time`
  - `description` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.description`; string, optional) — Specify the rule description.
    - default: `""` · example: `"Block bad websites based on their host name."`
  - `device_posture` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.device_posture`; string, optional) — Specify the wirefilter expression used for device posture check. The API automatically formats and sanitizes expressions before storing them. To prevent Terraform state drift, use the formatted expression returned in the API response. Reference a device-posture-section policy profile with expand("<profile_id>"). The profile must belong to the same account and support the rule's filters.
    - default: `""` · example: `"any(device_posture.checks.passed[*] in {\"1308749e-fcfb-4ebc-b051-fe022b632644\"})"`
  - `expiration` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.expiration`; object, optional, nullable) — Defines the expiration time stamp and default duration of a DNS policy. Takes precedence over the policy's `schedule` configuration, if any. This does not apply to HTTP or network policies. Settable only for `dns` rules.
    - `expires_at` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.expiration.expires_at`; string, required) — Show the timestamp when the policy expires and stops applying. The value must follow RFC 3339 and include a UTC offset. The system accepts non-zero offsets but converts them to the equivalent UTC+00:00 value and returns timestamps with a trailing Z. Expiration policies ignore client timezones and expire globally at the specified expires_at time.
      - format: `date-time` · example: `"2014-01-01T05:20:20Z"`
    - `duration` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.expiration.duration`; integer, optional) — Defines the default duration a policy active in minutes. Must set in order to use the `reset_expiration` endpoint on this rule.
      - minimum: `5` · example: `10`
    - `expired` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.expiration.expired`; boolean, optional) — Indicates whether the policy is expired.
      - example: `false`
  - `id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.id`; string, optional) — Identify the API resource with a UUID.
    - format: `uuid` · maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `identity` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.identity`; string, optional) — Specify the wirefilter expression used for identity matching. The API automatically formats and sanitizes expressions before storing them. To prevent Terraform state drift, use the formatted expression returned in the API response. Reference an identity-section policy profile with expand("<profile_id>"). The profile must belong to the same account and support the rule's filters.
    - default: `""` · example: `"any(identity.groups.name[*] in {\"finance\"})"`
  - `read_only` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.read_only`; boolean, optional) — Indicate that this rule is shared via the Orgs API and read only.
  - `rule_settings` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings`; object, optional) — Defines settings for this rule. Settings apply only to specific rule types and must use compatible selectors. If Terraform detects drift, confirm the setting supports your rule type and check whether the API modifies the value. Use API-returned values in your configuration to prevent drift.
    - `add_headers` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.add_headers`; map of array\<string\>, optional, nullable) — Add custom headers to allowed requests as key-value pairs. Use header names as keys that map to arrays of header values. Header values may contain `@{selector.name}` variable references that are interpolated at the edge. Use `@@{` to escape a literal `@{`. A maximum of 20 header operations (add + set + delete) is allowed per policy. Each header name may not exceed 256 bytes and each header value may not exceed 4 KB. Settable only for `http` rules with the action set to `allow`.
      - example: `{"My-Next-Header":["foo","bar"],"X-Custom-Header-Name":["somecustomvalue"]}`
    - `allow_child_bypass` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.allow_child_bypass`; boolean, optional, nullable) — Set to enable MSP children to bypass this rule. Only parent MSP accounts can set this. this rule. Settable for all types of rules.
      - example: `false`
    - `biso_admin_controls` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls`; object, optional) — Configure browser isolation behavior. Settable only for `http` rules with the action set to `isolate`.
      - `copy` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.copy`; string, optional) — Configure copy behavior. If set to remote_only, users cannot copy isolated content from the remote browser to the local clipboard. If this field is absent, copying remains enabled. Applies only when version == "v2".
        - one of `"enabled"`, `"disabled"`, `"remote_only"` · example: `"remote_only"`
      - `dcp` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.dcp`; boolean, optional) — Set to false to enable copy-pasting. Only applies when `version == "v1"`.
      - `dd` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.dd`; boolean, optional) — Set to false to enable downloading. Only applies when `version == "v1"`.
      - `dk` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.dk`; boolean, optional) — Set to false to enable keyboard usage. Only applies when `version == "v1"`.
      - `download` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.download`; string, optional) — Configure download behavior. When set to remote_only, users can view downloads but cannot save them. If this field is absent, downloading remains enabled. Applies only when version == "v2".
        - one of `"enabled"`, `"disabled"`, `"remote_only"` · example: `"enabled"`
      - `dp` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.dp`; boolean, optional) — Set to false to enable printing. Only applies when `version == "v1"`.
        - example: `false`
      - `du` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.du`; boolean, optional) — Set to false to enable uploading. Only applies when `version == "v1"`.
      - `keyboard` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.keyboard`; string, optional) — Configure keyboard usage behavior. When set to enable_read_only_actions, only approved browser commands (find, copy, print, zoom, and select-all) may execute; other keyboard input is blocked from reaching the page. Copy and print remain subject to their independent controls. If this field is absent, keyboard usage remains enabled. Applies only when version == "v2". The enable_read_only_actions value requires an explicit version of "v2".
        - one of `"enabled"`, `"disabled"`, `"enable_read_only_actions"` · example: `"enabled"`
      - `paste` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.paste`; string, optional) — Configure paste behavior. If set to remote_only, users cannot paste content from the local clipboard into isolated pages. If this field is absent, pasting remains enabled. Applies only when version == "v2".
        - one of `"enabled"`, `"disabled"`, `"remote_only"` · example: `"enabled"`
      - `printing` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.printing`; string, optional) — Configure print behavior. Default, Printing is enabled. Applies only when version == "v2".
        - one of `"enabled"`, `"disabled"` · example: `"enabled"`
      - `upload` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.upload`; string, optional) — Configure upload behavior. If this field is absent, uploading remains enabled. Applies only when version == "v2".
        - one of `"enabled"`, `"disabled"` · example: `"enabled"`
      - `version` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.version`; string, optional) — Indicate which version of the browser isolation controls should apply.
        - one of `"v1"`, `"v2"` · default: `"v1"`
      - `wm_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.biso_admin_controls.wm_id`; string, optional) — Specify the watermark ID (UUID) to apply to the isolated browser session. When present, enables watermark rendering in the isolated browser.
        - format: `uuid` · maxLength: `36` · minLength: `1` · example: `"475345dc-5299-4b6e-8f6a-3d3e4c8e9f1a"`
    - `block_page` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.block_page`; object, optional, nullable) — Configure custom block page settings. If missing or null, use the account settings. Settable only for `http` rules with the action set to `block`.
      - `target_uri` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.block_page.target_uri`; string, required) — Specify the URI to which the user is redirected.
        - format: `uri`
      - `include_context` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.block_page.include_context`; boolean, optional) — Specify whether to pass the context information as query parameters.
    - `block_page_enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.block_page_enabled`; boolean, optional) — Enable the custom block page. Settable only for `dns` rules with action `block`.
      - example: `true`
    - `block_reason` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.block_reason`; string, optional, nullable) — Explain why the rule blocks the request. The custom block page shows this text (if enabled). Settable only for `dns`, `l4`, and `http` rules when the action set to `block`.
      - example: `"This website is a security risk"`
    - `bypass_parent_rule` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.bypass_parent_rule`; boolean, optional, nullable) — Set to enable MSP accounts to bypass their parent's rules. Only MSP child accounts can set this. Settable for all types of rules.
      - example: `false`
    - `check_session` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.check_session`; object, optional, nullable) — Configure session check behavior. Settable only for `l4` and `http` rules with the action set to `allow`.
      - `duration` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.check_session.duration`; string, optional) — Sets the required session freshness threshold. The API returns a normalized version of this value.
        - example: `"300s"`
      - `enforce` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.check_session.enforce`; boolean, optional) — Enable session enforcement.
        - example: `true`
    - `delete_headers` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.delete_headers`; array of string, optional, nullable) — Remove headers from allowed requests by name. A maximum of 20 header operations (add + set + delete) is allowed per policy. Each header name may not exceed 256 bytes. Settable only for `http` rules with the action set to `allow`.
      - example: `["X-Old-Header","X-Remove-Me"]`
    - `dns_resolvers` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers`; object, optional, nullable) — Configure custom resolvers to route queries that match the resolver policy. Unused with 'resolve_dns_through_cloudflare' or 'resolve_dns_internally' settings. DNS queries get routed to the address closest to their origin. Only valid when a rule's action set to 'resolve'. Settable only for `dns_resolver` rules.
      - `ipv4` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv4`; array of object, optional)
        - `ip` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv4.ip`; string, required) — Specify the IPv4 address of the upstream resolver.
          - example: `"2.2.2.2"`
        - `port` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv4.port`; integer, optional) — Specify a port number to use for the upstream resolver. Defaults to 53 if unspecified.
          - example: `5053`
        - `route_through_private_network` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv4.route_through_private_network`; boolean, optional) — Indicate whether to connect to this resolver over a private network. Must set when vnet_id set.
          - example: `true`
        - `vnet_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv4.vnet_id`; string, optional) — Specify an optional virtual network for this resolver. Uses default virtual network id if omitted.
          - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `ipv6` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv6`; array of object, optional)
        - `ip` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv6.ip`; string, required) — Specify the IPv6 address of the upstream resolver.
          - example: `"2001:DB8::"`
        - `port` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv6.port`; integer, optional) — Specify a port number to use for the upstream resolver. Defaults to 53 if unspecified.
          - example: `5053`
        - `route_through_private_network` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv6.route_through_private_network`; boolean, optional) — Indicate whether to connect to this resolver over a private network. Must set when vnet_id set.
          - example: `true`
        - `vnet_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.dns_resolvers.ipv6.vnet_id`; string, optional) — Specify an optional virtual network for this resolver. Uses default virtual network id if omitted.
          - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `egress` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.egress`; object, optional, nullable) — Configure how Gateway Proxy traffic egresses. You can enable this setting for rules with Egress actions and filters, or omit it to indicate local egress via WARP IPs. Settable only for `egress` rules.
      - `ipv4` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.egress.ipv4`; string, optional) — Specify the IPv4 address to use for egress.
        - example: `"192.0.2.2"`
      - `ipv4_fallback` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.egress.ipv4_fallback`; string, optional) — Specify the fallback IPv4 address to use for egress when the primary IPv4 fails. Set '0.0.0.0' to indicate local egress via WARP IPs.
        - example: `"192.0.2.3"`
      - `ipv6` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.egress.ipv6`; string, optional) — Specify the IPv6 range to use for egress.
        - example: `"2001:DB8::/64"`
    - `forensic_copy` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.forensic_copy`; object, optional, nullable) — Configure whether a copy of the HTTP request will be sent to storage when the rule matches.
      - `enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.forensic_copy.enabled`; boolean, optional) — Enable sending the copy to storage.
    - `forward` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.forward`; object, optional, nullable) — Forward matching HTTP requests to a Worker. Required for `http` rules with the action set to `forward`.
      - `worker_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.forward.worker_id`; string, required) — Specify the public Worker ID of the target Worker.
        - pattern: `^[0-9a-f]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
    - `ignore_cname_category_matches` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.ignore_cname_category_matches`; boolean, optional) — Ignore category matches at CNAME domains in a response. When off, evaluate categories in this rule against all CNAME domain categories in the response. Settable only for `dns` and `dns_resolver` rules.
      - example: `true`
    - `insecure_disable_dnssec_validation` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.insecure_disable_dnssec_validation`; boolean, optional) — Specify whether to disable DNSSEC validation (for Allow actions) [INSECURE]. Settable only for `dns` rules.
      - example: `false`
    - `ip_categories` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.ip_categories`; boolean, optional) — Enable IPs in DNS resolver category blocks. The system blocks only domain name categories unless you enable this setting. Settable only for `dns` and `dns_resolver` rules.
      - example: `true`
    - `ip_indicator_feeds` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.ip_indicator_feeds`; boolean, optional) — Indicates whether to include IPs in DNS resolver indicator feed blocks. Default, indicator feeds block only domain names. Settable only for `dns` and `dns_resolver` rules.
      - example: `true`
    - `l4override` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.l4override`; object, optional, nullable) — Send matching traffic to the supplied destination IP address and port. Settable only for `l4` rules with the action set to `l4_override`.
      - `ip` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.l4override.ip`; string, optional) — Defines the IPv4 or IPv6 address.
        - example: `"1.1.1.1"`
      - `port` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.l4override.port`; integer, optional) — Defines a port number to use for TCP/UDP overrides.
    - `notification_settings` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.notification_settings`; object, optional, nullable) — Configure a notification to display on the user's device when this rule matched. Settable for all types of rules with the action set to `block`.
      - `enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.notification_settings.enabled`; boolean, optional) — Enable notification.
      - `include_context` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.notification_settings.include_context`; boolean, optional) — Indicates whether to pass the context information as query parameters.
      - `msg` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.notification_settings.msg`; string, optional) — Customize the message shown in the notification.
      - `support_url` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.notification_settings.support_url`; string, optional) — Defines an optional URL to direct users to additional information. If unset, the notification opens a block page.
    - `override_host` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.override_host`; string, optional) — Defines a hostname for override, for the matching DNS queries. Settable only for `dns` rules with the action set to `override`.
      - example: `"example.com"`
    - `override_ips` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.override_ips`; array of string, optional, nullable) — Defines a an IP or set of IPs for overriding matched DNS queries. Settable only for `dns` rules with the action set to `override`.
      - example: `["1.1.1.1","2.2.2.2"]`
    - `payload_log` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.payload_log`; object, optional, nullable) — Configure DLP payload logging. Settable only for `http` rules.
      - `enabled` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.payload_log.enabled`; boolean, optional) — Enable DLP payload logging for this rule.
        - example: `true`
    - `quarantine` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.quarantine`; object, optional, nullable) — Configure settings that apply to quarantine rules. Settable only for `http` rules.
      - `file_types` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.quarantine.file_types`; array of string, optional) — Specify the types of files to sandbox.
        - one of `"exe"`, `"pdf"`, `"doc"`, `"docm"`, `"docx"`, `"rtf"`, `"ppt"`, `"pptx"`, `"xls"`, `"xlsm"`, `"xlsx"`, `"zip"`, `"rar"`
    - `redirect` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.redirect`; object, optional, nullable) — Apply settings to redirect rules. Settable only for `http` rules with the action set to `redirect`.
      - `target_uri` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.redirect.target_uri`; string, required) — Specify the URI to which the user is redirected.
        - format: `uri`
      - `include_context` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.redirect.include_context`; boolean, optional) — Specify whether to pass the context information as query parameters.
      - `preserve_path_and_query` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.redirect.preserve_path_and_query`; boolean, optional) — Specify whether to append the path and query parameters from the original request to target_uri.
    - `resolve_dns_internally` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.resolve_dns_internally`; object, optional, nullable) — Configure to forward the query to the internal DNS service, passing the specified 'view_id' as input. Not used when 'dns_resolvers' is specified or 'resolve_dns_through_cloudflare' is set. Only valid when a rule's action set to 'resolve'. Settable only for `dns_resolver` rules.
      - `fallback` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.resolve_dns_internally.fallback`; string, optional) — Specify the fallback behavior to apply when the internal DNS response code differs from 'NOERROR' or when the response data contains only CNAME records for 'A' or 'AAAA' queries.
        - one of `"none"`, `"public_dns"`
      - `view_id` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.resolve_dns_internally.view_id`; string, optional) — Specify the internal DNS view identifier to pass to the internal DNS service.
    - `resolve_dns_through_cloudflare` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.resolve_dns_through_cloudflare`; boolean, optional, nullable) — Enable to send queries that match the policy to Cloudflare's default 1.1.1.1 DNS resolver. Cannot set when 'dns_resolvers' specified or 'resolve_dns_internally' is set. Only valid when a rule's action set to 'resolve'. Settable only for `dns_resolver` rules.
      - example: `true`
    - `set_headers` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.set_headers`; map of array\<string\>, optional, nullable) — Replace existing headers on allowed requests with the specified key-value pairs. If a header does not exist, it is added. Header values may contain `@{selector.name}` variable references that are interpolated at the edge. Use `@@{` to escape a literal `@{`. A maximum of 20 header operations (add + set + delete) is allowed per policy. Each header name may not exceed 256 bytes and each header value may not exceed 4 KB. Settable only for `http` rules with the action set to `allow`.
      - example: `{"X-User-Identity":["user=@{identity.name}"]}`
    - `untrusted_cert` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.untrusted_cert`; object, optional, nullable) — Configure behavior when an upstream certificate is invalid or an SSL error occurs. Settable only for `http` rules with the action set to `allow`.
      - `action` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.rule_settings.untrusted_cert.action`; string, optional) — Defines the action performed when an untrusted certificate seen. The default action an error with HTTP code 526.
        - one of `"pass_through"`, `"block"`, `"error"` · example: `"error"`
  - `schedule` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule`; object, optional, nullable) — Defines the schedule for activating DNS policies. Settable only for `dns` and `dns_resolver` rules.
    - `fri` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule.fri`; string, optional) — Specify the time intervals when the rule is active on Fridays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Fridays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
      - example: `"08:00-12:30,13:30-17:00"`
    - `mon` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule.mon`; string, optional) — Specify the time intervals when the rule is active on Mondays, in the increasing order from 00:00-24:00(capped at maximum of 6 time splits). If this parameter omitted, the rule is deactivated on Mondays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
      - example: `"08:00-12:30,13:30-17:00"`
    - `sat` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule.sat`; string, optional) — Specify the time intervals when the rule is active on Saturdays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Saturdays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
      - example: `"08:00-12:30,13:30-17:00"`
    - `sun` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule.sun`; string, optional) — Specify the time intervals when the rule is active on Sundays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Sundays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
      - example: `"08:00-12:30,13:30-17:00"`
    - `thu` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule.thu`; string, optional) — Specify the time intervals when the rule is active on Thursdays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Thursdays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
      - example: `"08:00-12:30,13:30-17:00"`
    - `time_zone` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule.time_zone`; string, optional) — Specify the time zone for rule evaluation. When a [valid time zone city name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List) is provided, Gateway always uses the current time for that time zone. When this parameter is omitted, Gateway uses the time zone determined from the user's IP address. Colo time zone is used when the user's IP address does not resolve to a location.
      - default: `""` · example: `"America/New York"`
    - `tue` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule.tue`; string, optional) — Specify the time intervals when the rule is active on Tuesdays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Tuesdays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
      - example: `"08:00-12:30,13:30-17:00"`
    - `wed` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.schedule.wed`; string, optional) — Specify the time intervals when the rule is active on Wednesdays, in the increasing order from 00:00-24:00. If this parameter omitted, the rule is deactivated on Wednesdays. API returns a formatted version of this string, which may cause Terraform drift if a unformatted value is used.
      - example: `"08:00-12:30,13:30-17:00"`
  - `sharable` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.sharable`; boolean, optional) — Indicate that this rule is sharable via the Orgs API.
  - `source_account` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.source_account`; string, optional) — Provide the account tag of the account that created the rule.
  - `updated_at` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `version` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.version`; integer, optional) — Indicate the version number of the rule(read-only).
    - example: `1`
  - `warning_status` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.200.result.warning_status`; string, optional, nullable) — Indicate a warning for a misconfigured rule, if any.

### 4XX

Update a Zero Trust Gateway rule response failure.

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

- `errors` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-rules-update-zero-trust-gateway-rule.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/rules/methods/update/index.md
