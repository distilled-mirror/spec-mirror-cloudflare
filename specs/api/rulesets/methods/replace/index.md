---
title: "Update an account or zone ruleset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an account or zone ruleset

Path: API Reference › Rulesets

`PUT /{account_or_zone}/{account_or_zone_id}/rulesets/{ruleset_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/rulesets/{ruleset_id}`

Updates an account or zone ruleset, creating a new version.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`updateAccountRuleset.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `ruleset_id` (`updateAccountRuleset.path.ruleset_id`; string, required) — The unique ID of the ruleset.
  - pattern: `^[0-9a-f]{32}$` · example: `"2f2feab2026849078ba485f918791bdc"`
- `account_or_zone_id` (`updateAccountRuleset.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[0-9a-f]{32}$` · example: `"abf9b32d38c5f572afde3336ec0ce302"`

## Query parameters

- `dry_run` (`updateAccountRuleset.query.dry_run`; boolean, optional) — Validates the request without persisting changes when set to `true`. Responses that normally return 200 return `result: null`; endpoints that normally return 204 continue to return 204.
  - default: `false`

## Request body

_Required._

- `description` (`updateAccountRuleset.description`; string, optional) — An informative description of the ruleset.
  - default: `""` · example: `"A description for my ruleset."`
- `name` (`updateAccountRuleset.name`; string, optional) — The human-readable name of the ruleset.
  - minLength: `1` · example: `"My ruleset"`
- `kind` (`updateAccountRuleset.kind`; string, optional) — The kind of the ruleset.
  - one of `"managed"`, `"custom"`, `"root"`, `"zone"` · example: `"root"`
- `phase` (`updateAccountRuleset.phase`; string, optional) — The phase of the ruleset.
  - one of `"ddos_l4"`, `"ddos_l7"`, `"http_config_settings"`, `"http_custom_errors"`, `"http_log_custom_fields"`, `"http_ratelimit"`, `"http_request_cache_settings"`, `"http_request_dynamic_redirect"`, `"http_request_firewall_custom"`, `"http_request_firewall_managed"`, `"http_request_late_transform"`, `"http_request_origin"`, `"http_request_redirect"`, `"http_request_sanitize"`, `"http_request_sbfm"`, `"http_request_transform"`, `"http_response_cache_settings"`, `"http_response_compression"`, `"http_response_firewall_custom"`, `"http_response_firewall_managed"`, `"http_response_headers_transform"`, `"magic_transit"`, `"magic_transit_ids_managed"`, `"magic_transit_managed"`, `"magic_transit_ratelimit"` · example: `"http_request_firewall_custom"`
- `rules` (`updateAccountRuleset.rules`; rulesets\_RequestRules (array), optional) — The list of rules in the ruleset.
  - default: `[]`
  - every option has:
    - `last_updated` (`<option>.last_updated`; string, required) — The timestamp of when the rule was last modified.
      - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`
    - `version` (`<option>.version`; string, required) — The version of the rule.
      - pattern: `^[0-9]+$` · example: `"1"`
    - `categories` (`<option>.categories`; array of string, optional) — The categories of the rule.
      - minLength: `1`
    - `enabled` (`<option>.enabled`; boolean, optional) — Whether the rule should be executed.
      - default: `true` · example: `true`
    - `exposed_credential_check` (`<option>.exposed_credential_check`; object, optional) — Configuration for exposed credential checking.
      - `password_expression` (`<option>.exposed_credential_check.password_expression`; string, required) — An expression that selects the password used in the credentials check.
        - minLength: `1` · example: `"url_decode(http.request.body.form[\\\"password\\\"][0])"`
      - `username_expression` (`<option>.exposed_credential_check.username_expression`; string, required) — An expression that selects the user ID used in the credentials check.
        - minLength: `1` · example: `"url_decode(http.request.body.form[\\\"username\\\"][0])"`
    - `expression` (`<option>.expression`; string, optional) — The expression defining which traffic will match the rule.
      - minLength: `1` · example: `"ip.src eq 1.1.1.1"`
    - `id` (`<option>.id`; string, optional) — The unique ID of the rule.
      - pattern: `^[0-9a-f]{32}$` · example: `"3a03d665bac047339bb530ecb439a90d"`
    - `logging` (`<option>.logging`; object, optional) — An object configuring the rule's logging behavior.
      - `enabled` (`<option>.logging.enabled`; boolean, required) — Whether to generate a log when the rule matches.
        - example: `true`
    - `ratelimit` (`<option>.ratelimit`; object, optional) — An object configuring the rule's rate limit behavior.
      - `characteristics` (`<option>.ratelimit.characteristics`; array of string, required) — Characteristics of the request on which the rate limit counter will be incremented.
        - minLength: `1`
      - `period` (`<option>.ratelimit.period`; integer, required) — Period in seconds over which the counter is being incremented.
        - minimum: `0` · example: `60`
      - `counting_expression` (`<option>.ratelimit.counting_expression`; string, optional) — An expression that defines when the rate limit counter should be incremented. It defaults to the same as the rule's expression.
        - minLength: `1` · example: `"http.request.body.raw eq \"abcd\""`
      - `mitigation_timeout` (`<option>.ratelimit.mitigation_timeout`; integer, optional) — Period of time in seconds after which the action will be disabled following its first execution.
        - example: `600`
      - `requests_per_period` (`<option>.ratelimit.requests_per_period`; integer, optional) — The threshold of requests per period after which the action will be executed for the first time.
        - minimum: `1` · example: `1000`
      - `requests_to_origin` (`<option>.ratelimit.requests_to_origin`; boolean, optional) — Whether counting is only performed when an origin is reached.
        - default: `false` · example: `true`
      - `score_per_period` (`<option>.ratelimit.score_per_period`; integer, optional) — The score threshold per period for which the action will be executed the first time.
        - example: `400`
      - `score_response_header_name` (`<option>.ratelimit.score_response_header_name`; string, optional) — A response header name provided by the origin, which contains the score to increment rate limit counter with.
        - minLength: `1` · example: `"my-score"`
    - `ref` (`<option>.ref`; string, optional) — The reference of the rule (the rule's ID by default).
      - minLength: `1` · example: `"my_ref"`
  - one of the following, each adding:
    - `rulesets_BlockRule` (`block`)
      - `action` (`rulesets_BlockRule.action`; string, optional)
        - one of `"block"`
      - `action_parameters` (`rulesets_BlockRule.action_parameters`; object, optional)
        - `response` (`rulesets_BlockRule.action_parameters.response`; object, optional) — The response to show when the block is applied.
          - `content` (`rulesets_BlockRule.action_parameters.response.content`; string, required) — The content to return.
            - minLength: `1` · example: `"{\n  \"success\": false,\n  \"error\": \"you have been blocked\"\n}"`
          - `content_type` (`rulesets_BlockRule.action_parameters.response.content_type`; string, required) — The type of the content to return.
            - minLength: `1` · example: `"application/json"`
          - `status_code` (`rulesets_BlockRule.action_parameters.response.status_code`; integer, required) — The status code to return.
            - maximum: `499` · minimum: `400`
          - `headers` (`rulesets_BlockRule.action_parameters.response.headers`; array of rulesets\_ResponseHeader, optional) — Response headers to add in order. Standard response header restrictions apply. Content-Type, Cache-Control, Expires, Referrer-Policy, X-Frame-Options, Content-Encoding, and Retry-After are reserved. Set Content-Type using the content_type field.
            - `name` (`rulesets_BlockRule.action_parameters.response.headers.name`; string, required) — The name of the response header.
              - maxLength: `128` · minLength: `1` · example: `"X-Error-Id"`
            - `expression` (`rulesets_BlockRule.action_parameters.response.headers.expression`; string, optional) — An expression that returns a string to use as the response header value.
              - minLength: `1`
            - `value` (`rulesets_BlockRule.action_parameters.response.headers.value`; string, optional) — The literal value of the response header.
              - maxLength: `4096` · minLength: `1` · example: `"request-blocked"`
            - and one of the following: `object`, `object`
      - `description` (`rulesets_BlockRule.description`; string, optional)
        - example: `"Block the request."`
    - `rulesets_ChallengeRule` (`challenge`)
      - `action` (`rulesets_ChallengeRule.action`; string, optional)
        - one of `"challenge"`
      - `action_parameters` (`rulesets_ChallengeRule.action_parameters`; object, optional) — The parameters configuring the rule's action.
        - default: `{}`
      - `description` (`rulesets_ChallengeRule.description`; string, optional)
        - example: `"Issue an Interactive Challenge if the visitor has not solved an Interactive Challenge prior to the request."`
    - `rulesets_CompressResponseRule` (`compress_response`)
      - `action` (`rulesets_CompressResponseRule.action`; string, optional)
        - one of `"compress_response"`
      - `action_parameters` (`rulesets_CompressResponseRule.action_parameters`; object, optional)
        - `algorithms` (`rulesets_CompressResponseRule.action_parameters.algorithms`; array of object, required) — Custom order for compression algorithms.
          - `name` (`rulesets_CompressResponseRule.action_parameters.algorithms.name`; string, optional) — Name of the compression algorithm to enable.
            - one of `"none"`, `"auto"`, `"default"`, `"gzip"`, `"brotli"`, `"zstd"` · example: `"none"`
      - `description` (`rulesets_CompressResponseRule.description`; string, optional)
        - example: `"Modify the compression algorithm used in the response."`
    - `rulesets_DDoSDynamicRule` (`ddos_dynamic`)
      - `action` (`rulesets_DDoSDynamicRule.action`; string, optional)
        - one of `"ddos_dynamic"`
      - `action_parameters` (`rulesets_DDoSDynamicRule.action_parameters`; object, optional) — The parameters configuring the rule's action.
        - default: `{}`
      - `description` (`rulesets_DDoSDynamicRule.description`; string, optional)
        - example: `"Perform a specific action according to a set of internal guidelines defined by Cloudflare."`
    - `rulesets_ExecuteRule` (`execute`)
      - `action` (`rulesets_ExecuteRule.action`; string, optional)
        - one of `"execute"`
      - `action_parameters` (`rulesets_ExecuteRule.action_parameters`; object, optional)
        - `id` (`rulesets_ExecuteRule.action_parameters.id`; string, required) — The ID of the ruleset to execute.
          - pattern: `^[0-9a-f]{32}$` · example: `"4814384a9e5d4991b9815dcfc25d2f1f"`
        - `matched_data` (`rulesets_ExecuteRule.action_parameters.matched_data`; object, optional) — The configuration to use for matched data logging.
          - `public_key` (`rulesets_ExecuteRule.action_parameters.matched_data.public_key`; string, required) — The public key to encrypt matched data logs with.
            - minLength: `1` · example: `"iGqBmyIUxuWt1rvxoAharN9FUXneUBxA/Y19PyyrEG0="`
        - `overrides` (`rulesets_ExecuteRule.action_parameters.overrides`; object, optional) — A set of overrides to apply to the target ruleset.
          - `action` (`rulesets_ExecuteRule.action_parameters.overrides.action`; string, optional) — An action to override all rules with. This option has lower precedence than rule and category overrides.
            - pattern: `^[a-z_]+$` · example: `"log"`
          - `categories` (`rulesets_ExecuteRule.action_parameters.overrides.categories`; array of object, optional) — A list of category-level overrides. This option has the second-highest precedence after rule-level overrides.
            - `category` (`rulesets_ExecuteRule.action_parameters.overrides.categories.category`; string, required) — The name of the category to override.
              - minLength: `1` · example: `"directory-traversal"`
            - `action` (`rulesets_ExecuteRule.action_parameters.overrides.categories.action`; string, optional) — The action to override rules in the category with.
              - pattern: `^[a-z_]+$` · example: `"log"`
            - `enabled` (`rulesets_ExecuteRule.action_parameters.overrides.categories.enabled`; boolean, optional) — Whether to enable execution of rules in the category.
              - example: `true`
            - `sensitivity_level` (`rulesets_ExecuteRule.action_parameters.overrides.categories.sensitivity_level`; string, optional) — The sensitivity level to use for rules in the category. This option is only applicable for DDoS phases.
              - one of `"default"`, `"medium"`, `"low"`, `"eoff"` · example: `"default"`
          - `enabled` (`rulesets_ExecuteRule.action_parameters.overrides.enabled`; boolean, optional) — Whether to enable execution of all rules. This option has lower precedence than rule and category overrides.
            - example: `true`
          - `rules` (`rulesets_ExecuteRule.action_parameters.overrides.rules`; array of object, optional) — A list of rule-level overrides. This option has the highest precedence.
            - `id` (`rulesets_ExecuteRule.action_parameters.overrides.rules.id`; string, required) — The ID of the rule to override.
              - pattern: `^[0-9a-f]{32}$` · example: `"8ac8bc2a661e475d940980f9317f28e1"`
            - `action` (`rulesets_ExecuteRule.action_parameters.overrides.rules.action`; string, optional) — The action to override the rule with.
              - pattern: `^[a-z_]+$` · example: `"log"`
            - `enabled` (`rulesets_ExecuteRule.action_parameters.overrides.rules.enabled`; boolean, optional) — Whether to enable execution of the rule.
              - example: `true`
            - `score_threshold` (`rulesets_ExecuteRule.action_parameters.overrides.rules.score_threshold`; integer, optional) — The score threshold to use for the rule.
            - `sensitivity_level` (`rulesets_ExecuteRule.action_parameters.overrides.rules.sensitivity_level`; string, optional) — The sensitivity level to use for the rule. This option is only applicable for DDoS phases.
              - one of `"default"`, `"medium"`, `"low"`, `"eoff"` · example: `"default"`
          - `sensitivity_level` (`rulesets_ExecuteRule.action_parameters.overrides.sensitivity_level`; string, optional) — A sensitivity level to set for all rules. This option has lower precedence than rule and category overrides and is only applicable for DDoS phases.
            - one of `"default"`, `"medium"`, `"low"`, `"eoff"` · example: `"default"`
      - `description` (`rulesets_ExecuteRule.description`; string, optional)
        - example: `"Execute another ruleset."`
    - `rulesets_ForceConnectionCloseRule` (`force_connection_close`)
      - `action` (`rulesets_ForceConnectionCloseRule.action`; string, optional)
        - one of `"force_connection_close"`
      - `action_parameters` (`rulesets_ForceConnectionCloseRule.action_parameters`; object, optional) — The parameters configuring the rule's action.
        - default: `{}`
      - `description` (`rulesets_ForceConnectionCloseRule.description`; string, optional)
        - example: `"Close ongoing HTTP connections. This action does not block a request, but it forces the client to reconnect. For HTTP/2 and HTTP/3 connections, the connection will be closed even if it breaks other requests running on the same connection."`
    - `rulesets_JsChallengeRule` (`js_challenge`)
      - `action` (`rulesets_JsChallengeRule.action`; string, optional)
        - one of `"js_challenge"`
      - `action_parameters` (`rulesets_JsChallengeRule.action_parameters`; object, optional) — The parameters configuring the rule's action.
        - default: `{}`
      - `description` (`rulesets_JsChallengeRule.description`; string, optional)
        - example: `"Issue a non-interactive JavaScript Challenge if the visitor has not solved an Interactive Challenge, Managed Challenge, or JavaScript Challenge prior to the request."`
    - `rulesets_LogRule` (`log`)
      - `action` (`rulesets_LogRule.action`; string, optional)
        - one of `"log"`
      - `action_parameters` (`rulesets_LogRule.action_parameters`; object, optional) — The parameters configuring the rule's action.
        - default: `{}`
      - `description` (`rulesets_LogRule.description`; string, optional)
        - example: `"Log the request."`
    - `rulesets_LogCustomFieldRule` (`log_custom_field`)
      - `action` (`rulesets_LogCustomFieldRule.action`; string, optional)
        - one of `"log_custom_field"`
      - `action_parameters` (`rulesets_LogCustomFieldRule.action_parameters`; object, optional)
        - `cookie_fields` (`rulesets_LogCustomFieldRule.action_parameters.cookie_fields`; array of object, optional) — The cookie fields to log.
          - `name` (`rulesets_LogCustomFieldRule.action_parameters.cookie_fields.name`; string, required) — The name of the cookie.
            - minLength: `1` · example: `"myCookie"`
        - `raw_response_fields` (`rulesets_LogCustomFieldRule.action_parameters.raw_response_fields`; array of object, optional) — The raw response fields to log.
          - `name` (`rulesets_LogCustomFieldRule.action_parameters.raw_response_fields.name`; string, required) — The name of the response header.
            - minLength: `1` · example: `"my-response-header"`
          - `preserve_duplicates` (`rulesets_LogCustomFieldRule.action_parameters.raw_response_fields.preserve_duplicates`; boolean, optional) — Whether to log duplicate values of the same header.
            - default: `false` · example: `true`
        - `request_fields` (`rulesets_LogCustomFieldRule.action_parameters.request_fields`; array of object, optional) — The raw request fields to log.
          - `name` (`rulesets_LogCustomFieldRule.action_parameters.request_fields.name`; string, required) — The name of the header.
            - minLength: `1` · example: `"my-request-header"`
        - `response_fields` (`rulesets_LogCustomFieldRule.action_parameters.response_fields`; array of object, optional) — The transformed response fields to log.
          - `name` (`rulesets_LogCustomFieldRule.action_parameters.response_fields.name`; string, required) — The name of the response header.
            - minLength: `1` · example: `"my-response-header"`
          - `preserve_duplicates` (`rulesets_LogCustomFieldRule.action_parameters.response_fields.preserve_duplicates`; boolean, optional) — Whether to log duplicate values of the same header.
            - default: `false` · example: `true`
        - `transformed_request_fields` (`rulesets_LogCustomFieldRule.action_parameters.transformed_request_fields`; array of object, optional) — The transformed request fields to log.
          - `name` (`rulesets_LogCustomFieldRule.action_parameters.transformed_request_fields.name`; string, required) — The name of the header.
            - minLength: `1` · example: `"my-request-header"`
      - `description` (`rulesets_LogCustomFieldRule.description`; string, optional)
        - example: `"Log additional custom fields."`
    - `rulesets_ManagedChallengeRule` (`managed_challenge`)
      - `action` (`rulesets_ManagedChallengeRule.action`; string, optional)
        - one of `"managed_challenge"`
      - `action_parameters` (`rulesets_ManagedChallengeRule.action_parameters`; object, optional) — The parameters configuring the rule's action.
        - default: `{}`
      - `description` (`rulesets_ManagedChallengeRule.description`; string, optional)
        - example: `"Issue a Managed Challenge if the visitor has not solved a Managed Challenge or Interactive Challenge prior to the request."`
    - `rulesets_RedirectRule` (`redirect`)
      - `action` (`rulesets_RedirectRule.action`; string, optional)
        - one of `"redirect"`
      - `action_parameters` (`rulesets_RedirectRule.action_parameters`; object, optional)
        - `from_list` (`rulesets_RedirectRule.action_parameters.from_list`; object, optional) — A redirect based on a bulk list lookup.
          - `key` (`rulesets_RedirectRule.action_parameters.from_list.key`; string, required) — An expression that evaluates to the list lookup key.
            - minLength: `1` · example: `"http.request.full_uri"`
          - `name` (`rulesets_RedirectRule.action_parameters.from_list.name`; string, required) — The name of the list to match against.
            - pattern: `^[a-zA-Z0-9_]+$` · example: `"my_list"`
        - `from_value` (`rulesets_RedirectRule.action_parameters.from_value`; object, optional) — A redirect based on the request properties.
          - `target_url` (`rulesets_RedirectRule.action_parameters.from_value.target_url`; object, required) — A URL to redirect the request to.
            - `expression` (`rulesets_RedirectRule.action_parameters.from_value.target_url.expression`; string, optional) — An expression that evaluates to a URL to redirect the request to.
              - minLength: `1` · example: `"concat(\"https://example.com\", http.request.uri.path)"`
            - `value` (`rulesets_RedirectRule.action_parameters.from_value.target_url.value`; string, optional) — A URL to redirect the request to.
              - minLength: `1` · example: `"https://example.com"`
          - `preserve_query_string` (`rulesets_RedirectRule.action_parameters.from_value.preserve_query_string`; boolean, optional) — Whether to keep the query string of the original request.
            - default: `false` · example: `true`
          - `status_code` (`rulesets_RedirectRule.action_parameters.from_value.status_code`; integer, optional) — The status code to use for the redirect.
            - one of `301`, `302`, `303`, `307`, `308` · example: `302`
      - `description` (`rulesets_RedirectRule.description`; string, optional)
        - example: `"Redirect the request."`
    - `rulesets_RewriteRule` (`rewrite`)
      - `action` (`rulesets_RewriteRule.action`; string, optional)
        - one of `"rewrite"`
      - `action_parameters` (`rulesets_RewriteRule.action_parameters`; object, optional)
        - `headers` (`rulesets_RewriteRule.action_parameters.headers`; map of one of, optional) — A map of headers to rewrite.
          - example: `{"client-http-version":{"expression":"http.request.version","operation":"set"}}`
        - `uri` (`rulesets_RewriteRule.action_parameters.uri`; rulesets\_RewriteUri, optional)
          - `origin` (`rulesets_RewriteRule.action_parameters.uri.origin`; boolean, optional) — Whether to propagate the rewritten URI to origin.
            - example: `false`
          - and any of the following:
            - `URI Path`
              - `path` (`rulesets_RewriteRule.action_parameters.uri.1.path`; object, required) — A URI path rewrite.
                - `expression` (`rulesets_RewriteRule.action_parameters.uri.1.path.expression`; string, optional) — An expression that evaluates to a value to rewrite the URI path to.
                  - minLength: `1` · example: `"regex_replace(http.request.uri.path, \"/foo$\", \"/bar\")"`
                - `value` (`rulesets_RewriteRule.action_parameters.uri.1.path.value`; string, optional) — A value to rewrite the URI path to.
                  - minLength: `1` · example: `"/foo"`
            - `URI Query`
              - `query` (`rulesets_RewriteRule.action_parameters.uri.2.query`; object, required) — A URI query rewrite.
                - `expression` (`rulesets_RewriteRule.action_parameters.uri.2.query.expression`; string, optional) — An expression that evaluates to a value to rewrite the URI query to.
                  - minLength: `1` · example: `"regex_replace(http.request.uri.query, \"foo=bar\", \"\")"`
                - `value` (`rulesets_RewriteRule.action_parameters.uri.2.query.value`; string, optional) — A value to rewrite the URI query to.
                  - example: `"foo=bar"`
      - `description` (`rulesets_RewriteRule.description`; string, optional)
        - example: `"Rewrite properties of the request or response."`
    - `rulesets_RouteRule` (`route`)
      - `action` (`rulesets_RouteRule.action`; string, optional)
        - one of `"route"`
      - `action_parameters` (`rulesets_RouteRule.action_parameters`; object, optional)
        - `host_header` (`rulesets_RouteRule.action_parameters.host_header`; string, optional) — A value to rewrite the HTTP host header to.
          - minLength: `1` · example: `"static.example.com"`
        - `origin` (`rulesets_RouteRule.action_parameters.origin`; object, optional) — An origin to route to.
          - `host` (`rulesets_RouteRule.action_parameters.origin.host`; string, optional) — A resolved host to route to.
            - minLength: `1` · example: `"static.example.com"`
          - `port` (`rulesets_RouteRule.action_parameters.origin.port`; integer, optional) — A destination port to route to.
            - maximum: `65535` · minimum: `1` · example: `80`
        - `sni` (`rulesets_RouteRule.action_parameters.sni`; object, optional) — A Server Name Indication (SNI) override.
          - `value` (`rulesets_RouteRule.action_parameters.sni.value`; string, required) — A value to override the SNI to.
            - minLength: `1` · example: `"static.example.com"`
      - `description` (`rulesets_RouteRule.description`; string, optional)
        - example: `"Select an origin server to route the request to."`
    - `rulesets_ScoreRule` (`score`)
      - `action` (`rulesets_ScoreRule.action`; string, optional)
        - one of `"score"`
      - `action_parameters` (`rulesets_ScoreRule.action_parameters`; object, optional)
        - `increment` (`rulesets_ScoreRule.action_parameters.increment`; integer, required) — A delta to change the score by, which can be either positive or negative.
          - example: `3`
      - `description` (`rulesets_ScoreRule.description`; string, optional)
        - example: `"Increment the cumulative score."`
    - `rulesets_ServeErrorRule` (`serve_error`)
      - `action` (`rulesets_ServeErrorRule.action`; string, optional)
        - one of `"serve_error"`
      - `action_parameters` (`rulesets_ServeErrorRule.action_parameters`; one of, optional)
        - `content_type` (`rulesets_ServeErrorRule.action_parameters.content_type`; string, required) — The content type header to set with the error response.
          - one of `"application/json"`, `"text/html"`, `"text/plain"`, `"text/xml"` · example: `"application/json"`
        - `headers` (`rulesets_ServeErrorRule.action_parameters.headers`; array of rulesets\_ResponseHeader, optional) — Response headers to add in order. Standard response header restrictions apply. Content-Type, Cache-Control, Expires, Referrer-Policy, X-Frame-Options, and Content-Encoding are reserved. Set Content-Type using the content_type field.
          - `name` (`rulesets_ServeErrorRule.action_parameters.headers.name`; string, required) — The name of the response header.
            - maxLength: `128` · minLength: `1` · example: `"X-Error-Id"`
          - `expression` (`rulesets_ServeErrorRule.action_parameters.headers.expression`; string, optional) — An expression that returns a string to use as the response header value.
            - minLength: `1`
          - `value` (`rulesets_ServeErrorRule.action_parameters.headers.value`; string, optional) — The literal value of the response header.
            - maxLength: `4096` · minLength: `1` · example: `"request-blocked"`
          - and one of the following: `object`, `object`
        - `status_code` (`rulesets_ServeErrorRule.action_parameters.status_code`; integer, optional) — The status code to use for the error.
          - maximum: `999` · minimum: `400` · example: `500`
        - and one of the following:
          - `Action Parameters (Content)`
            - `content` (`rulesets_ServeErrorRule.action_parameters.1.content`; string, required) — The response content.
              - minLength: `1` · example: `"{\n  \"error\": \"1xxx error occurred\"\n}"`
          - `Action Parameters (Asset)`
            - `asset_name` (`rulesets_ServeErrorRule.action_parameters.2.asset_name`; string, required) — The name of a custom asset to serve as the error response.
              - minLength: `1` · example: `"500_errors"`
      - `description` (`rulesets_ServeErrorRule.description`; string, optional)
        - example: `"Customize the serving of errors."`
    - `rulesets_SetCacheControlRule` (`set_cache_control`)
      - `action` (`rulesets_SetCacheControlRule.action`; string, optional)
        - one of `"set_cache_control"`
      - `action_parameters` (`rulesets_SetCacheControlRule.action_parameters`; object, optional)
        - `immutable` (`rulesets_SetCacheControlRule.action_parameters.immutable`; rulesets\_SetCacheControlDirective, optional) — A cache-control directive configuration.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.immutable.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.immutable.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.immutable.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.immutable.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `max-age` (`rulesets_SetCacheControlRule.action_parameters.max-age`; rulesets\_SetCacheControlDirectiveWithValue, optional) — A cache-control directive configuration that accepts a duration value in seconds.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.max-age.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.max-age.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
              - `value` (`rulesets_SetCacheControlRule.action_parameters.max-age.1.value`; integer, required) — The duration value in seconds for the directive.
                - minimum: `0` · example: `3600`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.max-age.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.max-age.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `must-revalidate` (`rulesets_SetCacheControlRule.action_parameters.must-revalidate`; rulesets\_SetCacheControlDirective, optional) — A cache-control directive configuration.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.must-revalidate.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.must-revalidate.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.must-revalidate.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.must-revalidate.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `must-understand` (`rulesets_SetCacheControlRule.action_parameters.must-understand`; rulesets\_SetCacheControlDirective, optional) — A cache-control directive configuration.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.must-understand.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.must-understand.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.must-understand.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.must-understand.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `no-cache` (`rulesets_SetCacheControlRule.action_parameters.no-cache`; rulesets\_SetCacheControlDirectiveWithQualifiers, optional) — A cache-control directive configuration that accepts optional qualifiers (header names).
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.no-cache.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.no-cache.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
              - `qualifiers` (`rulesets_SetCacheControlRule.action_parameters.no-cache.1.qualifiers`; array of string, optional) — Optional list of header names to qualify the directive (e.g., for "private" or "no-cache" directives).
                - minLength: `1`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.no-cache.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.no-cache.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `no-store` (`rulesets_SetCacheControlRule.action_parameters.no-store`; rulesets\_SetCacheControlDirective, optional) — A cache-control directive configuration.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.no-store.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.no-store.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.no-store.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.no-store.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `no-transform` (`rulesets_SetCacheControlRule.action_parameters.no-transform`; rulesets\_SetCacheControlDirective, optional) — A cache-control directive configuration.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.no-transform.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.no-transform.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.no-transform.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.no-transform.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `private` (`rulesets_SetCacheControlRule.action_parameters.private`; rulesets\_SetCacheControlDirectiveWithQualifiers, optional) — A cache-control directive configuration that accepts optional qualifiers (header names).
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.private.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.private.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
              - `qualifiers` (`rulesets_SetCacheControlRule.action_parameters.private.1.qualifiers`; array of string, optional) — Optional list of header names to qualify the directive (e.g., for "private" or "no-cache" directives).
                - minLength: `1`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.private.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.private.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `proxy-revalidate` (`rulesets_SetCacheControlRule.action_parameters.proxy-revalidate`; rulesets\_SetCacheControlDirective, optional) — A cache-control directive configuration.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.proxy-revalidate.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.proxy-revalidate.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.proxy-revalidate.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.proxy-revalidate.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `public` (`rulesets_SetCacheControlRule.action_parameters.public`; rulesets\_SetCacheControlDirective, optional) — A cache-control directive configuration.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.public.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.public.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.public.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.public.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `s-maxage` (`rulesets_SetCacheControlRule.action_parameters.s-maxage`; rulesets\_SetCacheControlDirectiveWithValue, optional) — A cache-control directive configuration that accepts a duration value in seconds.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.s-maxage.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.s-maxage.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
              - `value` (`rulesets_SetCacheControlRule.action_parameters.s-maxage.1.value`; integer, required) — The duration value in seconds for the directive.
                - minimum: `0` · example: `3600`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.s-maxage.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.s-maxage.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `stale-if-error` (`rulesets_SetCacheControlRule.action_parameters.stale-if-error`; rulesets\_SetCacheControlDirectiveWithValue, optional) — A cache-control directive configuration that accepts a duration value in seconds.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.stale-if-error.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.stale-if-error.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
              - `value` (`rulesets_SetCacheControlRule.action_parameters.stale-if-error.1.value`; integer, required) — The duration value in seconds for the directive.
                - minimum: `0` · example: `3600`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.stale-if-error.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.stale-if-error.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
        - `stale-while-revalidate` (`rulesets_SetCacheControlRule.action_parameters.stale-while-revalidate`; rulesets\_SetCacheControlDirectiveWithValue, optional) — A cache-control directive configuration that accepts a duration value in seconds.
          - every option has:
            - `cloudflare_only` (`<option>.cloudflare_only`; boolean, optional) — Whether the directive should only be applied to the Cloudflare CDN cache.
              - default: `false` · example: `false`
          - one of the following, each adding:
            - `Set Directive` (`rulesets_SetCacheControlRule.action_parameters.stale-while-revalidate.1`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.stale-while-revalidate.1.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"set"` · example: `"set"`
              - `value` (`rulesets_SetCacheControlRule.action_parameters.stale-while-revalidate.1.value`; integer, required) — The duration value in seconds for the directive.
                - minimum: `0` · example: `3600`
            - `Remove Directive` (`rulesets_SetCacheControlRule.action_parameters.stale-while-revalidate.2`)
              - `operation` (`rulesets_SetCacheControlRule.action_parameters.stale-while-revalidate.2.operation`; string, required) — The operation to perform on the cache-control directive.
                - one of `"remove"` · example: `"set"`
      - `description` (`rulesets_SetCacheControlRule.description`; string, optional)
        - example: `"Modify the cache-control header directives in an Origin response."`
    - `rulesets_SetCacheSettingsRule` (`set_cache_settings`)
      - `action` (`rulesets_SetCacheSettingsRule.action`; string, optional)
        - one of `"set_cache_settings"`
      - `action_parameters` (`rulesets_SetCacheSettingsRule.action_parameters`; object, optional)
        - `additional_cacheable_ports` (`rulesets_SetCacheSettingsRule.action_parameters.additional_cacheable_ports`; array of integer, optional) — A list of additional ports that caching should be enabled on.
          - maximum: `65535` · minimum: `1`
        - `browser_ttl` (`rulesets_SetCacheSettingsRule.action_parameters.browser_ttl`; object, optional) — How long client browsers should cache the response. Cloudflare cache purge will not purge content cached on client browsers, so high browser TTLs may lead to stale content.
          - `mode` (`rulesets_SetCacheSettingsRule.action_parameters.browser_ttl.mode`; string, required) — The browser TTL mode.
            - one of `"respect_origin"`, `"bypass_by_default"`, `"override_origin"`, `"bypass"` · example: `"override_origin"`
          - `default` (`rulesets_SetCacheSettingsRule.action_parameters.browser_ttl.default`; integer, optional) — The browser TTL (in seconds) if you choose the "override_origin" mode.
            - minimum: `0` · example: `60`
        - `cache` (`rulesets_SetCacheSettingsRule.action_parameters.cache`; boolean, optional) — Whether the request's response from the origin is eligible for caching. Caching itself will still depend on the cache control header and your other caching configurations.
          - example: `true`
        - `cache_key` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key`; object, optional) — Which components of the request are included in or excluded from the cache key Cloudflare uses to store the response in cache.
          - `cache_by_device_type` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.cache_by_device_type`; boolean, optional) — Whether to separate cached content based on the visitor's device type.
            - example: `true`
          - `cache_deception_armor` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.cache_deception_armor`; boolean, optional) — Whether to protect from web cache deception attacks, while allowing static assets to be cached.
            - example: `true`
          - `custom_key` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key`; object, optional) — Which components of the request are included or excluded from the cache key.
            - `cookie` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.cookie`; object, optional) — Which cookies to include in the cache key.
              - `check_presence` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.cookie.check_presence`; array of string, optional) — A list of cookies to check for the presence of. The presence of these cookies is included in the cache key.
                - minLength: `1`
              - `include` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.cookie.include`; array of string, optional) — A list of cookies to include in the cache key.
                - minLength: `1`
            - `header` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.header`; object, optional) — Which headers to include in the cache key.
              - `check_presence` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.header.check_presence`; array of string, optional) — A list of headers to check for the presence of. The presence of these headers is included in the cache key.
                - minLength: `1`
              - `contains` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.header.contains`; map of array\<string\>, optional) — A mapping of header names to a list of values. If a header is present in the request and contains any of the values provided, its value is included in the cache key.
                - example: `{"my-header":["my-header-value-1","my-header-value-2"]}`
              - `exclude_origin` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.header.exclude_origin`; boolean, optional) — Whether to exclude the origin header in the cache key.
                - example: `true`
              - `include` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.header.include`; array of string, optional) — A list of headers to include in the cache key.
                - minLength: `1`
            - `host` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.host`; object, optional) — How to use the host in the cache key.
              - `resolved` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.host.resolved`; boolean, optional) — Whether to use the resolved host in the cache key.
                - example: `true`
            - `query_string` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.query_string`; object, optional) — Which query string parameters to include in or exclude from the cache key.
              - `exclude` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.query_string.exclude`; object, optional) — Which query string parameters to exclude from the cache key.
                - `all` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.query_string.exclude.all`; boolean, optional) — Whether to exclude all query string parameters from the cache key.
                  - one of `true`
                - `list` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.query_string.exclude.list`; array of string, optional) — A list of query string parameters to exclude from the cache key.
                  - minLength: `1`
              - `include` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.query_string.include`; object, optional) — Which query string parameters to include in the cache key.
                - `all` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.query_string.include.all`; boolean, optional) — Whether to include all query string parameters in the cache key.
                  - one of `true`
                - `list` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.query_string.include.list`; array of string, optional) — A list of query string parameters to include in the cache key.
                  - minLength: `1`
            - `user` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.user`; object, optional) — How to use characteristics of the request user agent in the cache key.
              - `device_type` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.user.device_type`; boolean, optional) — Whether to use the user agent's device type in the cache key.
                - example: `true`
              - `geo` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.user.geo`; boolean, optional) — Whether to use the user agents's country in the cache key.
                - example: `true`
              - `lang` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.custom_key.user.lang`; boolean, optional) — Whether to use the user agent's language in the cache key.
                - example: `true`
          - `ignore_query_strings_order` (`rulesets_SetCacheSettingsRule.action_parameters.cache_key.ignore_query_strings_order`; boolean, optional) — Whether to treat requests with the same query parameters the same, regardless of the order those query parameters are in.
            - example: `true`
        - `cache_reserve` (`rulesets_SetCacheSettingsRule.action_parameters.cache_reserve`; object, optional) — Settings to determine whether the request's response from origin is eligible for Cache Reserve (requires a Cache Reserve add-on plan).
          - `eligible` (`rulesets_SetCacheSettingsRule.action_parameters.cache_reserve.eligible`; boolean, required) — Whether Cache Reserve is enabled. If this is true and a request meets eligibility criteria, Cloudflare will write the resource to Cache Reserve.
            - example: `true`
          - `minimum_file_size` (`rulesets_SetCacheSettingsRule.action_parameters.cache_reserve.minimum_file_size`; integer, optional) — The minimum file size eligible for storage in Cache Reserve.
            - minimum: `0` · example: `1024`
        - `edge_ttl` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl`; object, optional) — How long the Cloudflare edge network should cache the response.
          - `mode` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl.mode`; string, required) — The edge TTL mode.
            - one of `"respect_origin"`, `"bypass_by_default"`, `"override_origin"` · example: `"override_origin"`
          - `default` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl.default`; integer, optional) — The edge TTL (in seconds) if you choose the "override_origin" mode.
            - minimum: `0` · example: `60`
          - `status_code_ttl` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl.status_code_ttl`; array of object, optional) — A list of TTLs to apply to specific status codes or status code ranges.
            - `value` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl.status_code_ttl.value`; integer, required) — The time to cache the response for (in seconds). A value of 0 is equivalent to setting the cache control header with the value "no-cache". A value of -1 is equivalent to setting the cache control header with the value of "no-store".
              - example: `0`
            - `status_code` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl.status_code_ttl.status_code`; integer, optional) — A single status code to apply the TTL to.
              - maximum: `999` · minimum: `100` · example: `200`
            - `status_code_range` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl.status_code_ttl.status_code_range`; object, optional) — A range of status codes to apply the TTL to.
              - `from` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl.status_code_ttl.status_code_range.from`; integer, optional) — The lower bound of the range.
                - maximum: `999` · minimum: `100` · example: `200`
              - `to` (`rulesets_SetCacheSettingsRule.action_parameters.edge_ttl.status_code_ttl.status_code_range.to`; integer, optional) — The upper bound of the range.
                - maximum: `999` · minimum: `100` · example: `299`
        - `origin_cache_control` (`rulesets_SetCacheSettingsRule.action_parameters.origin_cache_control`; boolean, optional) — Whether Cloudflare will aim to strictly adhere to RFC 7234.
          - example: `true`
        - `origin_error_page_passthru` (`rulesets_SetCacheSettingsRule.action_parameters.origin_error_page_passthru`; boolean, optional) — Whether to generate Cloudflare error pages for issues from the origin server.
          - example: `true`
        - `origin_range_requests` (`rulesets_SetCacheSettingsRule.action_parameters.origin_range_requests`; object, optional) — Controls whether Cloudflare fetches a large asset from the origin as a series of range requests instead of one whole-body request.
          - `mode` (`rulesets_SetCacheSettingsRule.action_parameters.origin_range_requests.mode`; string, required) — Whether to use range requests. `default` is the behaviour the zone gets without this rule.
            - one of `"on"`, `"off"`, `"default"` · example: `"on"`
        - `read_timeout` (`rulesets_SetCacheSettingsRule.action_parameters.read_timeout`; integer, optional) — A timeout value between two successive read operations to use for your origin server. Historically, the timeout value between two read options from Cloudflare to an origin server is 100 seconds. If you are attempting to reduce HTTP 524 errors because of timeouts from an origin server, try increasing this timeout value.
          - maximum: `6000` · minimum: `100` · example: `900`
        - `respect_strong_etags` (`rulesets_SetCacheSettingsRule.action_parameters.respect_strong_etags`; boolean, optional) — Whether Cloudflare should respect strong ETag (entity tag) headers. If false, Cloudflare converts strong ETag headers to weak ETag headers.
          - example: `true`
        - `serve_stale` (`rulesets_SetCacheSettingsRule.action_parameters.serve_stale`; object, optional) — When to serve stale content from cache.
          - `disable_stale_while_updating` (`rulesets_SetCacheSettingsRule.action_parameters.serve_stale.disable_stale_while_updating`; boolean, optional) — Whether Cloudflare should disable serving stale content while getting the latest content from the origin.
            - example: `true`
        - `shared_dictionary` (`rulesets_SetCacheSettingsRule.action_parameters.shared_dictionary`; object, optional) — Configuration for shared dictionary compression. When set, Cloudflare injects Use-As-Dictionary headers on matching cacheable responses.
          - `match_pattern` (`rulesets_SetCacheSettingsRule.action_parameters.shared_dictionary.match_pattern`; string, required) — URL pattern for the Use-As-Dictionary match field. This pattern specifies which URLs can use this response as a dictionary.
            - maxLength: `1024` · minLength: `1` · example: `"/static/js/*.js"`
        - `strip_etags` (`rulesets_SetCacheSettingsRule.action_parameters.strip_etags`; boolean, optional) — Whether to strip ETag headers from the origin response before caching.
          - example: `true`
        - `strip_last_modified` (`rulesets_SetCacheSettingsRule.action_parameters.strip_last_modified`; boolean, optional) — Whether to strip Last-Modified headers from the origin response before caching.
          - example: `true`
        - `strip_set_cookie` (`rulesets_SetCacheSettingsRule.action_parameters.strip_set_cookie`; boolean, optional) — Whether to strip Set-Cookie headers from the origin response before caching.
          - example: `true`
        - `vary` (`rulesets_SetCacheSettingsRule.action_parameters.vary`; object, optional) — Controls how cached responses vary based on request headers. `default` is required by the API and applies to any Vary response header that does not have a per-header override.
          - `default` (`rulesets_SetCacheSettingsRule.action_parameters.vary.default`; object, optional) — Controls how response Vary headers without a per-header override contribute to the cache key.
            - `action` (`rulesets_SetCacheSettingsRule.action_parameters.vary.default.action`; string, required) — How the header value is treated when building the cache key.
              - one of `"bypass"`, `"passthrough"`, `"normalize"` · example: `"normalize"`
          - `headers` (`rulesets_SetCacheSettingsRule.action_parameters.vary.headers`; map of rulesets\_SetCacheSettingsVaryHeader, optional) — A mapping of lowercase request header names to their vary configuration.
            - example: `{"accept":{"action":"normalize","media_types":["image/webp","image/png"]}}`
      - `description` (`rulesets_SetCacheSettingsRule.description`; string, optional)
        - example: `"Configure settings for how the response is cached."`
    - `rulesets_SetCacheTagsRule` (`set_cache_tags`)
      - `action` (`rulesets_SetCacheTagsRule.action`; string, optional)
        - one of `"set_cache_tags"`
      - `action_parameters` (`rulesets_SetCacheTagsRule.action_parameters`; one of, optional)
        - one of the following:
          - `Add Cache Tags (Values)`
            - `operation` (`rulesets_SetCacheTagsRule.action_parameters.1.operation`; string, required) — The operation to perform on the cache tags.
              - one of `"add"` · example: `"add"`
            - `values` (`rulesets_SetCacheTagsRule.action_parameters.1.values`; array of string, required) — A list of cache tag values.
              - minLength: `1`
          - `Add Cache Tags (Expression)`
            - `expression` (`rulesets_SetCacheTagsRule.action_parameters.2.expression`; string, required) — An expression that evaluates to an array of cache tag values.
              - minLength: `1` · example: `"http.request.uri.path.extension"`
            - `operation` (`rulesets_SetCacheTagsRule.action_parameters.2.operation`; string, required) — The operation to perform on the cache tags.
              - one of `"add"` · example: `"add"`
          - `Remove Cache Tags (Values)`
            - `operation` (`rulesets_SetCacheTagsRule.action_parameters.3.operation`; string, required) — The operation to perform on the cache tags.
              - one of `"remove"` · example: `"add"`
            - `values` (`rulesets_SetCacheTagsRule.action_parameters.3.values`; array of string, required) — A list of cache tag values.
              - minLength: `1`
          - `Remove Cache Tags (Expression)`
            - `expression` (`rulesets_SetCacheTagsRule.action_parameters.4.expression`; string, required) — An expression that evaluates to an array of cache tag values.
              - minLength: `1` · example: `"http.request.uri.path.extension"`
            - `operation` (`rulesets_SetCacheTagsRule.action_parameters.4.operation`; string, required) — The operation to perform on the cache tags.
              - one of `"remove"` · example: `"add"`
          - `Set Cache Tags (Values)`
            - `operation` (`rulesets_SetCacheTagsRule.action_parameters.5.operation`; string, required) — The operation to perform on the cache tags.
              - one of `"set"` · example: `"add"`
            - `values` (`rulesets_SetCacheTagsRule.action_parameters.5.values`; array of string, required) — A list of cache tag values.
              - minLength: `1`
          - `Set Cache Tags (Expression)`
            - `expression` (`rulesets_SetCacheTagsRule.action_parameters.6.expression`; string, required) — An expression that evaluates to an array of cache tag values.
              - minLength: `1` · example: `"http.request.uri.path.extension"`
            - `operation` (`rulesets_SetCacheTagsRule.action_parameters.6.operation`; string, required) — The operation to perform on the cache tags.
              - one of `"set"` · example: `"add"`
      - `description` (`rulesets_SetCacheTagsRule.description`; string, optional)
        - example: `"Modify the cache tags associated with the response."`
    - `rulesets_SetConfigRule` (`set_config`)
      - `action` (`rulesets_SetConfigRule.action`; string, optional)
        - one of `"set_config"`
      - `action_parameters` (`rulesets_SetConfigRule.action_parameters`; object, optional)
        - `automatic_https_rewrites` (`rulesets_SetConfigRule.action_parameters.automatic_https_rewrites`; boolean, optional) — Whether to enable Automatic HTTPS Rewrites.
          - example: `true`
        - `autominify` (`rulesets_SetConfigRule.action_parameters.autominify`; object, optional) — Which file extensions to minify automatically.
          - `css` (`rulesets_SetConfigRule.action_parameters.autominify.css`; boolean, optional) — Whether to minify CSS files.
            - default: `false` · example: `true`
          - `html` (`rulesets_SetConfigRule.action_parameters.autominify.html`; boolean, optional) — Whether to minify HTML files.
            - default: `false` · example: `true`
          - `js` (`rulesets_SetConfigRule.action_parameters.autominify.js`; boolean, optional) — Whether to minify JavaScript files.
            - default: `false` · example: `true`
        - `bic` (`rulesets_SetConfigRule.action_parameters.bic`; boolean, optional) — Whether to enable Browser Integrity Check (BIC).
          - example: `true`
        - `content_converter` (`rulesets_SetConfigRule.action_parameters.content_converter`; boolean, optional) — Whether to enable content conversion (e.g., HTML to Markdown).
          - example: `true`
        - `disable_apps` (`rulesets_SetConfigRule.action_parameters.disable_apps`; boolean, optional, deprecated) — Whether to disable Cloudflare Apps.
          - one of `true`
        - `disable_google_tag_gateway` (`rulesets_SetConfigRule.action_parameters.disable_google_tag_gateway`; boolean, optional) — Whether to disable Google tag gateway for advertisers.
          - one of `true`
        - `disable_pay_per_crawl` (`rulesets_SetConfigRule.action_parameters.disable_pay_per_crawl`; boolean, optional) — Whether to disable Pay Per Crawl.
          - one of `true`
        - `disable_rum` (`rulesets_SetConfigRule.action_parameters.disable_rum`; boolean, optional) — Whether to disable Real User Monitoring (RUM).
          - one of `true`
        - `disable_zaraz` (`rulesets_SetConfigRule.action_parameters.disable_zaraz`; boolean, optional) — Whether to disable Zaraz.
          - one of `true`
        - `email_obfuscation` (`rulesets_SetConfigRule.action_parameters.email_obfuscation`; boolean, optional) — Whether to enable Email Obfuscation.
          - example: `true`
        - `fonts` (`rulesets_SetConfigRule.action_parameters.fonts`; boolean, optional) — Whether to enable Cloudflare Fonts.
          - example: `true`
        - `hotlink_protection` (`rulesets_SetConfigRule.action_parameters.hotlink_protection`; boolean, optional) — Whether to enable Hotlink Protection.
          - example: `true`
        - `mirage` (`rulesets_SetConfigRule.action_parameters.mirage`; boolean, optional, deprecated) — Whether to enable Mirage.
          - example: `true`
        - `opportunistic_encryption` (`rulesets_SetConfigRule.action_parameters.opportunistic_encryption`; boolean, optional) — Whether to enable Opportunistic Encryption.
          - example: `true`
        - `polish` (`rulesets_SetConfigRule.action_parameters.polish`; string, optional) — The Polish level to configure.
          - one of `"off"`, `"lossless"`, `"lossy"`, `"webp"` · example: `"off"`
        - `redirects_for_ai_training` (`rulesets_SetConfigRule.action_parameters.redirects_for_ai_training`; boolean, optional) — Whether to redirect verified AI training crawlers to canonical URLs found in the HTML response.
          - example: `true`
        - `request_body_buffering` (`rulesets_SetConfigRule.action_parameters.request_body_buffering`; string, optional) — The request body buffering mode.
          - one of `"none"`, `"standard"`, `"full"` · example: `"standard"`
        - `response_body_buffering` (`rulesets_SetConfigRule.action_parameters.response_body_buffering`; string, optional) — The response body buffering mode.
          - one of `"none"`, `"standard"` · example: `"standard"`
        - `rocket_loader` (`rulesets_SetConfigRule.action_parameters.rocket_loader`; boolean, optional) — Whether to enable Rocket Loader.
          - example: `true`
        - `security_level` (`rulesets_SetConfigRule.action_parameters.security_level`; string, optional) — The Security Level to configure.
          - one of `"off"`, `"essentially_off"`, `"low"`, `"medium"`, `"high"`, `"under_attack"` · example: `"off"`
        - `server_side_excludes` (`rulesets_SetConfigRule.action_parameters.server_side_excludes`; boolean, optional) — Whether to enable Server-Side Excludes.
          - example: `true`
        - `ssl` (`rulesets_SetConfigRule.action_parameters.ssl`; string, optional) — The SSL level to configure.
          - one of `"off"`, `"flexible"`, `"full"`, `"strict"`, `"origin_pull"` · example: `"off"`
        - `sxg` (`rulesets_SetConfigRule.action_parameters.sxg`; boolean, optional, deprecated) — Whether to enable Signed Exchanges (SXG).
          - example: `true`
        - `webmcp_default_packs` (`rulesets_SetConfigRule.action_parameters.webmcp_default_packs`; boolean, optional) — Whether to use the WebMCP bridge's built-in default tool packs for matching requests, overriding any pack selection. Cannot be combined with webmcp_packs. Does not enable the WebMCP bridge itself.
          - one of `true`
        - `webmcp_enabled` (`rulesets_SetConfigRule.action_parameters.webmcp_enabled`; boolean, optional) — Whether to serve the WebMCP bridge script, which exposes the page's tools to browser AI agents.
          - example: `true`
        - `webmcp_packs` (`rulesets_SetConfigRule.action_parameters.webmcp_packs`; array of string, optional) — Bundled WebMCP tool packs to activate for matching requests. An empty array disables all packs; unlike the zone setting, it does not restore the default packs. Use webmcp_default_packs to restore them. Omitting this parameter leaves the pack selection unchanged. Does not enable the WebMCP bridge itself.
          - maxLength: `128` · minLength: `1` · pattern: `^[A-Za-z0-9._:/@-]+$` · example: `["c2pa","mcp-server-client"]`
      - `description` (`rulesets_SetConfigRule.description`; string, optional)
        - example: `"Configure settings for the request and response."`
    - `rulesets_SkipRule` (`skip`)
      - `action` (`rulesets_SkipRule.action`; string, optional)
        - one of `"skip"`
      - `action_parameters` (`rulesets_SkipRule.action_parameters`; object, optional)
        - `phase` (`rulesets_SkipRule.action_parameters.phase`; string, optional) — A phase to skip the execution of. This option is only compatible with the products option.
          - one of `"current"`
        - `phases` (`rulesets_SkipRule.action_parameters.phases`; array of unknown, optional) — A list of phases to skip the execution of. This option is incompatible with the rulesets option.
          - one of `"ddos_l4"`, `"ddos_l7"`, `"http_config_settings"`, `"http_custom_errors"`, `"http_log_custom_fields"`, `"http_ratelimit"`, `"http_request_cache_settings"`, `"http_request_dynamic_redirect"`, `"http_request_firewall_custom"`, `"http_request_firewall_managed"`, `"http_request_late_transform"`, `"http_request_origin"`, `"http_request_redirect"`, `"http_request_sanitize"`, `"http_request_sbfm"`, `"http_request_transform"`, `"http_response_cache_settings"`, `"http_response_compression"`, `"http_response_firewall_custom"`, `"http_response_firewall_managed"`, `"http_response_headers_transform"`, `"magic_transit"`, `"magic_transit_ids_managed"`, `"magic_transit_managed"`, `"magic_transit_ratelimit"`
        - `products` (`rulesets_SkipRule.action_parameters.products`; array of string, optional) — A list of legacy security products to skip the execution of.
          - one of `"bic"`, `"hot"`, `"rateLimit"`, `"securityLevel"`, `"uaBlock"`, `"waf"`, `"zoneLockdown"`
        - `rules` (`rulesets_SkipRule.action_parameters.rules`; map of array\<unknown\>, optional) — A mapping of ruleset IDs to a list of rule IDs in that ruleset to skip the execution of. This option is incompatible with the ruleset option.
          - example: `{"4814384a9e5d4991b9815dcfc25d2f1f":["8ac8bc2a661e475d940980f9317f28e1"]}`
        - `ruleset` (`rulesets_SkipRule.action_parameters.ruleset`; string, optional) — A ruleset to skip the execution of. This option is incompatible with the rulesets option.
          - one of `"current"`
        - `rulesets` (`rulesets_SkipRule.action_parameters.rulesets`; array of unknown, optional) — A list of ruleset IDs to skip the execution of. This option is incompatible with the ruleset and phases options.
          - pattern: `^[0-9a-f]{32}$`
      - `description` (`rulesets_SkipRule.description`; string, optional)
        - example: `"Skip executing rulesets, rules, phases, and other products."`
    - `rulesets_TransformResponseHTMLRule` (`transform_response_html`)
      - `action` (`rulesets_TransformResponseHTMLRule.action`; string, optional)
        - one of `"transform_response_html"`
      - `action_parameters` (`rulesets_TransformResponseHTMLRule.action_parameters`; object, optional)
        - `link_maze` (`rulesets_TransformResponseHTMLRule.action_parameters.link_maze`; object, required) — Enables the link maze transformation on the response.
      - `description` (`rulesets_TransformResponseHTMLRule.description`; string, optional)
        - example: `"Apply a HTML transformation to the response."`
  - discriminator: `action`

