---
title: "Replace zone trace rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace zone trace rules

Path: API Reference › Observability › Tracing › Rules

`PUT /zones/{zone_id}/observability/tracing/rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/observability/tracing/rules`

Replace all sampling overrides in a zone's managed Cloudflare Traces ruleset. Rules are evaluated in the supplied order.

Accepted token permissions (at least one required): `Zone Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `zone_id` (`zone.observability.tracing.rules.update.path.zone_id`; string, required) — Specify the zone ID.

## Request body

_Required._

Replace the ordered trace rules

- `rules` (`zone.observability.tracing.rules.update.rules`; array of object, required) — Trace rules in evaluation order.
  - `action` (`zone.observability.tracing.rules.update.rules.action`; string, required)
    - one of `"set_trace_settings"`
  - `action_parameters` (`zone.observability.tracing.rules.update.rules.action_parameters`; object, required)
    - `sampling_ratio` (`zone.observability.tracing.rules.update.rules.action_parameters.sampling_ratio`; number, required) — The ratio of requests sampled for tracing, from 0 to 1.
      - maximum: `1` · minimum: `0`
  - `description` (`zone.observability.tracing.rules.update.rules.description`; string, required)
    - maxLength: `1000`
  - `enabled` (`zone.observability.tracing.rules.update.rules.enabled`; boolean, required)
  - `expression` (`zone.observability.tracing.rules.update.rules.expression`; string, required) — A Rules language expression that selects requests.
    - maxLength: `4096` · minLength: `1`

## Example request

```json
{
  "rules": [
    {
      "action": "set_trace_settings",
      "action_parameters": {
        "sampling_ratio": 1
      },
      "description": "string",
      "enabled": true,
      "expression": "string"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf o11y tracing rules update \
    --rules <rules>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/observability/tracing/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"rules":[{"action":"set_trace_settings","action_parameters":{"sampling_ratio":0},"description":"<description>","enabled":true,"expression":"<expression>"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const rule = await client.zones.observability.tracing.rules.update({
  zone_id: 'zone_id',
  rules: [
    {
      action: 'set_trace_settings',
      action_parameters: { sampling_ratio: 0 },
      description: 'description',
      enabled: true,
      expression: 'x',
    },
  ],
});

console.log(rule.rules);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
rule = client.zones.observability.tracing.rules.update(
    zone_id="zone_id",
    rules=[{
        "action": "set_trace_settings",
        "action_parameters": {
            "sampling_ratio": 0
        },
        "description": "description",
        "enabled": True,
        "expression": "x",
    }],
)
print(rule.rules)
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
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  rule, err := client.Zones.Observability.Tracing.Rules.Update(context.TODO(), zones.ObservabilityTracingRuleUpdateParams{
    ZoneID: cloudflare.F("zone_id"),
    Rules: cloudflare.F([]zones.ObservabilityTracingRuleUpdateParamsRule{zones.ObservabilityTracingRuleUpdateParamsRule{
      Action: cloudflare.F(zones.ObservabilityTracingRuleUpdateParamsRulesActionSetTraceSettings),
      ActionParameters: cloudflare.F(zones.ObservabilityTracingRuleUpdateParamsRulesActionParameters{
        SamplingRatio: cloudflare.F(0.000000),
      }),
      Description: cloudflare.F("description"),
      Enabled: cloudflare.F(true),
      Expression: cloudflare.F("x"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule.Rules)
}

```

### Terraform

```terraform
resource "cloudflare_zone_tracing_rules" "example_zone_tracing_rules" {
  zone_id = "zone_id"
  rules = [{
    action = "set_trace_settings"
    action_parameters = {
      sampling_ratio = 0
    }
    description = "description"
    enabled = true
    expression = "x"
  }]
}

# Import an existing cloudflare_zone_tracing_rules:
# terraform import cloudflare_zone_tracing_rules.example '<zone_id>'
```

## Responses

### 200

Successful request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "Successful request"
    }
  ],
  "result": {
    "rules": [
      {
        "action": "set_trace_settings",
        "action_parameters": {
          "sampling_ratio": 1
        },
        "description": "string",
        "enabled": true,
        "expression": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`zone.observability.tracing.rules.update.response.200.errors`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.200.errors.message`; string, required)
- `messages` (`zone.observability.tracing.rules.update.response.200.messages`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`zone.observability.tracing.rules.update.response.200.result`; object, required)
  - `rules` (`zone.observability.tracing.rules.update.response.200.result.rules`; array of object, required) — Trace rules in evaluation order.
    - `action` (`zone.observability.tracing.rules.update.response.200.result.rules.action`; string, required)
      - one of `"set_trace_settings"`
    - `action_parameters` (`zone.observability.tracing.rules.update.response.200.result.rules.action_parameters`; object, required)
      - `sampling_ratio` (`zone.observability.tracing.rules.update.response.200.result.rules.action_parameters.sampling_ratio`; number, required) — The ratio of requests sampled for tracing, from 0 to 1.
        - maximum: `1` · minimum: `0`
    - `description` (`zone.observability.tracing.rules.update.response.200.result.rules.description`; string, required)
      - maxLength: `1000`
    - `enabled` (`zone.observability.tracing.rules.update.response.200.result.rules.enabled`; boolean, required)
    - `expression` (`zone.observability.tracing.rules.update.response.200.result.rules.expression`; string, required) — A Rules language expression that selects requests.
      - maxLength: `4096` · minLength: `1`
- `success` (`zone.observability.tracing.rules.update.response.200.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Bad Request"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`zone.observability.tracing.rules.update.response.400.errors`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`zone.observability.tracing.rules.update.response.400.errors.detail`; string, optional)
- `messages` (`zone.observability.tracing.rules.update.response.400.messages`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.400.messages.message`; string, required)
- `success` (`zone.observability.tracing.rules.update.response.400.success`; boolean, required)
  - one of `false`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Unauthorized"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`zone.observability.tracing.rules.update.response.401.errors`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`zone.observability.tracing.rules.update.response.401.errors.detail`; string, optional)
- `messages` (`zone.observability.tracing.rules.update.response.401.messages`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.401.messages.message`; string, required)
- `success` (`zone.observability.tracing.rules.update.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Forbidden"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`zone.observability.tracing.rules.update.response.403.errors`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`zone.observability.tracing.rules.update.response.403.errors.detail`; string, optional)
- `messages` (`zone.observability.tracing.rules.update.response.403.messages`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.403.messages.message`; string, required)
- `success` (`zone.observability.tracing.rules.update.response.403.success`; boolean, required)
  - one of `false`

### 500

Internal error

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Internal error"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`zone.observability.tracing.rules.update.response.500.errors`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`zone.observability.tracing.rules.update.response.500.errors.detail`; string, optional)
- `messages` (`zone.observability.tracing.rules.update.response.500.messages`; array of object, required)
  - `message` (`zone.observability.tracing.rules.update.response.500.messages.message`; string, required)
- `success` (`zone.observability.tracing.rules.update.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/tracing/rules/methods/update/index.md
