---
title: "List posture findings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List posture findings

Path: API Reference › Zero Trust › CASB › Findings

`GET /accounts/{account_id}/data-security/posture/findings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/findings`

List all security findings that have been identified as being problematic. 
This will return a list of findings regardless if they have been ignored or not.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListFindings.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Query parameters

- `cursor` (`ListFindings.query.cursor`; string, optional) — A cursor for pagination. Obtained from the `result_info.cursor` field of a previous response.
- `direction` (`ListFindings.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"`
- `ignored` (`ListFindings.query.ignored`; boolean, optional) — Filter for only the ignored findings. Set to false to only see "active" items
- `integration_id` (`ListFindings.query.integration_id`; string, optional) — Filter by an integration ID
  - format: `uuid`
- `max_affliction_date` (`ListFindings.query.max_affliction_date`; string, optional) — Filter to view findings that occurred on or before the affliction date. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time`
- `min_affliction_date` (`ListFindings.query.min_affliction_date`; string, optional) — Filter to view findings that occurred on or after the affliction date. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time`
- `observation` (`ListFindings.query.observation`; string, optional) — Filter by observation type of the finding
  - one of `"Activity"`, `"Insight"`, `"Issue"`
- `order` (`ListFindings.query.order`; string, optional) — Which field to use when ordering the findings.
  - one of `"finding.name"`, `"instance_count"`, `"integration.name"`, `"latest_affliction_date"`, `"severity"`
- `page` (`ListFindings.query.page`; integer, optional) — A page number within the paginated result set.
- `per_page` (`ListFindings.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`
- `product` (`ListFindings.query.product`; string, optional) — Filter by product category of the finding
  - one of `"Cloud"`, `"Saas"`
- `search` (`ListFindings.query.search`; string, optional) — A search term.
- `severity` (`ListFindings.query.severity`; string, optional) — Filter by severity
  - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"`
- `type` (`ListFindings.query.type`; string, optional) — Filter by type of the finding
  - one of `"Content"`, `"Posture"`
- `vendor` (`ListFindings.query.vendor`; string, optional) — Filter by vendor
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
- `finding_type_ids` (`ListFindings.query.finding_type_ids`; string, optional) — A comma separated list of UUIDs identifying the finding type(s).
  - format: `uuid` · example: `"1bd08189-9871-43f9-b838-60338d1d2a15,d7446a0d-da76-4f05-9659-803d78b27b7d"`

## Code samples

### cf CLI

```cf
cf zero-trust casb findings list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/findings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const findingListResponse of client.zeroTrust.casb.posture.findings.list({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
})) {
  console.log(findingListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.findings.list(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
page = page.result[0]
print(page.id)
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
  page, err := client.ZeroTrust.Casb.Posture.Findings.List(context.TODO(), zero_trust.CasbPostureFindingListParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
  "result_info": {
    "count": 1,
    "cursor": "eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9",
    "next": "http://example.com",
    "page": 1,
    "per_page": 20,
    "previous": "http://example.com",
    "total_count": 2000
  },
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`ListFindings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.200.errors.source`; object, optional)
    - `pointer` (`ListFindings.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.200.messages.source`; object, optional)
    - `pointer` (`ListFindings.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `result_info` (`ListFindings.response.200.result_info`; object, required) — Pagination and result information.
  - `count` (`ListFindings.response.200.result_info.count`; integer, optional) — Total number of results for the requested service.
    - example: `1`
  - `cursor` (`ListFindings.response.200.result_info.cursor`; string, optional, nullable) — Cursor for cursor-based pagination.
    - example: `"eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9"`
  - `next` (`ListFindings.response.200.result_info.next`; string, optional, nullable) — URL to the next page of results.
    - format: `uri`
  - `page` (`ListFindings.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ListFindings.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `previous` (`ListFindings.response.200.result_info.previous`; string, optional, nullable) — URL to the previous page of results.
    - format: `uri`
  - `total_count` (`ListFindings.response.200.result_info.total_count`; integer, optional) — Total results available without any search parameters.
    - example: `2000`
- `success` (`ListFindings.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListFindings.response.200.result`; array of object, optional) — Array of finding objects.
  - `active_count` (`ListFindings.response.200.result.active_count`; integer, required) — Number of active problematic instances identified in the security finding.
    - example: `5`
  - `archived_count` (`ListFindings.response.200.result.archived_count`; integer, required) — Number of archived instances identified in the security finding.
    - example: `2`
  - `finding` (`ListFindings.response.200.result.finding`; object, required) — Basic finding type information.
    - `category` (`ListFindings.response.200.result.finding.category`; object, required) — Category information for a finding.
      - example: `{"observation":"Issue","product":"SaaS","type":"Posture"}`
      - `observation` (`ListFindings.response.200.result.finding.category.observation`; string, required) — The type of the observation.
        - one of `"Issue"`, `"Insight"`, `"Activity"` · example: `"Issue"`
      - `product` (`ListFindings.response.200.result.finding.category.product`; string, required) — The product category.
        - one of `"SaaS"`, `"Cloud"` · example: `"SaaS"`
      - `type` (`ListFindings.response.200.result.finding.category.type`; string, required) — The type of the finding category.
        - one of `"Content"`, `"Posture"` · example: `"Content"`
    - `id` (`ListFindings.response.200.result.finding.id`; string, required) — The unique identifier of the finding.
      - format: `uuid` · example: `"a20895dd-9c3b-43bd-a608-71c98c6c2d94"`
    - `name` (`ListFindings.response.200.result.finding.name`; string, required) — The name of the finding.
      - example: `"Slack File Publicly Accessible"`
    - `severity` (`ListFindings.response.200.result.finding.severity`; string, required) — Default severity used when no integration-specific severity override exists.
      - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`
    - `vendor` (`ListFindings.response.200.result.finding.vendor`; string, required) — The SaaS/Cloud vendor of the platform with which the finding is associated.
      - example: `"Google Workspace"`
    - `remediation` (`ListFindings.response.200.result.finding.remediation`; object, required, nullable) — Remediation guide information for a finding.
      - `frameworks` (`ListFindings.response.200.result.finding.remediation.frameworks`; array of string, required) — Relevant Compliance Frameworks.
        - example: `["SOC2","ISO27001"]`
      - `guide` (`ListFindings.response.200.result.finding.remediation.guide`; string, required) — Remediation guide text.
        - example: `"To fix this issue, update the file permissions to remove public access."`
      - `id` (`ListFindings.response.200.result.finding.remediation.id`; string, required) — Remediation Id.
        - format: `uuid` · example: `"a20895dd-9c3b-43bd-a608-71c98c6c2d94"`
      - `impact` (`ListFindings.response.200.result.finding.remediation.impact`; string, required) — Description of the potential impact.
        - example: `"Publicly accessible files may expose sensitive information."`
      - `locale` (`ListFindings.response.200.result.finding.remediation.locale`; string, required) — I18N Locale.
        - example: `"en-US"`
      - `threat` (`ListFindings.response.200.result.finding.remediation.threat`; string, required) — Description of the threat.
        - example: `"Data exposure and potential compliance violations."`
    - `applies_to_all_integrations` (`ListFindings.response.200.result.finding.applies_to_all_integrations`; boolean, optional) — Whether this finding type applies to every current and future integration of the vendor.
    - `asset_class` (`ListFindings.response.200.result.finding.asset_class`; string, optional) — Asset class the finding type's policy evaluates.
      - example: `"GoogleWorkspaceFile"`
    - `asset_vendor` (`ListFindings.response.200.result.finding.asset_vendor`; string, optional) — Canonical vendor enum value.
      - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`
    - `created_at` (`ListFindings.response.200.result.finding.created_at`; string, optional) — Timestamp when the finding type was created.
      - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
    - `description` (`ListFindings.response.200.result.finding.description`; string, optional, nullable) — Detailed description of the finding.
      - example: `"This finding indicates that a file in your Slack workspace is publicly accessible."`
    - `expression` (`ListFindings.response.200.result.finding.expression`; string, optional) — Rego expression backing this finding type. For custom finding types, generated package and import declarations are omitted. System expressions are returned unchanged.
    - `integration_ids` (`ListFindings.response.200.result.finding.integration_ids`; array of string, optional) — Integrations this finding type applies to when applies_to_all_integrations is false.
      - format: `uuid` · example: `["550e8400-e29b-41d4-a716-446655440000"]`
    - `match_count` (`ListFindings.response.200.result.finding.match_count`; integer, optional) — Number of currently active finding instances across the account's integrations. Zero when none have been detected.
      - format: `int64` · example: `142`
    - `origin` (`ListFindings.response.200.result.finding.origin`; string, optional) — Whether the finding type is system-managed or customer-created.
      - one of `"system"`, `"custom"`
    - `quarantined` (`ListFindings.response.200.result.finding.quarantined`; boolean, optional) — Whether evaluation of this finding type is suspended by an operator. Present only when true.
    - `updated_at` (`ListFindings.response.200.result.finding.updated_at`; string, optional) — Timestamp when the finding type was last updated.
      - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
    - `version` (`ListFindings.response.200.result.finding.version`; integer, optional) — Current version of the finding type. Incremented on each update.
      - format: `uint32`
  - `id` (`ListFindings.response.200.result.id`; string, required) — Base64 encoded identifier of the security finding.
    - format: `byte` · example: `"MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMDAwMDAwMDAwMDAxOjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMgo="`
  - `ignored` (`ListFindings.response.200.result.ignored`; boolean, required) — Determines if finding is currently ignored.
    - example: `false`
  - `instance_count` (`ListFindings.response.200.result.instance_count`; integer, required) — Number of total (Active or archived) problematic instances identified in the security finding.
    - example: `7`
  - `integration` (`ListFindings.response.200.result.integration`; object, required) — Summary information about an integration.
    - `created` (`ListFindings.response.200.result.integration.created`; string, required) — When entity was created.
      - format: `date-time` · example: `"2021-08-10T20:16:11.851451Z"`
    - `last_hydrated` (`ListFindings.response.200.result.integration.last_hydrated`; string, required) — When were the integration credentials last updated.
      - format: `date-time` · example: `"2025-03-18T17:25:38.697894Z"`
    - `name` (`ListFindings.response.200.result.integration.name`; string, required) — Name of the integration.
      - maxLength: `256` · example: `"Example integration"`
    - `permissions` (`ListFindings.response.200.result.integration.permissions`; array of string, required) — The vendor-specific permissions associated with the integration.
      - example: `["GroupMember.Read.All","Group.Read.All"]`
    - `policy` (`ListFindings.response.200.result.integration.policy`; object, required) — Policy configuration for an integration.
      - example: `{"compliance_level":"standard","dlp_enabled":true,"id":"d647642e-09ac-4b34-8acc-ac30f57adc2c","name":"Google Workspace Standard Policy"}`
      - `client_id` (`ListFindings.response.200.result.integration.policy.client_id`; string, optional, nullable) — OAuth client ID for the policy.
      - `compliance_level` (`ListFindings.response.200.result.integration.policy.compliance_level`; string, optional) — Compliance level for the policy.
        - example: `"standard"`
      - `dlp_enabled` (`ListFindings.response.200.result.integration.policy.dlp_enabled`; boolean, optional) — Whether DLP is enabled for this policy.
        - example: `true`
      - `id` (`ListFindings.response.200.result.integration.policy.id`; string, optional) — Policy identifier.
        - format: `uuid` · example: `"d647642e-09ac-4b34-8acc-ac30f57adc2c"`
      - `link` (`ListFindings.response.200.result.integration.policy.link`; string, optional, nullable) — Link to policy documentation.
        - format: `uri`
      - `name` (`ListFindings.response.200.result.integration.policy.name`; string, optional) — Policy name.
        - example: `"Google Workspace Standard Policy"`
      - `permissions` (`ListFindings.response.200.result.integration.policy.permissions`; array of string, optional) — List of permissions included in the policy.
        - example: `["https://www.googleapis.com/auth/admin.directory.domain.readonly","https://www.googleapis.com/auth/admin.directory.user.readonly"]`
    - `status` (`ListFindings.response.200.result.integration.status`; string, required) — Current status of the integration.
      - example: `"Healthy"`
    - `updated` (`ListFindings.response.200.result.integration.updated`; string, required) — Last entity was updated.
      - format: `date-time` · example: `"2021-08-10T20:16:11.851451Z"`
    - `upgradable` (`ListFindings.response.200.result.integration.upgradable`; boolean, required) — Whether the integrations permissions can be updated.
      - example: `false`
    - `vendor` (`ListFindings.response.200.result.integration.vendor`; object, required) — Information about a vendor/service provider.
      - `description` (`ListFindings.response.200.result.integration.vendor.description`; string, required, nullable) — Detailed information about what kinds of issues are detected for this vendor.
        - example: `"Identify important security issues across your Google Workspace account ranging from shadow IT, misconfigurations, user access, and more."`
      - `display_name` (`ListFindings.response.200.result.integration.vendor.display_name`; string, required) — The display name of the vendor.
        - example: `"Google Workspace"`
      - `id` (`ListFindings.response.200.result.integration.vendor.id`; string, required) — The id of the vendor.
        - example: `"R09PR0xFX1dPUktTUEFDRQ=="`
      - `logo` (`ListFindings.response.200.result.integration.vendor.logo`; string, required) — Logo URL for the vendor.
        - format: `uri` · example: `"https://cdn.vectrix-infra.com/DetectionPack_Logos/GoogleWorkspace/g.png"`
      - `name` (`ListFindings.response.200.result.integration.vendor.name`; string, required) — The name of the vendor.
        - example: `"GOOGLE_WORKSPACE"`
      - `static_logo` (`ListFindings.response.200.result.integration.vendor.static_logo`; string, required) — Static logo URL for the vendor.
        - format: `uri` · example: `"https://onprem.cloudflare.come/DetectionPack_Logos/GoogleWorkspace/g.png"`
      - `zt_enrollments` (`ListFindings.response.200.result.integration.vendor.zt_enrollments`; array of string, required) — The vendor's compatible Zero Trust products.
        - example: `["casb"]`
      - `policies` (`ListFindings.response.200.result.integration.vendor.policies`; array of object, optional) — The policies related to the vendor.
        - example: `[]`
    - `zt_enrollments` (`ListFindings.response.200.result.integration.zt_enrollments`; array of object, required) — Zero Trust products associated with this integration.
      - `description` (`ListFindings.response.200.result.integration.zt_enrollments.description`; string, optional) — Brief description of the Zero Trust Product.
        - example: `"example"`
      - `display_name` (`ListFindings.response.200.result.integration.zt_enrollments.display_name`; string, optional) — The verbose name of the Zero Trust Product.
        - example: `"Cloud Access Security Broker"`
      - `enabled` (`ListFindings.response.200.result.integration.zt_enrollments.enabled`; boolean, optional) — Flag to enable/disable access to the listed integration from the corresponding Cloudflare product.
        - default: `false` · example: `true`
      - `id` (`ListFindings.response.200.result.integration.zt_enrollments.id`; string, optional) — The internal identifier of the Zero Trust Product.
        - example: `"casb"`
    - `credential_health_status` (`ListFindings.response.200.result.integration.credential_health_status`; string, optional) — Health status of integration credentials.
      - one of `"Initializing"`, `"Healthy"`, `"Unhealthy"` · example: `"Healthy"`
    - `credentials_expiry` (`ListFindings.response.200.result.integration.credentials_expiry`; string, optional, nullable) — The date and time when the integration credentials will expire.
      - format: `date-time` · example: `"2025-03-18T17:25:38.697902Z"`
    - `id` (`ListFindings.response.200.result.integration.id`; string, optional) — Integration ID.
      - format: `uuid` · example: `"c416bc38-75dc-425f-ae25-c37b5df5c37f"`
    - `is_paused` (`ListFindings.response.200.result.integration.is_paused`; boolean, optional) — Whether the given integration is paused by the user.
      - default: `false` · example: `false`
    - `upgrade_dismissed` (`ListFindings.response.200.result.integration.upgrade_dismissed`; boolean, optional) — UI State as to whether a potential permissions upgrade has been dismissed.
      - default: `false` · example: `false`
  - `latest_affliction_date` (`ListFindings.response.200.result.latest_affliction_date`; string, required) — Timestamp of the latest affliction date of an active finding.
    - format: `date-time` · example: `"2025-03-18T17:25:38.700131Z"`
  - `severity_override` (`ListFindings.response.200.result.severity_override`; object, optional) — Override information for finding severity.
    - example: `{"created_by":"1234","severity":"Critical"}`
    - `created_by` (`ListFindings.response.200.result.severity_override.created_by`; string, required) — User ID who created the override.
      - example: `"1234"`
    - `severity` (`ListFindings.response.200.result.severity_override.severity`; string, required) — The severity level of a finding.
      - one of `"Critical"`, `"High"`, `"Medium"`, `"Low"` · example: `"High"`

### 400

Bad Request: Invalid parameters

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListFindings.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.400.errors.source`; object, optional)
    - `pointer` (`ListFindings.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindings.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.400.messages.source`; object, optional)
    - `pointer` (`ListFindings.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListFindings.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`ListFindings.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.401.errors.source`; object, optional)
    - `pointer` (`ListFindings.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindings.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.401.messages.source`; object, optional)
    - `pointer` (`ListFindings.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListFindings.response.401.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`ListFindings.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.403.errors.source`; object, optional)
    - `pointer` (`ListFindings.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindings.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.403.messages.source`; object, optional)
    - `pointer` (`ListFindings.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListFindings.response.403.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`ListFindings.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListFindings.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.429.errors.source`; object, optional)
    - `pointer` (`ListFindings.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListFindings.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListFindings.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListFindings.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListFindings.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListFindings.response.429.messages.source`; object, optional)
    - `pointer` (`ListFindings.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListFindings.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/findings/methods/list/index.md
