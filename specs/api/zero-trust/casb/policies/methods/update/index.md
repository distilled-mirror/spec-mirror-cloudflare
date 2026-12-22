---
title: "Update a policy configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a policy configuration

Path: API Reference › Zero Trust › CASB › Policies

`PUT /accounts/{account_id}/data-security/posture/policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/policies/{policy_id}`

Updates an existing policy configuration and replaces its actions.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`UpdatePolicy.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `policy_id` (`UpdatePolicy.path.policy_id`; string, required) — Policy configuration ID
  - format: `uuid`

## Request body

_Required._

- `actions` (`UpdatePolicy.actions`; object, required) — Actions to execute when this policy is triggered, grouped by action type. A policy must contain at least one action across all groups and may include at most one remediation.
  - `remediation_types` (`UpdatePolicy.actions.remediation_types`; array of object, optional) — Remediation actions to execute (at most one).
    - `remediation_type_id` (`UpdatePolicy.actions.remediation_types.remediation_type_id`; string, required) — The ID of the remediation type to execute.
      - format: `uuid` · example: `"5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"`
  - `webhook_configs` (`UpdatePolicy.actions.webhook_configs`; array of object, optional) — Webhook actions to execute.
    - `webhook_config_id` (`UpdatePolicy.actions.webhook_configs.webhook_config_id`; string, required) — The ID of the webhook configuration to use.
      - format: `uuid` · example: `"3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"`
- `applies_to_all_integrations` (`UpdatePolicy.applies_to_all_integrations`; boolean, required) — When true, the policy applies to all integrations for the account. When false, integration_ids must be provided.
  - example: `false`
- `display_name` (`UpdatePolicy.display_name`; string, required) — Display name for the policy configuration.
  - maxLength: `255` · example: `"Auto-remediate public files"`
- `enabled` (`UpdatePolicy.enabled`; boolean, required) — Boolean specifying if the policy is enabled or disabled.
  - example: `true`
- `description` (`UpdatePolicy.description`; string, optional) — Optional description of what this policy does.
  - maxLength: `1000` · example: `"Automatically remove public access from files when detected"`
- `integration_ids` (`UpdatePolicy.integration_ids`; array of string, optional) — The integrations this policy applies to. Required when applies_to_all_integrations is false.
  - format: `uuid` · example: `["497f6eca-6276-4993-bfeb-53cbbbba6f08"]`

## Example request

```json
{
  "actions": {
    "remediation_types": [
      {
        "remediation_type_id": "5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"
      }
    ],
    "webhook_configs": [
      {
        "webhook_config_id": "3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"
      }
    ]
  },
  "applies_to_all_integrations": false,
  "description": "Automatically remove public access from files when detected",
  "display_name": "Auto-remediate public files",
  "enabled": true,
  "integration_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb policies update <policy-id> \
    --applies-to-all-integrations \
    --display-name <display-name> \
    --enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"actions":{},"applies_to_all_integrations":false,"display_name":"Auto-remediate public files","enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policy = await client.zeroTrust.casb.posture.policies.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '46148281d8a93d002ef242d8b0d5f9f6',
    actions: {},
    applies_to_all_integrations: false,
    display_name: 'Auto-remediate public files',
    enabled: true,
  },
);

console.log(policy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy = client.zero_trust.casb.posture.policies.update(
    policy_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    actions={},
    applies_to_all_integrations=False,
    display_name="Auto-remediate public files",
    enabled=True,
)
print(policy.id)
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
  policy, err := client.ZeroTrust.Casb.Posture.Policies.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPosturePolicyUpdateParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
      Actions: cloudflare.F(zero_trust.CasbPosturePolicyUpdateParamsActions{

      }),
      AppliesToAllIntegrations: cloudflare.F(false),
      DisplayName: cloudflare.F("Auto-remediate public files"),
      Enabled: cloudflare.F(true),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policy.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_casb_policy" "example_zero_trust_casb_policy" {
  account_id = "46148281d8a93d002ef242d8b0d5f9f6"
  actions = {
    remediation_types = [{
      remediation_type_id = "5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"
    }]
    webhook_configs = [{
      webhook_config_id = "3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"
    }]
  }
  applies_to_all_integrations = false
  display_name = "Auto-remediate public files"
  enabled = true
  finding_type_id = "5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"
  description = "Automatically remove public access from files when detected"
  integration_ids = ["497f6eca-6276-4993-bfeb-53cbbbba6f08"]
}

# Import an existing cloudflare_zero_trust_casb_policy:
# terraform import cloudflare_zero_trust_casb_policy.example '<account_id>/<policy_id>'
```

## Responses

### 200

OK: Policy updated successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "actions": {
      "remediation_types": [
        {
          "display_name": "Remove Public Access",
          "remediation_type": "remove_public_access",
          "remediation_type_id": "5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"
        }
      ],
      "webhook_configs": [
        {
          "display_name": "Send to Slack",
          "webhook_config_id": "3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"
        }
      ]
    },
    "applies_to_all_integrations": false,
    "created_at": "2025-03-18T17:25:38.700541Z",
    "description": "Automatically remove public access from files when detected",
    "disabled_at": "2025-03-18T17:25:38.700541Z",
    "display_name": "Auto-remediate public files",
    "enabled": true,
    "finding_type_id": "5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "integration_ids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "last_triggered_at": "2025-03-18T17:25:38.700541Z",
    "updated_at": "2025-03-18T17:25:38.700541Z"
  }
}
```

