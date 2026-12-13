---
title: "Update a payment rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a payment rule

Path: API Reference › Monetization › Rules

`PATCH /zones/{zone_id}/monetization/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/monetization/rules/{rule_id}`

Applies a partial update to a single Payment Required rule. Only the fields present in the request body are changed; omitted fields keep their current values. Returns the full resulting rule collection.

Accepted token permissions (at least one required): `Payments Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`monetization-patch-rule.path.zone_id`; string, required) — The unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`
- `rule_id` (`monetization-patch-rule.path.rule_id`; string, required) — The unique ID of the payment rule.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `address` (`monetization-patch-rule.address`; string, optional) — 0x-prefixed 20-byte hexadecimal Ethereum address. Mixed-case addresses must carry a valid EIP-55 checksum; all-lowercase or all-uppercase addresses are also accepted. The effective address must pass wallet screening whenever the rule is patched.
  - pattern: `^0x[0-9a-fA-F]{40}$` · example: `"0x1234567890abcdef1234567890abcdef12345678"`
- `description` (`monetization-patch-rule.description`; string, optional)
  - maxLength: `512` · example: `"Premium API endpoint"`
- `enabled` (`monetization-patch-rule.enabled`; boolean, optional)
- `expression` (`monetization-patch-rule.expression`; string, optional) — Wirefilter expression identifying the requests that require payment. Forwarded verbatim to the Rulesets API, which validates its syntax.
  - example: `"(http.request.uri.path eq \"/premium\" and http.request.method in {\"GET\" \"POST\"})"`
- `price` (`monetization-patch-rule.price`; string, optional) — Price in the smallest indivisible unit of the configured payment token, encoded as a decimal string. Must be a canonical decimal integer in [1000, 100000000]: no leading zeros, and a bare JSON number is rejected. The price is required for the fixed-price schemes ("exact" and "upto") and must be at least 1000, the smallest amount the payment facilitator can settle ($0.001 for a 6-decimal token such as USDC), and at most 100000000 ($100 for a 6-decimal token). When the scheme is "origin_controlled" the origin server sets pricing dynamically and the rule carries no price: the field must be omitted — any provided value, including "0", is rejected because it would not be enforced. Responses always encode this as a string and omit it for "origin_controlled" rules; the pattern matches exactly the set of values the server accepts.
  - pattern: `^([1-9]\d{3,7}|10{8})$` · example: `"250000"`
- `scheme` (`monetization-patch-rule.scheme`; string, optional) — X402 payment scheme. "exact" requires the specified payment amount; "upto" permits a payment up to the specified amount; "origin_controlled" lets the origin server set pricing dynamically, in which case the rule carries no price and the price field must be omitted.
  - one of `"exact"`, `"upto"`, `"origin_controlled"` · example: `"exact"`

## Example request

```json
{
  "address": "0x1234567890abcdef1234567890abcdef12345678",
  "description": "Premium API endpoint",
  "enabled": true,
  "expression": "(http.request.uri.path eq \"/premium\" and http.request.method in {\"GET\" \"POST\"})",
  "price": "250000",
  "scheme": "exact"
}
```

## Code samples

### cf CLI

```cf
cf monetization rules edit <rule-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/monetization/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"address":"0x1234567890abcdef1234567890abcdef12345678","description":"Premium API endpoint","expression":"(http.request.uri.path eq \"/premium\" and http.request.method in {\"GET\" \"POST\"})","price":"250000","scheme":"exact"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const monetizationRuleCollection = await client.monetization.rules.editRule(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { zone_id: '9f1839b6152d298aca64c4e906b6d074' },
);

console.log(monetizationRuleCollection.rules);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
monetization_rule_collection = client.monetization.rules.edit_rule(
    rule_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="9f1839b6152d298aca64c4e906b6d074",
)
print(monetization_rule_collection.rules)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/monetization"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  monetizationRuleCollection, err := client.Monetization.Rules.EditRule(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    monetization.RuleEditRuleParams{
      ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
      MonetizationRulePatch: monetization.MonetizationRulePatchParam{

      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", monetizationRuleCollection.Rules)
}

```

