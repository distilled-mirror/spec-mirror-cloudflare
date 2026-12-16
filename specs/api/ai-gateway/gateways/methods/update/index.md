---
title: "Update a gateway"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a gateway

Path: API Reference › AI Gateway › Gateways

`PUT /accounts/{account_id}/ai-gateway/gateways/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{id}`

Updates the configuration of an AI Gateway, such as its caching, rate limiting, spend limits, logging, and authentication settings.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-update-gateway.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `id` (`aig-config-update-gateway.path.id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`

## Request body

- `cache_invalidate_on_update` (`aig-config-update-gateway.cache_invalidate_on_update`; boolean, required)
- `cache_ttl` (`aig-config-update-gateway.cache_ttl`; integer, required, nullable)
  - minimum: `0`
- `collect_logs` (`aig-config-update-gateway.collect_logs`; boolean, required)
- `rate_limiting_interval` (`aig-config-update-gateway.rate_limiting_interval`; integer, required, nullable)
  - minimum: `0`
- `rate_limiting_limit` (`aig-config-update-gateway.rate_limiting_limit`; integer, required, nullable)
  - minimum: `0`
- `authentication` (`aig-config-update-gateway.authentication`; boolean, optional) — Require authentication for gateway access. New gateways must have authentication enabled. Once enabled, authentication cannot be disabled.
- `byok_only` (`aig-config-update-gateway.byok_only`; boolean, optional) — Requires customer-provided provider credentials and prevents fallback to Unified Billing.
- `dlp` (`aig-config-update-gateway.dlp`; any of, optional)
  - every option has:
    - `enabled` (`<option>.enabled`; boolean, required)
  - any of the following, each adding:
    - `object` (`aig-config-update-gateway.dlp.1`)
      - `action` (`aig-config-update-gateway.dlp.1.action`; string, required)
        - one of `"BLOCK"`, `"FLAG"`
      - `profiles` (`aig-config-update-gateway.dlp.1.profiles`; array of string, required)
    - `object` (`aig-config-update-gateway.dlp.2`)
      - `policies` (`aig-config-update-gateway.dlp.2.policies`; array of object, required)
        - `action` (`aig-config-update-gateway.dlp.2.policies.action`; string, required)
          - one of `"FLAG"`, `"BLOCK"`
        - `check` (`aig-config-update-gateway.dlp.2.policies.check`; array of string, required)
          - one of `"REQUEST"`, `"RESPONSE"`
        - `enabled` (`aig-config-update-gateway.dlp.2.policies.enabled`; boolean, required)
        - `id` (`aig-config-update-gateway.dlp.2.policies.id`; string, required)
        - `profiles` (`aig-config-update-gateway.dlp.2.policies.profiles`; array of string, required)
- `guardrails` (`aig-config-update-gateway.guardrails`; object, optional, nullable)
  - `prompt` (`aig-config-update-gateway.guardrails.prompt`; object, required)
    - `P1` (`aig-config-update-gateway.guardrails.prompt.P1`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S1` (`aig-config-update-gateway.guardrails.prompt.S1`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S10` (`aig-config-update-gateway.guardrails.prompt.S10`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S11` (`aig-config-update-gateway.guardrails.prompt.S11`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S12` (`aig-config-update-gateway.guardrails.prompt.S12`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S13` (`aig-config-update-gateway.guardrails.prompt.S13`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S14` (`aig-config-update-gateway.guardrails.prompt.S14`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S2` (`aig-config-update-gateway.guardrails.prompt.S2`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S3` (`aig-config-update-gateway.guardrails.prompt.S3`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S4` (`aig-config-update-gateway.guardrails.prompt.S4`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S5` (`aig-config-update-gateway.guardrails.prompt.S5`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S6` (`aig-config-update-gateway.guardrails.prompt.S6`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S7` (`aig-config-update-gateway.guardrails.prompt.S7`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S8` (`aig-config-update-gateway.guardrails.prompt.S8`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S9` (`aig-config-update-gateway.guardrails.prompt.S9`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
  - `response` (`aig-config-update-gateway.guardrails.response`; object, required)
    - `P1` (`aig-config-update-gateway.guardrails.response.P1`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S1` (`aig-config-update-gateway.guardrails.response.S1`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S10` (`aig-config-update-gateway.guardrails.response.S10`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S11` (`aig-config-update-gateway.guardrails.response.S11`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S12` (`aig-config-update-gateway.guardrails.response.S12`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S13` (`aig-config-update-gateway.guardrails.response.S13`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S14` (`aig-config-update-gateway.guardrails.response.S14`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S2` (`aig-config-update-gateway.guardrails.response.S2`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S3` (`aig-config-update-gateway.guardrails.response.S3`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S4` (`aig-config-update-gateway.guardrails.response.S4`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S5` (`aig-config-update-gateway.guardrails.response.S5`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S6` (`aig-config-update-gateway.guardrails.response.S6`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S7` (`aig-config-update-gateway.guardrails.response.S7`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S8` (`aig-config-update-gateway.guardrails.response.S8`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
    - `S9` (`aig-config-update-gateway.guardrails.response.S9`; string, optional)
      - one of `"FLAG"`, `"BLOCK"`
- `log_classification` (`aig-config-update-gateway.log_classification`; boolean, optional)
- `log_management` (`aig-config-update-gateway.log_management`; integer, optional, nullable)
  - maximum: `10000000` · minimum: `10000`
- `log_management_strategy` (`aig-config-update-gateway.log_management_strategy`; string, optional, nullable)
  - one of `"STOP_INSERTING"`, `"DELETE_OLDEST"`
- `logpush` (`aig-config-update-gateway.logpush`; boolean, optional)
- `logpush_public_key` (`aig-config-update-gateway.logpush_public_key`; string, optional, nullable)
  - maxLength: `1024` · minLength: `16`
- `multiprovider_enabled` (`aig-config-update-gateway.multiprovider_enabled`; boolean, optional) — Lets requests to a model use every provider that serves it. When off, a model uses only the providers it launched with, so a provider added later receives none of its traffic. A request that names providers (the cf-aig-allowed-providers header or routing.allowedProviders) can still use any of them. Model aliases (custom/) are not restricted.
- `otel` (`aig-config-update-gateway.otel`; array of object, optional, nullable)
  - `headers` (`aig-config-update-gateway.otel.headers`; map of string, required)
  - `url` (`aig-config-update-gateway.otel.url`; string, required)
    - format: `uri` · maxLength: `2048`
  - `authorization` (`aig-config-update-gateway.otel.authorization`; string, optional) — Names the Secrets Store secret that holds the collector's Authorization header value: `<id>_otel_<authorization>` on a gateway whose `secret_name_format` is `id`, `cf-aig-<internal_id>-otel-<authorization>` on `internal_id`. Saving a gateway checks that the secret exists, except when creating one on `internal_id`: its secret can only be created once the gateway has its internal ID. Until the secret exists, the gateway sends nothing to this destination.
    - maxLength: `256`
  - `content_type` (`aig-config-update-gateway.otel.content_type`; string, optional)
    - one of `"json"`, `"protobuf"` · default: `"json"`
- `rate_limiting_technique` (`aig-config-update-gateway.rate_limiting_technique`; string, optional, nullable)
  - one of `"fixed"`, `"sliding"`
- `retry_backoff` (`aig-config-update-gateway.retry_backoff`; string, optional, nullable) — Backoff strategy for retry delays
  - one of `"constant"`, `"linear"`, `"exponential"`
- `retry_delay` (`aig-config-update-gateway.retry_delay`; integer, optional, nullable) — Delay between retry attempts in milliseconds (0-60000)
  - maximum: `60000` · minimum: `0`
- `retry_max_attempts` (`aig-config-update-gateway.retry_max_attempts`; integer, optional, nullable) — Maximum number of retry attempts for failed requests (1-5)
  - maximum: `5` · minimum: `1`
- `secret_name_format` (`aig-config-update-gateway.secret_name_format`; string, optional) — The naming scheme of the Secrets Store secrets this gateway reads. `id`: names start with the gateway's `id` and `_`, for example `my-gateway_openai_default`. `internal_id`: names start with `cf-aig-`, the gateway's internal ID and `-`, for example `cf-aig-59bbdef5-49fc-4cc1-a2bc-ea6c027dc7b9-openai-default`, and a custom provider's keys are named by its `id`. Without it, a new gateway gets the account's default. An update that changes it switches the names the gateway reads; nothing is renamed, so every secret the gateway reads must already exist under its new name, and the old secrets stay until you delete them. A switch is refused while the gateway has provider configs for custom providers: delete them, switch, then add them again. Only an account-wide token can switch a gateway to `id`. `internal_id` is not available to every account yet.
  - one of `"id"`, `"internal_id"`
- `spend_limits` (`aig-config-update-gateway.spend_limits`; object, optional, nullable)
  - `enabled` (`aig-config-update-gateway.spend_limits.enabled`; boolean, optional)
    - default: `false`
  - `rules` (`aig-config-update-gateway.spend_limits.rules`; array of object, optional)
    - default: `[]`
    - `limit` (`aig-config-update-gateway.spend_limits.rules.limit`; number, required)
      - minimum: `0`
    - `limitType` (`aig-config-update-gateway.spend_limits.rules.limitType`; string, required)
      - one of `"cost"`
    - `window` (`aig-config-update-gateway.spend_limits.rules.window`; integer, required)
      - minimum: `0`
    - `enabled` (`aig-config-update-gateway.spend_limits.rules.enabled`; boolean, optional)
      - default: `true`
    - `id` (`aig-config-update-gateway.spend_limits.rules.id`; string, optional)
      - minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$` · default: `"00000000"`
    - `metadata` (`aig-config-update-gateway.spend_limits.rules.metadata`; map of one of, optional)
    - `model` (`aig-config-update-gateway.spend_limits.rules.model`; object, optional)
      - `mode` (`aig-config-update-gateway.spend_limits.rules.model.mode`; string, required)
        - one of `"filter"`
      - `values` (`aig-config-update-gateway.spend_limits.rules.model.values`; array of string, required)
    - `provider` (`aig-config-update-gateway.spend_limits.rules.provider`; object, optional)
      - `mode` (`aig-config-update-gateway.spend_limits.rules.provider.mode`; string, required)
        - one of `"filter"`
      - `values` (`aig-config-update-gateway.spend_limits.rules.provider.values`; array of string, required)
    - `technique` (`aig-config-update-gateway.spend_limits.rules.technique`; string, optional)
      - one of `"fixed"`, `"sliding"` · default: `"sliding"`
- `store_id` (`aig-config-update-gateway.store_id`; string, optional, nullable) — Secrets Store used by this gateway. Omit on update to keep the current store. Cannot be cleared while stored keys or secret references depend on it.
- `stripe` (`aig-config-update-gateway.stripe`; object, optional, nullable)
  - `authorization` (`aig-config-update-gateway.stripe.authorization`; string, required)
  - `usage_events` (`aig-config-update-gateway.stripe.usage_events`; array of object, required)
    - `payload` (`aig-config-update-gateway.stripe.usage_events.payload`; string, required)
- `workers_ai_billing_mode` (`aig-config-update-gateway.workers_ai_billing_mode`; string, optional) — Controls how Workers AI inference calls routed through this gateway are billed. 'postpaid' bills the account directly through Workers AI; 'unified' deducts credits via AI Gateway using neuron-based pricing and delegates billing to AI Gateway.
  - one of `"postpaid"`, `"unified"`
- `zdr` (`aig-config-update-gateway.zdr`; boolean, optional)

## Example request

```json
{
  "authentication": true,
  "byok_only": true,
  "cache_invalidate_on_update": true,
  "cache_ttl": 0,
  "collect_logs": true,
  "dlp": {
    "action": "BLOCK",
    "enabled": true,
    "profiles": [
      "string"
    ]
  },
  "guardrails": {
    "prompt": {
      "P1": "FLAG",
      "S1": "FLAG",
      "S10": "FLAG",
      "S11": "FLAG",
      "S12": "FLAG",
      "S13": "FLAG",
      "S14": "FLAG",
      "S2": "FLAG",
      "S3": "FLAG",
      "S4": "FLAG",
      "S5": "FLAG",
      "S6": "FLAG",
      "S7": "FLAG",
      "S8": "FLAG",
      "S9": "FLAG"
    },
    "response": {
      "P1": "FLAG",
      "S1": "FLAG",
      "S10": "FLAG",
      "S11": "FLAG",
      "S12": "FLAG",
      "S13": "FLAG",
      "S14": "FLAG",
      "S2": "FLAG",
      "S3": "FLAG",
      "S4": "FLAG",
      "S5": "FLAG",
      "S6": "FLAG",
      "S7": "FLAG",
      "S8": "FLAG",
      "S9": "FLAG"
    }
  },
  "log_classification": true,
  "log_management": 10000,
  "log_management_strategy": "STOP_INSERTING",
  "logpush": true,
  "logpush_public_key": "stringstringstri",
  "multiprovider_enabled": true,
  "otel": [
    {
      "authorization": "string",
      "content_type": "json",
      "headers": {
        "property1": "string",
        "property2": "string"
      },
      "url": "http://example.com"
    }
  ],
  "rate_limiting_interval": 0,
  "rate_limiting_limit": 0,
  "rate_limiting_technique": "fixed",
  "retry_backoff": "constant",
  "retry_delay": 60000,
  "retry_max_attempts": 1,
  "secret_name_format": "id",
  "spend_limits": {
    "enabled": false,
    "rules": []
  },
  "store_id": "string",
  "stripe": {
    "authorization": "string",
    "usage_events": [
      {
        "payload": "string"
      }
    ]
  },
  "workers_ai_billing_mode": "postpaid",
  "zdr": true
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway gateways update <gateway-id> \
    --cache-invalidate-on-update \
    --cache-ttl <cache-ttl> \
    --collect-logs \
    --rate-limiting-interval <rate-limiting-interval> \
    --rate-limiting-limit <rate-limiting-limit>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cache_invalidate_on_update":true,"cache_ttl":0,"collect_logs":true,"rate_limiting_interval":0,"rate_limiting_limit":0}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const aiGateway = await client.aiGateway.update('my-gateway', {
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
  cache_invalidate_on_update: true,
  cache_ttl: 0,
  collect_logs: true,
  rate_limiting_interval: 0,
  rate_limiting_limit: 0,
});

console.log(aiGateway.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ai_gateway = client.ai_gateway.update(
    id="my-gateway",
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
    cache_invalidate_on_update=True,
    cache_ttl=0,
    collect_logs=True,
    rate_limiting_interval=0,
    rate_limiting_limit=0,
)
print(ai_gateway.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  aiGateway, err := client.AIGateway.Update(
    context.TODO(),
    "my-gateway",
    ai_gateway.AIGatewayUpdateParams{
      AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
      CacheInvalidateOnUpdate: cloudflare.F(true),
      CacheTTL: cloudflare.F(int64(0)),
      CollectLogs: cloudflare.F(true),
      RateLimitingInterval: cloudflare.F(int64(0)),
      RateLimitingLimit: cloudflare.F(int64(0)),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", aiGateway.ID)
}

```

### Terraform

```terraform
resource "cloudflare_ai_gateway" "example_ai_gateway" {
  account_id = "3ebbcb006d4d46d7bb6a8c7f14676cb0"
  id = "my-gateway"
  cache_invalidate_on_update = true
  cache_ttl = 0
  collect_logs = true
  rate_limiting_interval = 0
  rate_limiting_limit = 0
  authentication = true
  byok_only = true
  dlp = {
    action = "BLOCK"
    enabled = true
    profiles = ["string"]
  }
  guardrails = {
    prompt = {
      p1 = "FLAG"
      s1 = "FLAG"
      s10 = "FLAG"
      s11 = "FLAG"
      s12 = "FLAG"
      s13 = "FLAG"
      s14 = "FLAG"
      s2 = "FLAG"
      s3 = "FLAG"
      s4 = "FLAG"
      s5 = "FLAG"
      s6 = "FLAG"
      s7 = "FLAG"
      s8 = "FLAG"
      s9 = "FLAG"
    }
    response = {
      p1 = "FLAG"
      s1 = "FLAG"
      s10 = "FLAG"
      s11 = "FLAG"
      s12 = "FLAG"
      s13 = "FLAG"
      s14 = "FLAG"
      s2 = "FLAG"
      s3 = "FLAG"
      s4 = "FLAG"
      s5 = "FLAG"
      s6 = "FLAG"
      s7 = "FLAG"
      s8 = "FLAG"
      s9 = "FLAG"
    }
  }
  log_classification = true
  log_management = 10000
  log_management_strategy = "STOP_INSERTING"
  logpush = true
  logpush_public_key = "xxxxxxxxxxxxxxxx"
  otel = [{
    headers = {
      foo = "string"
    }
    url = "https://example.com"
    authorization = "authorization"
    content_type = "json"
  }]
  rate_limiting_technique = "fixed"
  retry_backoff = "constant"
  retry_delay = 0
  retry_max_attempts = 1
  spend_limits = {
    enabled = true
    rules = [{
      limit = 1
      limit_type = "cost"
      window = 1
      id = "x"
      enabled = true
      metadata = {
        foo = {
          mode = "partition"
        }
      }
      model = {
        mode = "filter"
        values = ["string"]
      }
      ai_gateway_provider = {
        mode = "filter"
        values = ["string"]
      }
      technique = "fixed"
    }]
  }
  store_id = "store_id"
  stripe = {
    authorization = "authorization"
    usage_events = [{
      payload = "payload"
    }]
  }
  workers_ai_billing_mode = "postpaid"
  zdr = true
}

# Import an existing cloudflare_ai_gateway:
# terraform import cloudflare_ai_gateway.example '<account_id>/<id>'
```

## Responses

### 200

Returns the updated Object

#### Example

```json
{
  "result": {
    "authentication": true,
    "byok_only": true,
    "cache_invalidate_on_update": true,
    "cache_ttl": 0,
    "collect_logs": true,
    "created_at": "2019-08-24T14:15:22Z",
    "dlp": {
      "action": "BLOCK",
      "enabled": true,
      "profiles": [
        "string"
      ]
    },
    "fedramp_level": "fedramp-medium",
    "fedramp_mode": "prefer",
    "guardrails": {
      "prompt": {
        "P1": "FLAG",
        "S1": "FLAG",
        "S10": "FLAG",
        "S11": "FLAG",
        "S12": "FLAG",
        "S13": "FLAG",
        "S14": "FLAG",
        "S2": "FLAG",
        "S3": "FLAG",
        "S4": "FLAG",
        "S5": "FLAG",
        "S6": "FLAG",
        "S7": "FLAG",
        "S8": "FLAG",
        "S9": "FLAG"
      },
      "response": {
        "P1": "FLAG",
        "S1": "FLAG",
        "S10": "FLAG",
        "S11": "FLAG",
        "S12": "FLAG",
        "S13": "FLAG",
        "S14": "FLAG",
        "S2": "FLAG",
        "S3": "FLAG",
        "S4": "FLAG",
        "S5": "FLAG",
        "S6": "FLAG",
        "S7": "FLAG",
        "S8": "FLAG",
        "S9": "FLAG"
      }
    },
    "id": "my-gateway",
    "internal_id": "c13c6907-8dc3-4479-a9ee-0b258d87c410",
    "is_default": true,
    "log_classification": true,
    "log_management": 10000,
    "log_management_strategy": "STOP_INSERTING",
    "logpush": true,
    "logpush_public_key": "stringstringstri",
    "modified_at": "2019-08-24T14:15:22Z",
    "multiprovider_enabled": true,
    "otel": [
      {
        "authorization": "string",
        "content_type": "json",
        "headers": {
          "property1": "string",
          "property2": "string"
        },
        "url": "http://example.com"
      }
    ],
    "rate_limiting_interval": 0,
    "rate_limiting_limit": 0,
    "rate_limiting_technique": "fixed",
    "retry_backoff": "constant",
    "retry_delay": 60000,
    "retry_max_attempts": 1,
    "secret_name_format": "id",
    "secret_name_prefix": "string",
    "spend_limits": {
      "enabled": false,
      "rules": []
    },
    "store_id": "string",
    "stripe": {
      "authorization": "string",
      "usage_events": [
        {
          "payload": "string"
        }
      ]
    },
    "workers_ai_billing_mode": "postpaid",
    "zdr": true
  },
  "success": true
}
```

- `result` (`aig-config-update-gateway.response.200.result`; object, required)
  - `cache_invalidate_on_update` (`aig-config-update-gateway.response.200.result.cache_invalidate_on_update`; boolean, required)
  - `cache_ttl` (`aig-config-update-gateway.response.200.result.cache_ttl`; integer, required, nullable)
    - minimum: `0`
  - `collect_logs` (`aig-config-update-gateway.response.200.result.collect_logs`; boolean, required)
  - `created_at` (`aig-config-update-gateway.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`aig-config-update-gateway.response.200.result.id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `internal_id` (`aig-config-update-gateway.response.200.result.internal_id`; string, required) — Identifier of the AI Gateway that never changes and is never reused, even after the gateway is deleted. Accepted in place of the gateway ID in any gateway path.
    - format: `uuid`
  - `modified_at` (`aig-config-update-gateway.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `rate_limiting_interval` (`aig-config-update-gateway.response.200.result.rate_limiting_interval`; integer, required, nullable)
    - minimum: `0`
  - `rate_limiting_limit` (`aig-config-update-gateway.response.200.result.rate_limiting_limit`; integer, required, nullable)
    - minimum: `0`
  - `secret_name_format` (`aig-config-update-gateway.response.200.result.secret_name_format`; string, required) — The naming scheme of the Secrets Store secrets this gateway reads. `id`: names start with the gateway's `id` and `_`, for example `my-gateway_openai_default`. `internal_id`: names start with `cf-aig-`, the gateway's internal ID and `-`, for example `cf-aig-59bbdef5-49fc-4cc1-a2bc-ea6c027dc7b9-openai-default`, and a custom provider's keys are named by its `id`. Without it, a new gateway gets the account's default. An update that changes it switches the names the gateway reads; nothing is renamed, so every secret the gateway reads must already exist under its new name, and the old secrets stay until you delete them. A switch is refused while the gateway has provider configs for custom providers: delete them, switch, then add them again. Only an account-wide token can switch a gateway to `id`. `internal_id` is not available to every account yet.
    - one of `"id"`, `"internal_id"`
  - `authentication` (`aig-config-update-gateway.response.200.result.authentication`; boolean, optional) — Require authentication for gateway access. New gateways must have authentication enabled. Once enabled, authentication cannot be disabled.
  - `byok_only` (`aig-config-update-gateway.response.200.result.byok_only`; boolean, optional) — Requires customer-provided provider credentials and prevents fallback to Unified Billing.
  - `dlp` (`aig-config-update-gateway.response.200.result.dlp`; any of, optional)
    - every option has:
      - `enabled` (`<option>.enabled`; boolean, required)
    - any of the following, each adding:
      - `object` (`aig-config-update-gateway.response.200.result.dlp.1`)
        - `action` (`aig-config-update-gateway.response.200.result.dlp.1.action`; string, required)
          - one of `"BLOCK"`, `"FLAG"`
        - `profiles` (`aig-config-update-gateway.response.200.result.dlp.1.profiles`; array of string, required)
      - `object` (`aig-config-update-gateway.response.200.result.dlp.2`)
        - `policies` (`aig-config-update-gateway.response.200.result.dlp.2.policies`; array of object, required)
          - `action` (`aig-config-update-gateway.response.200.result.dlp.2.policies.action`; string, required)
            - one of `"FLAG"`, `"BLOCK"`
          - `check` (`aig-config-update-gateway.response.200.result.dlp.2.policies.check`; array of string, required)
            - one of `"REQUEST"`, `"RESPONSE"`
          - `enabled` (`aig-config-update-gateway.response.200.result.dlp.2.policies.enabled`; boolean, required)
          - `id` (`aig-config-update-gateway.response.200.result.dlp.2.policies.id`; string, required)
          - `profiles` (`aig-config-update-gateway.response.200.result.dlp.2.policies.profiles`; array of string, required)
  - `fedramp_level` (`aig-config-update-gateway.response.200.result.fedramp_level`; string, optional, nullable) — FedRAMP compliance level: fedramp-medium or fedramp-high.
    - one of `"fedramp-medium"`, `"fedramp-high"`
  - `fedramp_mode` (`aig-config-update-gateway.response.200.result.fedramp_mode`; string, optional, nullable) — FedRAMP enforcement mode. "prefer" prioritizes compliant connectors but allows fallback. "require" strictly filters.
    - one of `"prefer"`, `"require"`
  - `guardrails` (`aig-config-update-gateway.response.200.result.guardrails`; object, optional, nullable)
    - `prompt` (`aig-config-update-gateway.response.200.result.guardrails.prompt`; object, required)
      - `P1` (`aig-config-update-gateway.response.200.result.guardrails.prompt.P1`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S1` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S1`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S10` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S10`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S11` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S11`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S12` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S12`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S13` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S13`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S14` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S14`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S2` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S2`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S3` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S3`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S4` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S4`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S5` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S5`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S6` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S6`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S7` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S7`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S8` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S8`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S9` (`aig-config-update-gateway.response.200.result.guardrails.prompt.S9`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
    - `response` (`aig-config-update-gateway.response.200.result.guardrails.response`; object, required)
      - `P1` (`aig-config-update-gateway.response.200.result.guardrails.response.P1`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S1` (`aig-config-update-gateway.response.200.result.guardrails.response.S1`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S10` (`aig-config-update-gateway.response.200.result.guardrails.response.S10`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S11` (`aig-config-update-gateway.response.200.result.guardrails.response.S11`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S12` (`aig-config-update-gateway.response.200.result.guardrails.response.S12`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S13` (`aig-config-update-gateway.response.200.result.guardrails.response.S13`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S14` (`aig-config-update-gateway.response.200.result.guardrails.response.S14`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S2` (`aig-config-update-gateway.response.200.result.guardrails.response.S2`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S3` (`aig-config-update-gateway.response.200.result.guardrails.response.S3`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S4` (`aig-config-update-gateway.response.200.result.guardrails.response.S4`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S5` (`aig-config-update-gateway.response.200.result.guardrails.response.S5`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S6` (`aig-config-update-gateway.response.200.result.guardrails.response.S6`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S7` (`aig-config-update-gateway.response.200.result.guardrails.response.S7`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S8` (`aig-config-update-gateway.response.200.result.guardrails.response.S8`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
      - `S9` (`aig-config-update-gateway.response.200.result.guardrails.response.S9`; string, optional)
        - one of `"FLAG"`, `"BLOCK"`
  - `is_default` (`aig-config-update-gateway.response.200.result.is_default`; boolean, optional)
  - `log_classification` (`aig-config-update-gateway.response.200.result.log_classification`; boolean, optional)
  - `log_management` (`aig-config-update-gateway.response.200.result.log_management`; integer, optional, nullable)
    - maximum: `10000000` · minimum: `10000`
  - `log_management_strategy` (`aig-config-update-gateway.response.200.result.log_management_strategy`; string, optional, nullable)
    - one of `"STOP_INSERTING"`, `"DELETE_OLDEST"`
  - `logpush` (`aig-config-update-gateway.response.200.result.logpush`; boolean, optional)
  - `logpush_public_key` (`aig-config-update-gateway.response.200.result.logpush_public_key`; string, optional, nullable)
    - maxLength: `1024` · minLength: `16`
  - `multiprovider_enabled` (`aig-config-update-gateway.response.200.result.multiprovider_enabled`; boolean, optional) — Lets requests to a model use every provider that serves it. When off, a model uses only the providers it launched with, so a provider added later receives none of its traffic. A request that names providers (the cf-aig-allowed-providers header or routing.allowedProviders) can still use any of them. Model aliases (custom/) are not restricted.
  - `otel` (`aig-config-update-gateway.response.200.result.otel`; array of object, optional, nullable)
    - `headers` (`aig-config-update-gateway.response.200.result.otel.headers`; map of string, required)
    - `url` (`aig-config-update-gateway.response.200.result.otel.url`; string, required)
      - format: `uri` · maxLength: `2048`
    - `authorization` (`aig-config-update-gateway.response.200.result.otel.authorization`; string, optional) — Names the Secrets Store secret that holds the collector's Authorization header value: `<id>_otel_<authorization>` on a gateway whose `secret_name_format` is `id`, `cf-aig-<internal_id>-otel-<authorization>` on `internal_id`. Saving a gateway checks that the secret exists, except when creating one on `internal_id`: its secret can only be created once the gateway has its internal ID. Until the secret exists, the gateway sends nothing to this destination.
      - maxLength: `256`
    - `content_type` (`aig-config-update-gateway.response.200.result.otel.content_type`; string, optional)
      - one of `"json"`, `"protobuf"` · default: `"json"`
  - `rate_limiting_technique` (`aig-config-update-gateway.response.200.result.rate_limiting_technique`; string, optional, nullable)
    - one of `"fixed"`, `"sliding"`
  - `retry_backoff` (`aig-config-update-gateway.response.200.result.retry_backoff`; string, optional, nullable) — Backoff strategy for retry delays
    - one of `"constant"`, `"linear"`, `"exponential"`
  - `retry_delay` (`aig-config-update-gateway.response.200.result.retry_delay`; integer, optional, nullable) — Delay between retry attempts in milliseconds (0-60000)
    - maximum: `60000` · minimum: `0`
  - `retry_max_attempts` (`aig-config-update-gateway.response.200.result.retry_max_attempts`; integer, optional, nullable) — Maximum number of retry attempts for failed requests (1-5)
    - maximum: `5` · minimum: `1`
  - `secret_name_prefix` (`aig-config-update-gateway.response.200.result.secret_name_prefix`; string, optional) — What every Secrets Store secret name this gateway reads starts with: `<id>_` on `secret_name_format` `id`, `cf-aig-<internal_id>-` on `internal_id`. The rest of a name also depends on `secret_name_format`.
  - `spend_limits` (`aig-config-update-gateway.response.200.result.spend_limits`; object, optional, nullable)
    - `enabled` (`aig-config-update-gateway.response.200.result.spend_limits.enabled`; boolean, optional)
      - default: `false`
    - `rules` (`aig-config-update-gateway.response.200.result.spend_limits.rules`; array of object, optional)
      - default: `[]`
      - `limit` (`aig-config-update-gateway.response.200.result.spend_limits.rules.limit`; number, required)
        - minimum: `0`
      - `limitType` (`aig-config-update-gateway.response.200.result.spend_limits.rules.limitType`; string, required)
        - one of `"cost"`
      - `window` (`aig-config-update-gateway.response.200.result.spend_limits.rules.window`; integer, required)
        - minimum: `0`
      - `enabled` (`aig-config-update-gateway.response.200.result.spend_limits.rules.enabled`; boolean, optional)
        - default: `true`
      - `id` (`aig-config-update-gateway.response.200.result.spend_limits.rules.id`; string, optional)
        - minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$` · default: `"00000000"`
      - `metadata` (`aig-config-update-gateway.response.200.result.spend_limits.rules.metadata`; map of one of, optional)
      - `model` (`aig-config-update-gateway.response.200.result.spend_limits.rules.model`; object, optional)
        - `mode` (`aig-config-update-gateway.response.200.result.spend_limits.rules.model.mode`; string, required)
          - one of `"filter"`
        - `values` (`aig-config-update-gateway.response.200.result.spend_limits.rules.model.values`; array of string, required)
      - `provider` (`aig-config-update-gateway.response.200.result.spend_limits.rules.provider`; object, optional)
        - `mode` (`aig-config-update-gateway.response.200.result.spend_limits.rules.provider.mode`; string, required)
          - one of `"filter"`
        - `values` (`aig-config-update-gateway.response.200.result.spend_limits.rules.provider.values`; array of string, required)
      - `technique` (`aig-config-update-gateway.response.200.result.spend_limits.rules.technique`; string, optional)
        - one of `"fixed"`, `"sliding"` · default: `"sliding"`
  - `store_id` (`aig-config-update-gateway.response.200.result.store_id`; string, optional, nullable) — Secrets Store used by this gateway. Omit on update to keep the current store. Cannot be cleared while stored keys or secret references depend on it.
  - `stripe` (`aig-config-update-gateway.response.200.result.stripe`; object, optional, nullable)
    - `authorization` (`aig-config-update-gateway.response.200.result.stripe.authorization`; string, required)
    - `usage_events` (`aig-config-update-gateway.response.200.result.stripe.usage_events`; array of object, required)
      - `payload` (`aig-config-update-gateway.response.200.result.stripe.usage_events.payload`; string, required)
  - `workers_ai_billing_mode` (`aig-config-update-gateway.response.200.result.workers_ai_billing_mode`; string, optional) — Controls how Workers AI inference calls routed through this gateway are billed. 'postpaid' bills the account directly through Workers AI; 'unified' deducts credits via AI Gateway using neuron-based pricing and delegates billing to AI Gateway.
    - one of `"postpaid"`, `"unified"` · default: `"postpaid"`
  - `zdr` (`aig-config-update-gateway.response.200.result.zdr`; boolean, optional)
- `success` (`aig-config-update-gateway.response.200.success`; boolean, required)

### 400

Input Validation Error

#### Example

```json
{
  "errors": [
    {
      "code": 7001,
      "message": "Input Validation Error",
      "path": [
        "body"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-update-gateway.response.400.errors`; array of object, required)
  - `code` (`aig-config-update-gateway.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-update-gateway.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-update-gateway.response.400.errors.path`; array of string, required)
- `success` (`aig-config-update-gateway.response.400.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-update-gateway.response.404.errors`; array of object, required)
  - `code` (`aig-config-update-gateway.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-update-gateway.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-update-gateway.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/gateways/methods/update/index.md