- `errors` (`UpdatePolicy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.200.errors.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdatePolicy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.200.messages.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdatePolicy.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`UpdatePolicy.response.200.result`; object, optional) — Response body for a policy configuration.
  - `actions` (`UpdatePolicy.response.200.result.actions`; object, required) — The actions configured for this policy.
    - `remediation_types` (`UpdatePolicy.response.200.result.actions.remediation_types`; array of object, required) — List of remediation types that will be executed.
      - `display_name` (`UpdatePolicy.response.200.result.actions.remediation_types.display_name`; string, required) — Display name/label of the remediation type.
        - example: `"Remove Public Access"`
      - `remediation_type` (`UpdatePolicy.response.200.result.actions.remediation_types.remediation_type`; string, required) — The system name of the remediation type.
        - example: `"remove_public_access"`
      - `remediation_type_id` (`UpdatePolicy.response.200.result.actions.remediation_types.remediation_type_id`; string, required) — Unique identifier for the remediation type.
        - format: `uuid` · example: `"5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"`
    - `webhook_configs` (`UpdatePolicy.response.200.result.actions.webhook_configs`; array of object, required) — List of webhook configurations that will be triggered.
      - `display_name` (`UpdatePolicy.response.200.result.actions.webhook_configs.display_name`; string, required) — Display name/label of the webhook configuration.
        - example: `"Send to Slack"`
      - `webhook_config_id` (`UpdatePolicy.response.200.result.actions.webhook_configs.webhook_config_id`; string, required) — Unique identifier for the webhook configuration.
        - format: `uuid` · example: `"3f7b8c9d-6e5a-4f3b-9c2d-1e0a8b7c6d5e"`
  - `applies_to_all_integrations` (`UpdatePolicy.response.200.result.applies_to_all_integrations`; boolean, required) — When true, the policy applies to all integrations for the account. When false, it applies only to the specified integration_ids.
    - example: `false`
  - `created_at` (`UpdatePolicy.response.200.result.created_at`; string, required) — Timestamp when the policy was created.
    - format: `date-time` · example: `"2025-03-18T17:25:38.700541Z"`
  - `description` (`UpdatePolicy.response.200.result.description`; string, required) — User-set description of what this policy does. Limited to 1000 characters.
    - example: `"Automatically remove public access from files when detected"`
  - `display_name` (`UpdatePolicy.response.200.result.display_name`; string, required) — Display name for the policy configuration. Limited to 255 characters.
    - example: `"Auto-remediate public files"`
  - `enabled` (`UpdatePolicy.response.200.result.enabled`; boolean, required) — Whether the policy is enabled. Derived from disabled_at (enabled when disabled_at is unset).
    - example: `true`
  - `finding_type_id` (`UpdatePolicy.response.200.result.finding_type_id`; string, required) — The finding type this policy is associated with. Immutable after creation; attempts to change it via update are rejected.
    - format: `uuid` · example: `"5a7d9e2f-1b3c-4d5e-8f6a-7b8c9d0e1f2a"`
  - `id` (`UpdatePolicy.response.200.result.id`; string, required) — Unique identifier for the policy configuration.
    - format: `uuid` · example: `"497f6eca-6276-4993-bfeb-53cbbbba6f08"`
  - `integration_ids` (`UpdatePolicy.response.200.result.integration_ids`; array of string, required) — The integrations this policy applies to.
    - format: `uuid` · example: `["497f6eca-6276-4993-bfeb-53cbbbba6f08"]`
  - `updated_at` (`UpdatePolicy.response.200.result.updated_at`; string, required) — Timestamp when the policy was last updated.
    - format: `date-time` · example: `"2025-03-18T17:25:38.700541Z"`
  - `disabled_at` (`UpdatePolicy.response.200.result.disabled_at`; string, optional) — Timestamp when the policy was disabled. Omitted from the response when the policy is enabled.
    - format: `date-time` · example: `"2025-03-18T17:25:38.700541Z"`
  - `last_triggered_at` (`UpdatePolicy.response.200.result.last_triggered_at`; string, optional) — Timestamp of the most recent successful policy invocation. Omitted from the response when the policy has never been successfully triggered. Only populated on GET responses; absent on responses from create/update endpoints.
    - format: `date-time` · example: `"2025-03-18T17:25:38.700541Z"`

### 400

Bad Request: Invalid request parameters

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`UpdatePolicy.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.400.errors.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdatePolicy.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.400.messages.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdatePolicy.response.400.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 401

Unauthorized: Authentication required

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`UpdatePolicy.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.401.errors.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdatePolicy.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.401.messages.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdatePolicy.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Insufficient permissions

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`UpdatePolicy.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.403.errors.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdatePolicy.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.403.messages.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdatePolicy.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 404

Not Found: Policy, integration, remediation type, or webhook config not found

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`UpdatePolicy.response.404.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.404.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.404.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.404.errors.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.404.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdatePolicy.response.404.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.404.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.404.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.404.messages.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.404.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdatePolicy.response.404.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 429

Too Many Requests: the request was rate limited. Retry after the number of
seconds in the `Retry-After` header (always present; 1 when no more specific
delay is known).
Errors contain code 11024 (`posture.api.rate_limited`).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

Headers:

- `Retry-After` (`UpdatePolicy.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`UpdatePolicy.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.429.errors.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`UpdatePolicy.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`UpdatePolicy.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`UpdatePolicy.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`UpdatePolicy.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`UpdatePolicy.response.429.messages.source`; object, optional)
    - `pointer` (`UpdatePolicy.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`UpdatePolicy.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/policies/methods/update/index.md