## Responses

### 200

Updated payment rule collection response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "rules": [
      {
        "address": "0x1234567890abcdef1234567890abcdef12345678",
        "description": "Premium API endpoint",
        "enabled": true,
        "expression": "(http.request.uri.path eq \"/premium\" and http.request.method in {\"GET\" \"POST\"})",
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "price": "250000",
        "scheme": "exact"
      }
    ]
  }
}
```

- `errors` (`monetization-patch-rule.response.200.errors`; array of object, required)
  - `code` (`monetization-patch-rule.response.200.errors.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.200.errors.message`; string, optional)
- `messages` (`monetization-patch-rule.response.200.messages`; array of object, required)
  - `code` (`monetization-patch-rule.response.200.messages.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.200.messages.message`; string, optional)
- `success` (`monetization-patch-rule.response.200.success`; boolean, required)
  - one of `true`
- `result` (`monetization-patch-rule.response.200.result`; object, required) — The zone's payment rules. Mirrors the shape of the ruleset submitted to the deploy endpoint, so the response can be read back as the desired state.
  - `rules` (`monetization-patch-rule.response.200.result.rules`; array of monetization\_monetization-rule, required) — The zone's payment rules, in the order they are evaluated. Empty when the zone has no payment rules.
    - `id` (`monetization-patch-rule.response.200.result.rules.id`; string, required) — The server-assigned unique ID of the payment rule. Stable across full-ruleset replacements.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - every option also has:
      - `address` (`<option>.address`; string, required) — 0x-prefixed 20-byte hexadecimal Ethereum address. Mixed-case addresses must carry a valid EIP-55 checksum; all-lowercase or all-uppercase addresses are also accepted. The address must pass wallet screening whenever its rule is deployed or patched.
        - pattern: `^0x[0-9a-fA-F]{40}$` · example: `"0x1234567890abcdef1234567890abcdef12345678"`
      - `expression` (`<option>.expression`; string, required) — Wirefilter expression identifying the requests that require payment. Forwarded verbatim to the Rulesets API, which validates its syntax.
        - example: `"(http.request.uri.path eq \"/premium\" and http.request.method in {\"GET\" \"POST\"})"`
      - `description` (`<option>.description`; string, optional)
        - maxLength: `512` · example: `"Premium API endpoint"`
      - `enabled` (`<option>.enabled`; boolean, optional)
        - default: `true`
      - `id` (`<option>.id`; string, optional) — Optional on input. Include the ID of an existing payment rule to update it in place, preserving its stable identity across the full-ruleset replacement; omit it to create a new rule. An ID that does not match an existing payment rule in the zone is rejected. Rules omitted from the request are deleted.
        - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - and one of the following, each adding:
      - `monetization_monetization-rule-input-fixed-price` (`exact`)
        - `price` (`monetization_monetization-rule-input-fixed-price.price`; string, required) — Price in the smallest indivisible unit of the configured payment token, encoded as a decimal string. Must be a canonical decimal integer in [1000, 100000000]: no leading zeros, and a bare JSON number is rejected. The price is required for the fixed-price schemes ("exact" and "upto") and must be at least 1000, the smallest amount the payment facilitator can settle ($0.001 for a 6-decimal token such as USDC), and at most 100000000 ($100 for a 6-decimal token). When the scheme is "origin_controlled" the origin server sets pricing dynamically and the rule carries no price: the field must be omitted — any provided value, including "0", is rejected because it would not be enforced. Responses always encode this as a string and omit it for "origin_controlled" rules; the pattern matches exactly the set of values the server accepts.
          - pattern: `^([1-9]\d{3,7}|10{8})$` · example: `"250000"`
        - `scheme` (`monetization_monetization-rule-input-fixed-price.scheme`; string, required) — X402 payment scheme. "exact" requires the specified payment amount; "upto" permits a payment up to the specified amount. Both fixed-price schemes require the price field.
          - one of `"exact"`, `"upto"` · example: `"exact"`
      - `monetization_monetization-rule-input-origin-controlled` (`origin_controlled`)
        - `scheme` (`monetization_monetization-rule-input-origin-controlled.scheme`; string, required) — X402 payment scheme. "origin_controlled" lets the origin server set pricing dynamically; the rule carries no price and the price field must be omitted.
          - one of `"origin_controlled"` · example: `"origin_controlled"`
      - `monetization_monetization-rule-input-fixed-price` (`upto`)
        - `price` (`monetization_monetization-rule-input-fixed-price.price`; string, required) — Price in the smallest indivisible unit of the configured payment token, encoded as a decimal string. Must be a canonical decimal integer in [1000, 100000000]: no leading zeros, and a bare JSON number is rejected. The price is required for the fixed-price schemes ("exact" and "upto") and must be at least 1000, the smallest amount the payment facilitator can settle ($0.001 for a 6-decimal token such as USDC), and at most 100000000 ($100 for a 6-decimal token). When the scheme is "origin_controlled" the origin server sets pricing dynamically and the rule carries no price: the field must be omitted — any provided value, including "0", is rejected because it would not be enforced. Responses always encode this as a string and omit it for "origin_controlled" rules; the pattern matches exactly the set of values the server accepts.
          - pattern: `^([1-9]\d{3,7}|10{8})$` · example: `"250000"`
        - `scheme` (`monetization_monetization-rule-input-fixed-price.scheme`; string, required) — X402 payment scheme. "exact" requires the specified payment amount; "upto" permits a payment up to the specified amount. Both fixed-price schemes require the price field.
          - one of `"exact"`, `"upto"` · example: `"exact"`
    - discriminator: `scheme`

### 403

The request cannot be fulfilled due to policy restrictions.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`monetization-patch-rule.response.403.errors`; array of object, required)
  - `code` (`monetization-patch-rule.response.403.errors.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.403.errors.message`; string, optional)
- `messages` (`monetization-patch-rule.response.403.messages`; array of object, required)
  - `code` (`monetization-patch-rule.response.403.messages.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.403.messages.message`; string, optional)
- `result` (`monetization-patch-rule.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`monetization-patch-rule.response.403.success`; boolean, required)
  - one of `false`

