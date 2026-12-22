---
title: "List DLP content findings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List DLP content findings

Path: API Reference › Zero Trust › CASB › Content

`GET /accounts/{account_id}/data-security/posture/content`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/content`

List DLP content findings

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListContentAssets.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Query parameters

- `direction` (`ListContentAssets.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"`
- `dlp_profile_id` (`ListContentAssets.query.dlp_profile_id`; string, optional) — Filter by an DLP profile ID
  - format: `uuid`
- `integration_id` (`ListContentAssets.query.integration_id`; string, optional) — Filter by an integration ID
  - format: `uuid`
- `max_affliction_date` (`ListContentAssets.query.max_affliction_date`; string, optional) — Filter to view findings that occurred on or before the affliction date. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time`
- `min_affliction_date` (`ListContentAssets.query.min_affliction_date`; string, optional) — Filter to view findings that occurred on or after the affliction date. Can be a date-time in ISO 8601 format or an epoch timestamp.
  - format: `date-time`
- `order` (`ListContentAssets.query.order`; string, optional) — Which field to use when ordering content assets.
  - one of `"asset_name"`, `"dlp_profile_count"`, `"integration_name"`, `"latest_affliction_date"`
- `page` (`ListContentAssets.query.page`; integer, optional) — A page number within the paginated result set.
- `per_page` (`ListContentAssets.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`
- `search` (`ListContentAssets.query.search`; string, optional) — A search term.
- `vendor` (`ListContentAssets.query.vendor`; string, optional) — Filter by vendor
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"` · example: `"GOOGLE_WORKSPACE"`

## Code samples

### cf CLI

```cf
cf zero-trust casb content list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/content \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const contentListResponse of client.zeroTrust.casb.posture.content.list({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
})) {
  console.log(contentListResponse.asset_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.content.list(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
page = page.result[0]
print(page.asset_id)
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
  page, err := client.ZeroTrust.Casb.Posture.Content.List(context.TODO(), zero_trust.CasbPostureContentListParams{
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
      "asset_id": "e6910838-4b91-45e9-b2b4-91bb23cb9762",
      "asset_name": "Test Asset Name",
      "dlp_contexts": [
        {
          "created": "2025-03-18T17:25:38.695977Z",
          "deleted": "2025-03-18T17:25:38.695977Z",
          "entry_ids": [
            "21befc68-a297-4090-ac10-17a051b901cd",
            "d6dd1e16-f78c-401a-b564-45c4e44aa467"
          ],
          "id": "7653ff3a-d25e-4c10-8034-3460937c045b",
          "match_context_max_extent": 512,
          "match_context_min_extent": 1,
          "match_context_payload": {},
          "profile_id": "ab20a60b-21f2-4b13-ac98-24dcee27ac0e",
          "updated": "2025-03-18T17:25:38.695977Z"
        }
      ],
      "dlp_profile_count": 2,
      "dlp_profile_ids": [
        "c12f2059-8df4-43f8-9eb9-d27112d92b63",
        "822c051b-0bb4-4747-8929-471a1d506eef"
      ],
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
      "latest_affliction_date": "2024-10-18T19:53:57.626659Z"
    }
  ]
}
```

