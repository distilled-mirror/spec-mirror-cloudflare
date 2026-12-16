---
title: "Delete an account or zone ruleset rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an account or zone ruleset rule

Path: API Reference › Rulesets › Rules

`DELETE /{account_or_zone}/{account_or_zone_id}/rulesets/{ruleset_id}/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/rulesets/{ruleset_id}/rules/{rule_id}`

Deletes an existing rule from an account or zone ruleset.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`deleteAccountRulesetRule.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `rule_id` (`deleteAccountRulesetRule.path.rule_id`; string, required) — The unique ID of the rule.
  - pattern: `^[0-9a-f]{32}$` · example: `"3a03d665bac047339bb530ecb439a90d"`
- `ruleset_id` (`deleteAccountRulesetRule.path.ruleset_id`; string, required) — The unique ID of the ruleset.
  - pattern: `^[0-9a-f]{32}$` · example: `"2f2feab2026849078ba485f918791bdc"`
- `account_or_zone_id` (`deleteAccountRulesetRule.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[0-9a-f]{32}$` · example: `"abf9b32d38c5f572afde3336ec0ce302"`

## Query parameters

- `dry_run` (`deleteAccountRulesetRule.query.dry_run`; boolean, optional) — Validates the request without persisting changes when set to `true`. Responses that normally return 200 return `result: null`; endpoints that normally return 204 continue to return 204.
  - default: `false`

## Code samples

### cf CLI

```cf
cf rulesets rules delete <rule-id> \
    --ruleset-id <ruleset-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/rulesets/$RULESET_ID/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rule = await client.rulesets.rules.delete('3a03d665bac047339bb530ecb439a90d', {
  ruleset_id: '2f2feab2026849078ba485f918791bdc',
  account_id: 'account_id',
});

console.log(rule);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rule = client.rulesets.rules.delete(
    rule_id="3a03d665bac047339bb530ecb439a90d",
    ruleset_id="2f2feab2026849078ba485f918791bdc",
    account_id="account_id",
)
print(rule)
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
  rule, err := client.Rulesets.Rules.Delete(
    context.TODO(),
    "2f2feab2026849078ba485f918791bdc",
    "3a03d665bac047339bb530ecb439a90d",
    rulesets.RuleDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule)
}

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

- `errors` (`deleteAccountRulesetRule.response.200.errors`; array of object, required)
  - one of `[]`
  - `message` (`deleteAccountRulesetRule.response.200.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteAccountRulesetRule.response.200.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteAccountRulesetRule.response.200.errors.source`; object, optional) — The source of this message.
    - `pointer` (`deleteAccountRulesetRule.response.200.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`deleteAccountRulesetRule.response.200.messages`; array of object, required) — A list of warning messages.
  - `message` (`deleteAccountRulesetRule.response.200.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteAccountRulesetRule.response.200.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteAccountRulesetRule.response.200.messages.source`; object, optional) — The source of this message.
    - `pointer` (`deleteAccountRulesetRule.response.200.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`deleteAccountRulesetRule.response.200.result`; one of, required)
  - one of the following:
    - `object`
      - `id` (`deleteAccountRulesetRule.response.200.result.1.id`; string, required) — The unique ID of the ruleset.
        - pattern: `^[0-9a-f]{32}$` · example: `"2f2feab2026849078ba485f918791bdc"`
      - `last_updated` (`deleteAccountRulesetRule.response.200.result.1.last_updated`; string, required) — The timestamp of when the ruleset was last modified.
        - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`
      - `name` (`deleteAccountRulesetRule.response.200.result.1.name`; string, required)
      - `version` (`deleteAccountRulesetRule.response.200.result.1.version`; string, required) — The version of the ruleset.
        - pattern: `^[0-9]+$` · example: `"1"`
      - `kind` (`deleteAccountRulesetRule.response.200.result.1.kind`; string, required) — The kind of the ruleset.
        - one of `"managed"`, `"custom"`, `"root"`, `"zone"` · example: `"root"`
      - `phase` (`deleteAccountRulesetRule.response.200.result.1.phase`; string, required) — The phase of the ruleset.
        - one of `"ddos_l4"`, `"ddos_l7"`, `"http_config_settings"`, `"http_custom_errors"`, `"http_log_custom_fields"`, `"http_ratelimit"`, `"http_request_cache_settings"`, `"http_request_dynamic_redirect"`, `"http_request_firewall_custom"`, `"http_request_firewall_managed"`, `"http_request_late_transform"`, `"http_request_origin"`, `"http_request_redirect"`, `"http_request_sanitize"`, `"http_request_sbfm"`, `"http_request_transform"`, `"http_response_cache_settings"`, `"http_response_compression"`, `"http_response_firewall_custom"`, `"http_response_firewall_managed"`, `"http_response_headers_transform"`, `"magic_transit"`, `"magic_transit_ids_managed"`, `"magic_transit_managed"`, `"magic_transit_ratelimit"` · example: `"http_request_firewall_custom"`
      - `rules` (`deleteAccountRulesetRule.response.200.result.1.rules`; rulesets\_ResponseRules (array), required) — The list of rules in the ruleset.
        - `action` (`deleteAccountRulesetRule.response.200.result.1.rules.action`; string, required)
        - `enabled` (`deleteAccountRulesetRule.response.200.result.1.rules.enabled`; boolean, required)
        - `expression` (`deleteAccountRulesetRule.response.200.result.1.rules.expression`; string, required)
        - `id` (`deleteAccountRulesetRule.response.200.result.1.rules.id`; string, required)
        - `ref` (`deleteAccountRulesetRule.response.200.result.1.rules.ref`; string, required)
        - and one of the following: `rulesets_BlockRule` (`block`), `rulesets_ChallengeRule` (`challenge`), `rulesets_CompressResponseRule` (`compress_response`), `rulesets_DDoSDynamicRule` (`ddos_dynamic`), `rulesets_ExecuteRule` (`execute`), `rulesets_ForceConnectionCloseRule` (`force_connection_close`), `rulesets_JsChallengeRule` (`js_challenge`), `rulesets_LogRule` (`log`), `rulesets_LogCustomFieldRule` (`log_custom_field`), `rulesets_ManagedChallengeRule` (`managed_challenge`), `rulesets_RedirectRule` (`redirect`), `rulesets_RewriteRule` (`rewrite`), `rulesets_RouteRule` (`route`), `rulesets_ScoreRule` (`score`), `rulesets_ServeErrorRule` (`serve_error`), `rulesets_SetCacheControlRule` (`set_cache_control`), `rulesets_SetCacheSettingsRule` (`set_cache_settings`), `rulesets_SetCacheTagsRule` (`set_cache_tags`), `rulesets_SetConfigRule` (`set_config`), `rulesets_SkipRule` (`skip`), `rulesets_TransformResponseHTMLRule` (`transform_response_html`)
        - discriminator: `action`
      - `description` (`deleteAccountRulesetRule.response.200.result.1.description`; string, optional) — An informative description of the ruleset.
        - default: `""` · example: `"A description for my ruleset."`
    - `object`: one of `null` — Returned when dry_run is true.
- `success` (`deleteAccountRulesetRule.response.200.success`; boolean, required)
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

- `errors` (`deleteAccountRulesetRule.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`deleteAccountRulesetRule.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteAccountRulesetRule.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteAccountRulesetRule.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`deleteAccountRulesetRule.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`deleteAccountRulesetRule.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`deleteAccountRulesetRule.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteAccountRulesetRule.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteAccountRulesetRule.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`deleteAccountRulesetRule.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`deleteAccountRulesetRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteAccountRulesetRule.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/rulesets/rules/methods/delete/index.md
