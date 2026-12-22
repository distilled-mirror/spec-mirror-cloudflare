---
title: "Get a posture finding"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a posture finding

Path: API Reference › Zero Trust › CASB › Findings

`GET /accounts/{account_id}/data-security/posture/findings/{finding_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/findings/{finding_id}`

Gets a security Finding that has been identified as being problematic.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`GetFinding.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `finding_id` (`GetFinding.path.finding_id`; string, required) — The `id` of a finding, as returned in each item of the List posture findings response. It is a base64-encoded identifier.
  - format: `byte`

## Code samples

### cf CLI

```cf
cf zero-trust casb findings get <finding-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/findings/$FINDING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const finding = await client.zeroTrust.casb.posture.findings.get('U3RhaW5sZXNzIHJvY2tz', {
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
});

console.log(finding.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
finding = client.zero_trust.casb.posture.findings.get(
    finding_id="U3RhaW5sZXNzIHJvY2tz",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
print(finding.id)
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
  finding, err := client.ZeroTrust.Casb.Posture.Findings.Get(
    context.TODO(),
    "U3RhaW5sZXNzIHJvY2tz",
    zero_trust.CasbPostureFindingGetParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", finding.ID)
}

```

## Responses

### 200

OK: Successful HTTP request

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "active_count": 5,
    "archived_count": 2,
    "finding": {
      "applies_to_all_integrations": true,
      "asset_class": "GoogleWorkspaceFile",
      "asset_vendor": "string",
      "category": {
        "observation": "Issue",
        "product": "SaaS",
        "type": "Posture"
      },
      "created_at": "2024-01-15T10:30:00Z",
      "description": "This finding indicates that a file in your Slack workspace is publicly accessible.",
      "expression": "string",
      "id": "a20895dd-9c3b-43bd-a608-71c98c6c2d94",
      "integration_ids": [
        "550e8400-e29b-41d4-a716-446655440000"
      ],
      "match_count": 142,
      "name": "Slack File Publicly Accessible",
      "origin": "system",
      "quarantined": true,
      "severity": "string",
      "updated_at": "2024-01-15T10:30:00Z",
      "vendor": "Google Workspace",
      "version": 0,
      "remediation": {
        "frameworks": [
          "SOC2",
          "ISO27001"
        ],
        "guide": "To fix this issue, update the file permissions to remove public access.",
        "id": "a20895dd-9c3b-43bd-a608-71c98c6c2d94",
        "impact": "Publicly accessible files may expose sensitive information.",
        "locale": "en-US",
        "threat": "Data exposure and potential compliance violations."
      }
    },
    "id": "MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo=",
    "ignored": false,
    "instance_count": 7,
    "integration": {
      "created": "2021-08-10T20:16:11.851451Z",
      "credential_health_status": "Healthy",
      "credentials_expiry": "2025-03-18T17:25:38.697902Z",
      "id": "c416bc38-75dc-425f-ae25-c37b5df5c37f",
      "is_paused": false,
      "last_hydrated": "2025-03-18T17:25:38.697894Z",
      "name": "Example integration",
      "permissions": [
        "GroupMember.Read.All",
        "Group.Read.All"
      ],
      "policy": {
        "compliance_level": "standard",
        "dlp_enabled": true,
        "id": "d647642e-09ac-4b34-8acc-ac30f57adc2c",
        "name": "Google Workspace Standard Policy"
      },
      "status": "Healthy",
      "updated": "2021-08-10T20:16:11.851451Z",
      "upgradable": false,
      "upgrade_dismissed": false,
      "vendor": {
        "description": "Identify important security issues across your Google Workspace account ranging from shadow IT, misconfigurations, user access, and more.",
        "display_name": "Google Workspace",
        "id": "R09PR0xFX1dPUktTUEFDRQ==",
        "logo": "https://cdn.vectrix-infra.com/DetectionPack_Logos/GoogleWorkspace/g.png",
        "name": "GOOGLE_WORKSPACE",
        "policies": [],
        "static_logo": "https://onprem.cloudflare.come/DetectionPack_Logos/GoogleWorkspace/g.png",
        "zt_enrollments": [
          "casb"
        ]
      },
      "zt_enrollments": [
        {
          "description": "example",
          "display_name": "Cloud Access Security Broker",
          "enabled": true,
          "id": "casb"
        }
      ]
    },
    "latest_affliction_date": "2025-03-18T17:25:38.700131Z",
    "severity_override": {
      "created_by": "1234",
      "severity": "Critical"
    }
  }
}
```

- `errors` (`GetFinding.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.200.errors.source`; object, optional)
    - `pointer` (`GetFinding.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFinding.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.200.messages.source`; object, optional)
    - `pointer` (`GetFinding.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFinding.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`GetFinding.response.200.result`; object, optional) — Aggregated finding information with counts and metadata. This is optimized for list API queries and represents a finding along with its instance statistics.
  - `active_count` (`GetFinding.response.200.result.active_count`; integer, required) — Number of active problematic instances identified in the security finding.
    - example: `5`
  - `archived_count` (`GetFinding.response.200.result.archived_count`; integer, required) — Number of archived instances identified in the security finding.
    - example: `2`
  - `finding` (`GetFinding.response.200.result.finding`; object, required) — Basic finding type information.
    - `category` (`GetFinding.response.200.result.finding.category`; object, required) — Category information for a finding.
      - example: `{"observation":"Issue","product":"SaaS","type":"Posture"}`
      - `observation` (`GetFinding.response.200.result.finding.category.observation`; string, required) — The type of the observation.
        - one of `"Issue"`, `"Insight"`, `"Activity"` · example: `"Issue"`
      - `product` (`GetFinding.response.200.result.finding.category.product`; string, required) — The product category.
        - one of `"SaaS"`, `"Cloud"` · example: `"SaaS"`
      - `type` (`GetFinding.response.200.result.finding.category.type`; string, required) — The type of the finding category.
        - one of `"Content"`, `"Posture"` · example: `"Content"`
    - `id` (`GetFinding.response.200.result.finding.id`; string, required) — The unique identifier of the finding.
      - format: `uuid` · example: `"a20895dd-9c3b-43bd-a608-71c98c6c2d94"`
    - `name` (`GetFinding.response.200.result.finding.name`; string, required) — The name of the finding.
      - example: `"Slack File Publicly Accessible"`
    - `severity` (`GetFinding.response.200.result.finding.severity`; string, required) — Default severity used when no integration-specific severity override exists.
      - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`
    - `vendor` (`GetFinding.response.200.result.finding.vendor`; string, required) — The SaaS/Cloud vendor of the platform with which the finding is associated.
      - example: `"Google Workspace"`
    - `remediation` (`GetFinding.response.200.result.finding.remediation`; object, required, nullable) — Remediation guide information for a finding.
      - `frameworks` (`GetFinding.response.200.result.finding.remediation.frameworks`; array of string, required) — Relevant Compliance Frameworks.
        - example: `["SOC2","ISO27001"]`
      - `guide` (`GetFinding.response.200.result.finding.remediation.guide`; string, required) — Remediation guide text.
        - example: `"To fix this issue, update the file permissions to remove public access."`
      - `id` (`GetFinding.response.200.result.finding.remediation.id`; string, required) — Remediation Id.
        - format: `uuid` · example: `"a20895dd-9c3b-43bd-a608-71c98c6c2d94"`
      - `impact` (`GetFinding.response.200.result.finding.remediation.impact`; string, required) — Description of the potential impact.
        - example: `"Publicly accessible files may expose sensitive information."`
      - `locale` (`GetFinding.response.200.result.finding.remediation.locale`; string, required) — I18N Locale.
        - example: `"en-US"`
      - `threat` (`GetFinding.response.200.result.finding.remediation.threat`; string, required) — Description of the threat.
        - example: `"Data exposure and potential compliance violations."`
    - `applies_to_all_integrations` (`GetFinding.response.200.result.finding.applies_to_all_integrations`; boolean, optional) — Whether this finding type applies to every current and future integration of the vendor.
    - `asset_class` (`GetFinding.response.200.result.finding.asset_class`; string, optional) — Asset class the finding type's policy evaluates.
      - example: `"GoogleWorkspaceFile"`
    - `asset_vendor` (`GetFinding.response.200.result.finding.asset_vendor`; string, optional) — Canonical vendor enum value.
      - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
    - `created_at` (`GetFinding.response.200.result.finding.created_at`; string, optional) — Timestamp when the finding type was created.
      - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
    - `description` (`GetFinding.response.200.result.finding.description`; string, optional, nullable) — Detailed description of the finding.
      - example: `"This finding indicates that a file in your Slack workspace is publicly accessible."`
    - `expression` (`GetFinding.response.200.result.finding.expression`; string, optional) — Rego expression backing this finding type. For custom finding types, generated package and import declarations are omitted. System expressions are returned unchanged.
    - `integration_ids` (`GetFinding.response.200.result.finding.integration_ids`; array of string, optional) — Integrations this finding type applies to when applies_to_all_integrations is false.
      - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000"]`
    - `match_count` (`GetFinding.response.200.result.finding.match_count`; integer, optional) — Number of currently active finding instances across the account's integrations. Zero when none have been detected.
      - format: `int64` · example: `142`
    - `origin` (`GetFinding.response.200.result.finding.origin`; string, optional) — Whether the finding type is system-managed or customer-created.
      - one of `"system"`, `"custom"`
    - `quarantined` (`GetFinding.response.200.result.finding.quarantined`; boolean, optional) — Whether evaluation of this finding type is suspended by an operator. Present only when true.
    - `updated_at` (`GetFinding.response.200.result.finding.updated_at`; string, optional) — Timestamp when the finding type was last updated.
      - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
    - `version` (`GetFinding.response.200.result.finding.version`; integer, optional) — Current version of the finding type. Incremented on each update.
      - format: `uint32`
  - `id` (`GetFinding.response.200.result.id`; string, required) — Base64 encoded identifier of the security finding.
    - format: `byte` · example: `"MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo="`
  - `ignored` (`GetFinding.response.200.result.ignored`; boolean, required) — Determines if finding is currently ignored.
    - example: `false`
  - `instance_count` (`GetFinding.response.200.result.instance_count`; integer, required) — Number of total (Active or archived) problematic instances identified in the security finding.
    - example: `7`
  - `integration` (`GetFinding.response.200.result.integration`; object, required) — Summary information about an integration.
    - `created` (`GetFinding.response.200.result.integration.created`; string, required) — When entity was created.
      - format: `date-time` · example: `"2021-08-10T20:16:11.851451Z"`
    - `last_hydrated` (`GetFinding.response.200.result.integration.last_hydrated`; string, required) — When were the integration credentials last updated.
      - format: `date-time` · example: `"2025-03-18T17:25:38.697894Z"`
    - `name` (`GetFinding.response.200.result.integration.name`; string, required) — Name of the integration.
      - maxLength: `256` · example: `"Example integration"`
    - `permissions` (`GetFinding.response.200.result.integration.permissions`; array of string, required) — The vendor-specific permissions associated with the integration.
      - example: `["GroupMember.Read.All","Group.Read.All"]`
    - `policy` (`GetFinding.response.200.result.integration.policy`; object, required) — Policy configuration for an integration.
      - example: `{"compliance_level":"standard","dlp_enabled":true,"id":"d647642e-09ac-4b34-8acc-ac30f57adc2c","name":"Google Workspace Standard Policy"}`
      - `client_id` (`GetFinding.response.200.result.integration.policy.client_id`; string, optional, nullable) — OAuth client ID for the policy.
      - `compliance_level` (`GetFinding.response.200.result.integration.policy.compliance_level`; string, optional) — Compliance level for the policy.
        - example: `"standard"`
      - `dlp_enabled` (`GetFinding.response.200.result.integration.policy.dlp_enabled`; boolean, optional) — Whether DLP is enabled for this policy.
        - example: `true`
      - `id` (`GetFinding.response.200.result.integration.policy.id`; string, optional) — Policy identifier.
        - format: `uuid` · example: `"d647642e-09ac-4b34-8acc-ac30f57adc2c"`
      - `link` (`GetFinding.response.200.result.integration.policy.link`; string, optional, nullable) — Link to policy documentation.
        - format: `uri`
      - `name` (`GetFinding.response.200.result.integration.policy.name`; string, optional) — Policy name.
        - example: `"Google Workspace Standard Policy"`
      - `permissions` (`GetFinding.response.200.result.integration.policy.permissions`; array of string, optional) — List of permissions included in the policy.
        - example: `["https://www.googleapis.com/auth/admin.directory.domain.readonly","https://www.googleapis.com/auth/admin.directory.user.readonly"]`
    - `status` (`GetFinding.response.200.result.integration.status`; string, required) — Current status of the integration.
      - example: `"Healthy"`
    - `updated` (`GetFinding.response.200.result.integration.updated`; string, required) — Last entity was updated.
      - format: `date-time` · example: `"2021-08-10T20:16:11.851451Z"`
    - `upgradable` (`GetFinding.response.200.result.integration.upgradable`; boolean, required) — Whether the integrations permissions can be updated.
      - example: `false`
    - `vendor` (`GetFinding.response.200.result.integration.vendor`; object, required) — Information about a vendor/service provider.
      - `description` (`GetFinding.response.200.result.integration.vendor.description`; string, required, nullable) — Detailed information about what kinds of issues are detected for this vendor.
        - example: `"Identify important security issues across your Google Workspace account ranging from shadow IT, misconfigurations, user access, and more."`
      - `display_name` (`GetFinding.response.200.result.integration.vendor.display_name`; string, required) — The display name of the vendor.
        - example: `"Google Workspace"`
      - `id` (`GetFinding.response.200.result.integration.vendor.id`; string, required) — The id of the vendor.
        - example: `"R09PR0xFX1dPUktTUEFDRQ=="`
      - `logo` (`GetFinding.response.200.result.integration.vendor.logo`; string, required) — Logo URL for the vendor.
        - format: `uri` · example: `"https://cdn.vectrix-infra.com/DetectionPack_Logos/GoogleWorkspace/g.png"`
      - `name` (`GetFinding.response.200.result.integration.vendor.name`; string, required) — The name of the vendor.
        - example: `"GOOGLE_WORKSPACE"`
      - `static_logo` (`GetFinding.response.200.result.integration.vendor.static_logo`; string, required) — Static logo URL for the vendor.
        - format: `uri` · example: `"https://onprem.cloudflare.come/DetectionPack_Logos/GoogleWorkspace/g.png"`
      - `zt_enrollments` (`GetFinding.response.200.result.integration.vendor.zt_enrollments`; array of string, required) — The vendor's compatible Zero Trust products.
        - example: `["casb"]`
      - `policies` (`GetFinding.response.200.result.integration.vendor.policies`; array of object, optional) — The policies related to the vendor.
        - example: `[]`
    - `zt_enrollments` (`GetFinding.response.200.result.integration.zt_enrollments`; array of object, required) — Zero Trust products associated with this integration.
      - `description` (`GetFinding.response.200.result.integration.zt_enrollments.description`; string, optional) — Brief description of the Zero Trust Product.
        - example: `"example"`
      - `display_name` (`GetFinding.response.200.result.integration.zt_enrollments.display_name`; string, optional) — The verbose name of the Zero Trust Product.
        - example: `"Cloud Access Security Broker"`
      - `enabled` (`GetFinding.response.200.result.integration.zt_enrollments.enabled`; boolean, optional) — Flag to enable/disable access to the listed integration from the corresponding Cloudflare product.
        - default: `false` · example: `true`
      - `id` (`GetFinding.response.200.result.integration.zt_enrollments.id`; string, optional) — The internal identifier of the Zero Trust Product.
        - example: `"casb"`
    - `credential_health_status` (`GetFinding.response.200.result.integration.credential_health_status`; string, optional) — Health status of integration credentials.
      - one of `"Initializing"`, `"Healthy"`, `"Unhealthy"` · example: `"Healthy"`
    - `credentials_expiry` (`GetFinding.response.200.result.integration.credentials_expiry`; string, optional, nullable) — The date and time when the integration credentials will expire.
      - format: `date-time` · example: `"2025-03-18T17:25:38.697902Z"`
    - `id` (`GetFinding.response.200.result.integration.id`; string, optional) — Integration ID.
      - format: `uuid` · example: `"c416bc38-75dc-425f-ae25-c37b5df5c37f"`
    - `is_paused` (`GetFinding.response.200.result.integration.is_paused`; boolean, optional) — Whether the given integration is paused by the user.
      - default: `false` · example: `false`
    - `upgrade_dismissed` (`GetFinding.response.200.result.integration.upgrade_dismissed`; boolean, optional) — UI State as to whether a potential permissions upgrade has been dismissed.
      - default: `false` · example: `false`
  - `latest_affliction_date` (`GetFinding.response.200.result.latest_affliction_date`; string, required) — Timestamp of the latest affliction date of an active finding.
    - format: `date-time` · example: `"2025-03-18T17:25:38.700131Z"`
  - `severity_override` (`GetFinding.response.200.result.severity_override`; object, optional) — Override information for finding severity.
    - example: `{"created_by":"1234","severity":"Critical"}`
    - `created_by` (`GetFinding.response.200.result.severity_override.created_by`; string, required) — User ID who created the override.
      - example: `"1234"`
    - `severity` (`GetFinding.response.200.result.severity_override.severity`; string, required) — The severity level of a finding.
      - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`

### 400

Bad Request: Invalid finding ID

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetFinding.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.400.errors.source`; object, optional)
    - `pointer` (`GetFinding.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFinding.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.400.messages.source`; object, optional)
    - `pointer` (`GetFinding.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFinding.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`GetFinding.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.401.errors.source`; object, optional)
    - `pointer` (`GetFinding.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFinding.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.401.messages.source`; object, optional)
    - `pointer` (`GetFinding.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFinding.response.401.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`GetFinding.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.403.errors.source`; object, optional)
    - `pointer` (`GetFinding.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFinding.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.403.messages.source`; object, optional)
    - `pointer` (`GetFinding.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFinding.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 404

Not Found: Finding not found

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetFinding.response.404.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.404.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.404.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.404.errors.source`; object, optional)
    - `pointer` (`GetFinding.response.404.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFinding.response.404.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.404.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.404.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.404.messages.source`; object, optional)
    - `pointer` (`GetFinding.response.404.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFinding.response.404.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`GetFinding.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`GetFinding.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.429.errors.source`; object, optional)
    - `pointer` (`GetFinding.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetFinding.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetFinding.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetFinding.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetFinding.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetFinding.response.429.messages.source`; object, optional)
    - `pointer` (`GetFinding.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetFinding.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/findings/methods/get/index.md