- `errors` (`ListContentAssets.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListContentAssets.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListContentAssets.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListContentAssets.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListContentAssets.response.200.errors.source`; object, optional)
    - `pointer` (`ListContentAssets.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListContentAssets.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListContentAssets.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListContentAssets.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListContentAssets.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListContentAssets.response.200.messages.source`; object, optional)
    - `pointer` (`ListContentAssets.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `result_info` (`ListContentAssets.response.200.result_info`; object, required) — Pagination and result information.
  - `count` (`ListContentAssets.response.200.result_info.count`; integer, optional) — Total number of results for the requested service.
    - example: `1`
  - `cursor` (`ListContentAssets.response.200.result_info.cursor`; string, optional, nullable) — Cursor for cursor-based pagination.
    - example: `"eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9"`
  - `next` (`ListContentAssets.response.200.result_info.next`; string, optional, nullable) — URL to the next page of results.
    - format: `uri`
  - `page` (`ListContentAssets.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ListContentAssets.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `previous` (`ListContentAssets.response.200.result_info.previous`; string, optional, nullable) — URL to the previous page of results.
    - format: `uri`
  - `total_count` (`ListContentAssets.response.200.result_info.total_count`; integer, optional) — Total results available without any search parameters.
    - example: `2000`
- `success` (`ListContentAssets.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListContentAssets.response.200.result`; array of object, optional) — Array of content asset objects.
  - `asset_id` (`ListContentAssets.response.200.result.asset_id`; string, required) — Unique identifier for the asset.
    - format: `uuid` · example: `"e6910838-4b91-45e9-b2b4-91bb23cb9762"`
  - `asset_name` (`ListContentAssets.response.200.result.asset_name`; string, required) — Name of the asset.
    - example: `"Test Asset Name"`
  - `dlp_contexts` (`ListContentAssets.response.200.result.dlp_contexts`; array of object, required) — DLP context information for this asset.
    - `created` (`ListContentAssets.response.200.result.dlp_contexts.created`; string, required) — When the DLP context was created.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `entry_ids` (`ListContentAssets.response.200.result.dlp_contexts.entry_ids`; array of string, required) — DLP Entry IDs.
      - format: `uuid` · example: `["21befc68-a297-4090-ac10-17a051b901cd","d6dd1e16-f78c-401a-b564-45c4e44aa467"]`
    - `profile_id` (`ListContentAssets.response.200.result.dlp_contexts.profile_id`; string, required) — DLP Profile ID.
      - format: `uuid` · example: `"ab20a60b-21f2-4b13-ac98-24dcee27ac0e"`
    - `updated` (`ListContentAssets.response.200.result.dlp_contexts.updated`; string, required) — When the DLP context was last updated.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `deleted` (`ListContentAssets.response.200.result.dlp_contexts.deleted`; string, optional, nullable) — When the DLP context was deleted.
      - format: `date-time` · example: `"2025-03-18T17:25:38.695977Z"`
    - `id` (`ListContentAssets.response.200.result.dlp_contexts.id`; string, optional) — Unique identifier for the DLP context.
      - format: `uuid` · example: `"7653ff3a-d25e-4c10-8034-3460937c045b"`
    - `match_context_max_extent` (`ListContentAssets.response.200.result.dlp_contexts.match_context_max_extent`; integer, optional, nullable) — DLP Right Boundary of match context.
      - maximum: `2147483647` · minimum: `0` · example: `512`
    - `match_context_min_extent` (`ListContentAssets.response.200.result.dlp_contexts.match_context_min_extent`; integer, optional, nullable) — DLP Left Boundary of match context.
      - maximum: `2147483647` · minimum: `0` · example: `1`
    - `match_context_payload` (`ListContentAssets.response.200.result.dlp_contexts.match_context_payload`; object, optional, nullable) — DLP Match context payload that matched the profile in question.
      - example: `{}`
  - `dlp_profile_count` (`ListContentAssets.response.200.result.dlp_profile_count`; integer, required) — Number of DLP profiles that flagged this asset.
    - example: `2`
  - `dlp_profile_ids` (`ListContentAssets.response.200.result.dlp_profile_ids`; array of string, required) — IDs of DLP profiles that flagged this asset.
    - format: `uuid` · example: `["c12f2059-8df4-43f8-9eb9-d27112d92b63","822c051b-0bb4-4747-8929-471a1d506eef"]`
  - `integration` (`ListContentAssets.response.200.result.integration`; object, required) — Summary information about an integration.
    - `created` (`ListContentAssets.response.200.result.integration.created`; string, required) — When entity was created.
      - format: `date-time` · example: `"2021-08-10T20:16:11.851451Z"`
    - `last_hydrated` (`ListContentAssets.response.200.result.integration.last_hydrated`; string, required) — When were the integration credentials last updated.
      - format: `date-time` · example: `"2025-03-18T17:25:38.697894Z"`
    - `name` (`ListContentAssets.response.200.result.integration.name`; string, required) — Name of the integration.
      - maxLength: `256` · example: `"Example integration"`
    - `permissions` (`ListContentAssets.response.200.result.integration.permissions`; array of string, required) — The vendor-specific permissions associated with the integration.
      - example: `["GroupMember.Read.All","Group.Read.All"]`
    - `policy` (`ListContentAssets.response.200.result.integration.policy`; object, required) — Policy configuration for an integration.
      - example: `{"compliance_level":"standard","dlp_enabled":true,"id":"d647642e-09ac-4b34-8acc-ac30f57adc2c","name":"Google Workspace Standard Policy"}`
      - `client_id` (`ListContentAssets.response.200.result.integration.policy.client_id`; string, optional, nullable) — OAuth client ID for the policy.
      - `compliance_level` (`ListContentAssets.response.200.result.integration.policy.compliance_level`; string, optional) — Compliance level for the policy.
        - example: `"standard"`
      - `dlp_enabled` (`ListContentAssets.response.200.result.integration.policy.dlp_enabled`; boolean, optional) — Whether DLP is enabled for this policy.
        - example: `true`
      - `id` (`ListContentAssets.response.200.result.integration.policy.id`; string, optional) — Policy identifier.
        - format: `uuid` · example: `"d647642e-09ac-4b34-8acc-ac30f57adc2c"`
      - `link` (`ListContentAssets.response.200.result.integration.policy.link`; string, optional, nullable) — Link to policy documentation.
        - format: `uri`
      - `name` (`ListContentAssets.response.200.result.integration.policy.name`; string, optional) — Policy name.
        - example: `"Google Workspace Standard Policy"`
      - `permissions` (`ListContentAssets.response.200.result.integration.policy.permissions`; array of string, optional) — List of permissions included in the policy.
        - example: `["https://www.googleapis.com/auth/admin.directory.domain.readonly","https://www.googleapis.com/auth/admin.directory.user.readonly"]`
    - `status` (`ListContentAssets.response.200.result.integration.status`; string, required) — Current status of the integration.
      - example: `"Healthy"`
    - `updated` (`ListContentAssets.response.200.result.integration.updated`; string, required) — Last entity was updated.
      - format: `date-time` · example: `"2021-08-10T20:16:11.851451Z"`
    - `upgradable` (`ListContentAssets.response.200.result.integration.upgradable`; boolean, required) — Whether the integrations permissions can be updated.
      - example: `false`
    - `vendor` (`ListContentAssets.response.200.result.integration.vendor`; object, required) — Information about a vendor/service provider.
      - `description` (`ListContentAssets.response.200.result.integration.vendor.description`; string, required, nullable) — Detailed information about what kinds of issues are detected for this vendor.
        - example: `"Identify important security issues across your Google Workspace account ranging from shadow IT, misconfigurations, user access, and more."`
      - `display_name` (`ListContentAssets.response.200.result.integration.vendor.display_name`; string, required) — The display name of the vendor.
        - example: `"Google Workspace"`
      - `id` (`ListContentAssets.response.200.result.integration.vendor.id`; string, required) — The id of the vendor.
        - example: `"R09PR0xFX1dPUktTUEFDRQ=="`
      - `logo` (`ListContentAssets.response.200.result.integration.vendor.logo`; string, required) — Logo URL for the vendor.
        - format: `uri` · example: `"https://cdn.vectrix-infra.com/DetectionPack_Logos/GoogleWorkspace/g.png"`
      - `name` (`ListContentAssets.response.200.result.integration.vendor.name`; string, required) — The name of the vendor.
        - example: `"GOOGLE_WORKSPACE"`
      - `static_logo` (`ListContentAssets.response.200.result.integration.vendor.static_logo`; string, required) — Static logo URL for the vendor.
        - format: `uri` · example: `"https://onprem.cloudflare.come/DetectionPack_Logos/GoogleWorkspace/g.png"`
      - `zt_enrollments` (`ListContentAssets.response.200.result.integration.vendor.zt_enrollments`; array of string, required) — The vendor's compatible Zero Trust products.
        - example: `["casb"]`
      - `policies` (`ListContentAssets.response.200.result.integration.vendor.policies`; array of object, optional) — The policies related to the vendor.
        - example: `[]`
    - `zt_enrollments` (`ListContentAssets.response.200.result.integration.zt_enrollments`; array of object, required) — Zero Trust products associated with this integration.
      - `description` (`ListContentAssets.response.200.result.integration.zt_enrollments.description`; string, optional) — Brief description of the Zero Trust Product.
        - example: `"example"`
      - `display_name` (`ListContentAssets.response.200.result.integration.zt_enrollments.display_name`; string, optional) — The verbose name of the Zero Trust Product.
        - example: `"Cloud Access Security Broker"`
      - `enabled` (`ListContentAssets.response.200.result.integration.zt_enrollments.enabled`; boolean, optional) — Flag to enable/disable access to the listed integration from the corresponding Cloudflare product.
        - default: `false` · example: `true`
      - `id` (`ListContentAssets.response.200.result.integration.zt_enrollments.id`; string, optional) — The internal identifier of the Zero Trust Product.
        - example: `"casb"`
    - `credential_health_status` (`ListContentAssets.response.200.result.integration.credential_health_status`; string, optional) — Health status of integration credentials.
      - one of `"Initializing"`, `"Healthy"`, `"Unhealthy"` · example: `"Healthy"`
    - `credentials_expiry` (`ListContentAssets.response.200.result.integration.credentials_expiry`; string, optional, nullable) — The date and time when the integration credentials will expire.
      - format: `date-time` · example: `"2025-03-18T17:25:38.697902Z"`
    - `id` (`ListContentAssets.response.200.result.integration.id`; string, optional) — Integration ID.
      - format: `uuid` · example: `"c416bc38-75dc-425f-ae25-c37b5df5c37f"`
    - `is_paused` (`ListContentAssets.response.200.result.integration.is_paused`; boolean, optional) — Whether the given integration is paused by the user.
      - default: `false` · example: `false`
    - `upgrade_dismissed` (`ListContentAssets.response.200.result.integration.upgrade_dismissed`; boolean, optional) — UI State as to whether a potential permissions upgrade has been dismissed.
      - default: `false` · example: `false`
  - `latest_affliction_date` (`ListContentAssets.response.200.result.latest_affliction_date`; string, required) — Most recent date this asset was flagged.
    - format: `date-time` · example: `"2024-10-18T19:53:57.626659Z"`

### 400

Bad Request: Invalid request parameters

### 429

Too Many Requests: Request was rate limited. May include a
`Retry-After` header.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

Headers:

- `Retry-After` (`ListContentAssets.response.429.header.Retry-After`; string, optional) — Optional. Indicates how many seconds to wait before retrying.

Body:

- `errors` (`ListContentAssets.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListContentAssets.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListContentAssets.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListContentAssets.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListContentAssets.response.429.errors.source`; object, optional)
    - `pointer` (`ListContentAssets.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListContentAssets.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListContentAssets.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListContentAssets.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListContentAssets.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListContentAssets.response.429.messages.source`; object, optional)
    - `pointer` (`ListContentAssets.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListContentAssets.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/content/methods/list/index.md
