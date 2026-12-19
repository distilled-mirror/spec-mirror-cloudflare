---
title: "List integrations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List integrations

Path: API Reference › Zero Trust › CASB › Integrations

`GET /accounts/{account_id}/one/integrations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/integrations`

Returns a paginated list of integrations for the account.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`list_integrations_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `application` (`list_integrations_v2.query.application`; string, optional) — Filter by application/vendor (e.g., GOOGLE_WORKSPACE, MICROSOFT_INTERNAL).
- `direction` (`list_integrations_v2.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"`
- `dlp_enabled` (`list_integrations_v2.query.dlp_enabled`; boolean, optional) — Filter by DLP enabled status (true/false).
- `order` (`list_integrations_v2.query.order`; string, optional) — Field to order results by.
  - one of `"application"`, `"created"`, `"name"`, `"status"`
- `page` (`list_integrations_v2.query.page`; integer, optional) — Page number within the paginated result set.
- `page_size` (`list_integrations_v2.query.page_size`; integer, optional) — Number of results per page.
- `search` (`list_integrations_v2.query.search`; string, optional) — Search integrations by name or application.
- `status` (`list_integrations_v2.query.status`; string, optional) — Filter by integration status.
  - one of `"Healthy"`, `"Initializing"`, `"Offline"`, `"Unhealthy"`
- `use_cases` (`list_integrations_v2.query.use_cases`; string, optional) — Filter by enabled use cases (e.g., casb, ces). Matches integrations enrolled in any of the specified values. Can be specified multiple times.

## Code samples

### cf CLI

```cf
cf zero-trust casb integrations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/integrations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const integrationListResponse of client.zeroTrust.casb.integrations.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(integrationListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.integrations.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  page, err := client.ZeroTrust.Casb.Integrations.List(context.TODO(), zero_trust.CasbIntegrationListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_casb_integration" "example_zero_trust_casb_integration" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "id"
}

data "cloudflare_zero_trust_casb_integrations" "example_zero_trust_casb_integrations" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  application = "application"
  direction = "asc"
  dlp_enabled = true
  order = "application"
  page = 0
  page_size = 0
  search = "search"
  status = "Healthy"
  use_cases = "use_cases"
}
```

## Responses

### 200

List of integrations.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "application": {
        "category": "Productivity",
        "display_name": "Google Workspace",
        "logo": "https://dash.cloudflare.com/v2/static/google_workspace.png"
      },
      "auth_method": {
        "display_name": "Google Domain-Wide Delegation Service Account",
        "id": "google_domain_wide_delegation_service_account"
      },
      "can_remediate": true,
      "config": {},
      "created": "2025-01-15T10:00:00Z",
      "id": "019d2e6a-d995-7185-afbd-4feead9e42ec",
      "is_paused": false,
      "name": "My Google Workspace",
      "status": "Healthy",
      "updated": "2025-04-10T08:30:00Z",
      "use_cases": [
        "casb"
      ]
    }
  ],
  "result_info": {
    "count": 1,
    "next": null,
    "page": 1,
    "per_page": 10,
    "previous": null,
    "total_count": 1
  },
  "success": true
}
```

- `errors` (`list_integrations_v2.response.200.errors`; array of object, required) — List of errors.
  - default: `[]`
- `messages` (`list_integrations_v2.response.200.messages`; array of string, required) — List of messages.
  - default: `[]`
- `result` (`list_integrations_v2.response.200.result`; array of object, required) — List of items.
  - `application` (`list_integrations_v2.response.200.result.application`; map of string, required)
  - `auth_method` (`list_integrations_v2.response.200.result.auth_method`; object, required, nullable) — The integration's authentication method.
    - `display_name` (`list_integrations_v2.response.200.result.auth_method.display_name`; string, required)
    - `id` (`list_integrations_v2.response.200.result.auth_method.id`; string, required)
  - `can_remediate` (`list_integrations_v2.response.200.result.can_remediate`; boolean, required) — Whether the integration has auto remediation enabled, so a user can remediate findings.
  - `config` (`list_integrations_v2.response.200.result.config`; object, required) — Vendor-specific integration configuration.
    - `gitlab` (`list_integrations_v2.response.200.result.config.gitlab`; object, optional) — GitLab-specific configuration. Present only for GitLab integrations.
      - `groups` (`list_integrations_v2.response.200.result.config.gitlab.groups`; array of object, required) — Selected top-level GitLab groups.
        - `display_name` (`list_integrations_v2.response.200.result.config.gitlab.groups.display_name`; string, required) — Human-readable GitLab resource name.
        - `id` (`list_integrations_v2.response.200.result.config.gitlab.groups.id`; string, required) — GitLab resource ID as a string-encoded positive integer.
          - pattern: `^[1-9][0-9]*$`
        - `path` (`list_integrations_v2.response.200.result.config.gitlab.groups.path`; string, required) — Full GitLab resource path.
        - `uri` (`list_integrations_v2.response.200.result.config.gitlab.groups.uri`; string, required) — URI of the GitLab resource page.
          - format: `uri`
      - `projects` (`list_integrations_v2.response.200.result.config.gitlab.projects`; array of object, required) — Selected GitLab projects.
        - `display_name` (`list_integrations_v2.response.200.result.config.gitlab.projects.display_name`; string, required) — Human-readable GitLab resource name.
        - `id` (`list_integrations_v2.response.200.result.config.gitlab.projects.id`; string, required) — GitLab resource ID as a string-encoded positive integer.
          - pattern: `^[1-9][0-9]*$`
        - `path` (`list_integrations_v2.response.200.result.config.gitlab.projects.path`; string, required) — Full GitLab resource path.
        - `uri` (`list_integrations_v2.response.200.result.config.gitlab.projects.uri`; string, required) — URI of the GitLab resource page.
          - format: `uri`
  - `created` (`list_integrations_v2.response.200.result.created`; string, required) — When the integration was created.
    - format: `date-time`
  - `id` (`list_integrations_v2.response.200.result.id`; string, required) — Integration ID.
    - format: `uuid`
  - `is_paused` (`list_integrations_v2.response.200.result.is_paused`; boolean, required) — Whether the user paused the integration.
  - `name` (`list_integrations_v2.response.200.result.name`; string, required) — Name of the integration.
  - `status` (`list_integrations_v2.response.200.result.status`; string, required) — Integration status.
  - `updated` (`list_integrations_v2.response.200.result.updated`; string, required) — When the integration was last updated.
    - format: `date-time`
  - `use_cases` (`list_integrations_v2.response.200.result.use_cases`; array of string, required) — Use cases enabled for the integration.
- `result_info` (`list_integrations_v2.response.200.result_info`; object, required) — Pagination metadata.
  - `count` (`list_integrations_v2.response.200.result_info.count`; integer, optional) — Number of items in current page.
  - `next` (`list_integrations_v2.response.200.result_info.next`; string, optional, nullable) — URL for next page.
    - format: `uri`
  - `page` (`list_integrations_v2.response.200.result_info.page`; integer, optional) — Current page number.
  - `per_page` (`list_integrations_v2.response.200.result_info.per_page`; integer, optional) — Number of items per page.
  - `previous` (`list_integrations_v2.response.200.result_info.previous`; string, optional, nullable) — URL for previous page.
    - format: `uri`
  - `total_count` (`list_integrations_v2.response.200.result_info.total_count`; integer, optional) — Total number of items.
- `success` (`list_integrations_v2.response.200.success`; boolean, required) — Whether the request succeeded.

### 400

Invalid request.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/integrations/methods/list/index.md