### 404

No payment rule with the given ID exists in the zone.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`monetization-patch-rule.response.404.errors`; array of object, required)
  - `code` (`monetization-patch-rule.response.404.errors.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.404.errors.message`; string, optional)
- `messages` (`monetization-patch-rule.response.404.messages`; array of object, required)
  - `code` (`monetization-patch-rule.response.404.messages.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.404.messages.message`; string, optional)
- `result` (`monetization-patch-rule.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`monetization-patch-rule.response.404.success`; boolean, required)
  - one of `false`

### 4XX

Failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`monetization-patch-rule.response.4XX.errors`; array of object, required)
  - `code` (`monetization-patch-rule.response.4XX.errors.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.4XX.errors.message`; string, optional)
- `messages` (`monetization-patch-rule.response.4XX.messages`; array of object, required)
  - `code` (`monetization-patch-rule.response.4XX.messages.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.4XX.messages.message`; string, optional)
- `result` (`monetization-patch-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`monetization-patch-rule.response.4XX.success`; boolean, required)
  - one of `false`

### 5XX

Rulesets dependency failure.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`monetization-patch-rule.response.5XX.errors`; array of object, required)
  - `code` (`monetization-patch-rule.response.5XX.errors.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.5XX.errors.message`; string, optional)
- `messages` (`monetization-patch-rule.response.5XX.messages`; array of object, required)
  - `code` (`monetization-patch-rule.response.5XX.messages.code`; integer, optional)
  - `message` (`monetization-patch-rule.response.5XX.messages.message`; string, optional)
- `result` (`monetization-patch-rule.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`monetization-patch-rule.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/monetization/rules/methods/edit/index.md