## Example request

```json
{
  "description": "A description for my ruleset.",
  "name": "My ruleset",
  "kind": "root",
  "phase": "http_request_firewall_custom",
  "rules": []
}
```

## Code samples

### cf CLI

```cf
cf rulesets replace <ruleset-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/rulesets/$RULESET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":{},"last_updated":"2000-01-01T00:00:00.000000Z","version":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ruleset = await client.rulesets.update('2f2feab2026849078ba485f918791bdc', {
  account_id: 'account_id',
});

console.log(ruleset);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ruleset = client.rulesets.update(
    ruleset_id="2f2feab2026849078ba485f918791bdc",
    account_id="account_id",
)
print(ruleset)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rulesets"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  ruleset, err := client.Rulesets.Update(
    context.TODO(),
    "2f2feab2026849078ba485f918791bdc",
    rulesets.RulesetUpdateParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ruleset)
}

```

### Terraform

```terraform
resource "cloudflare_ruleset" "example_ruleset" {
  zone_id     = "9f1839b6152d298aca64c4e906b6d074"
  name        = "My ruleset"
  phase       = "http_request_firewall_custom"
  kind        = "root"
  description = "A description for my ruleset."
  rules = [
    {
      description = "Block the request."
      expression  = "ip.src ne 1.1.1.1"
      action      = "block"
      ref         = "my_rule"
    }
  ]
}

# Import an existing cloudflare_ruleset:
# terraform import cloudflare_ruleset.example '<{accounts|zones}/{account_id|zone_id}>/<ruleset_id>'
```

## Responses

### 200

A ruleset response, or a successful dry-run validation response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "result": {
    "description": "A description for my ruleset.",
    "id": "string",
    "last_updated": "2000-01-01T00:00:00.000000Z",
    "name": "string",
    "version": "string",
    "kind": "root",
    "phase": "http_request_firewall_custom",
    "rules": [
      {
        "action": "string",
        "action_parameters": {
          "response": {
            "content": "{\n  \"success\": false,\n  \"error\": \"you have been blocked\"\n}",
            "content_type": "application/json",
            "headers": [
              {}
            ],
            "status_code": 400
          }
        },
        "categories": [
          "directory-traversal"
        ],
        "description": "Block the request.",
        "enabled": true,
        "exposed_credential_check": {
          "password_expression": "url_decode(http.request.body.form[\\\"password\\\"][0])",
          "username_expression": "url_decode(http.request.body.form[\\\"username\\\"][0])"
        },
        "expression": "string",
        "id": "string",
        "last_updated": "2000-01-01T00:00:00.000000Z",
        "logging": {
          "enabled": true
        },
        "ratelimit": {
          "characteristics": [
            "cf.colo.id"
          ],
          "counting_expression": "http.request.body.raw eq \"abcd\"",
          "mitigation_timeout": 600,
          "period": 60,
          "requests_per_period": 1000,
          "requests_to_origin": true,
          "score_per_period": 400,
          "score_response_header_name": "my-score"
        },
        "ref": "string",
        "version": "1"
      }
    ]
  },
  "success": true
}
```

- `errors` (`updateAccountRuleset.response.200.errors`; array of object, required)
  - one of `[]`
  - `message` (`updateAccountRuleset.response.200.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateAccountRuleset.response.200.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateAccountRuleset.response.200.errors.source`; object, optional) — The source of this message.
    - `pointer` (`updateAccountRuleset.response.200.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`updateAccountRuleset.response.200.messages`; array of object, required) — A list of warning messages.
  - `message` (`updateAccountRuleset.response.200.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateAccountRuleset.response.200.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateAccountRuleset.response.200.messages.source`; object, optional) — The source of this message.
    - `pointer` (`updateAccountRuleset.response.200.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`updateAccountRuleset.response.200.result`; one of, required)
  - one of the following:
    - `object`
      - `id` (`updateAccountRuleset.response.200.result.1.id`; string, required) — The unique ID of the ruleset.
        - pattern: `^[0-9a-f]{32}$` · example: `"2f2feab2026849078ba485f918791bdc"`
      - `last_updated` (`updateAccountRuleset.response.200.result.1.last_updated`; string, required) — The timestamp of when the ruleset was last modified.
        - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`
      - `name` (`updateAccountRuleset.response.200.result.1.name`; string, required)
      - `version` (`updateAccountRuleset.response.200.result.1.version`; string, required) — The version of the ruleset.
        - pattern: `^[0-9]+$` · example: `"1"`
      - `kind` (`updateAccountRuleset.response.200.result.1.kind`; string, required) — The kind of the ruleset.
        - one of `"managed"`, `"custom"`, `"root"`, `"zone"` · example: `"root"`
      - `phase` (`updateAccountRuleset.response.200.result.1.phase`; string, required) — The phase of the ruleset.
        - one of `"ddos_l4"`, `"ddos_l7"`, `"http_config_settings"`, `"http_custom_errors"`, `"http_log_custom_fields"`, `"http_ratelimit"`, `"http_request_cache_settings"`, `"http_request_dynamic_redirect"`, `"http_request_firewall_custom"`, `"http_request_firewall_managed"`, `"http_request_late_transform"`, `"http_request_origin"`, `"http_request_redirect"`, `"http_request_sanitize"`, `"http_request_sbfm"`, `"http_request_transform"`, `"http_response_cache_settings"`, `"http_response_compression"`, `"http_response_firewall_custom"`, `"http_response_firewall_managed"`, `"http_response_headers_transform"`, `"magic_transit"`, `"magic_transit_ids_managed"`, `"magic_transit_managed"`, `"magic_transit_ratelimit"` · example: `"http_request_firewall_custom"`
      - `rules` (`updateAccountRuleset.response.200.result.1.rules`; rulesets\_ResponseRules (array), required) — The list of rules in the ruleset.
        - `action` (`updateAccountRuleset.response.200.result.1.rules.action`; string, required)
        - `enabled` (`updateAccountRuleset.response.200.result.1.rules.enabled`; boolean, required)
        - `expression` (`updateAccountRuleset.response.200.result.1.rules.expression`; string, required)
        - `id` (`updateAccountRuleset.response.200.result.1.rules.id`; string, required)
        - `ref` (`updateAccountRuleset.response.200.result.1.rules.ref`; string, required)
        - and one of the following: `rulesets_BlockRule` (`block`), `rulesets_ChallengeRule` (`challenge`), `rulesets_CompressResponseRule` (`compress_response`), `rulesets_DDoSDynamicRule` (`ddos_dynamic`), `rulesets_ExecuteRule` (`execute`), `rulesets_ForceConnectionCloseRule` (`force_connection_close`), `rulesets_JsChallengeRule` (`js_challenge`), `rulesets_LogRule` (`log`), `rulesets_LogCustomFieldRule` (`log_custom_field`), `rulesets_ManagedChallengeRule` (`managed_challenge`), `rulesets_RedirectRule` (`redirect`), `rulesets_RewriteRule` (`rewrite`), `rulesets_RouteRule` (`route`), `rulesets_ScoreRule` (`score`), `rulesets_ServeErrorRule` (`serve_error`), `rulesets_SetCacheControlRule` (`set_cache_control`), `rulesets_SetCacheSettingsRule` (`set_cache_settings`), `rulesets_SetCacheTagsRule` (`set_cache_tags`), `rulesets_SetConfigRule` (`set_config`), `rulesets_SkipRule` (`skip`), `rulesets_TransformResponseHTMLRule` (`transform_response_html`)
        - discriminator: `action`
      - `description` (`updateAccountRuleset.response.200.result.1.description`; string, optional) — An informative description of the ruleset.
        - default: `""` · example: `"A description for my ruleset."`
    - `object`: one of `null` — Returned when dry_run is true.
- `success` (`updateAccountRuleset.response.200.success`; boolean, required)
  - one of `true`

### 4XX

A failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`updateAccountRuleset.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`updateAccountRuleset.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateAccountRuleset.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateAccountRuleset.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`updateAccountRuleset.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`updateAccountRuleset.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`updateAccountRuleset.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`updateAccountRuleset.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`updateAccountRuleset.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`updateAccountRuleset.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`updateAccountRuleset.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateAccountRuleset.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/rulesets/methods/replace/index.md
