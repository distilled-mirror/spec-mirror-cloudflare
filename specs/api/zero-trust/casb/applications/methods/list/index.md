---
title: "List applications"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List applications

Path: API Reference › Zero Trust › CASB › Applications

`GET /accounts/{account_id}/one/applications`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/applications`

Returns a list of available applications with use cases and permissions.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`list_applications_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `environment` (`list_applications_v2.query.environment`; string, optional) — Environment to request (standard, fedramp). The result follows the account's FedRAMP entitlement: FedRAMP-enabled accounts always receive FedRAMP applications and other accounts receive standard applications. Any other non-empty value returns 400.
  - one of `"fedramp"`, `"standard"`
- `page` (`list_applications_v2.query.page`; integer, optional) — A page number within the paginated result set.
- `page_size` (`list_applications_v2.query.page_size`; integer, optional) — Number of results to return per page.

## Code samples

### cf CLI

```cf
cf zero-trust casb applications list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/applications \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const applicationListResponse of client.zeroTrust.casb.applications.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(applicationListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.applications.list(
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
  page, err := client.ZeroTrust.Casb.Applications.List(context.TODO(), zero_trust.CasbApplicationListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of applications.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "auth_methods": [
        {
          "display_name": "OAuth 2.0 Admin Consent",
          "id": "oauth2_standard"
        }
      ],
      "category": "Productivity",
      "description": "Monitor OneDrive, SharePoint, Teams, and Outlook.",
      "display_name": "Microsoft",
      "dlp_enabled": true,
      "id": "MICROSOFT_INTERNAL",
      "logo": "https://dash.cloudflare.com/v2/static/microsoft_internal.svg",
      "permissions": [
        {
          "display_name": "Read all users' full profiles",
          "scope": "User.Read.All",
          "severity": "high"
        },
        {
          "display_name": "Read all files",
          "scope": "Files.Read.All",
          "severity": "high"
        },
        {
          "display_name": "Read and write mail",
          "scope": "Mail.ReadWrite",
          "severity": "critical"
        }
      ],
      "supported_environments": [
        "standard",
        "fedramp"
      ],
      "use_cases": [
        {
          "display_name": "Cloud Access Security Broker",
          "id": "casb"
        },
        {
          "display_name": "Cloud Email Security",
          "id": "ces"
        }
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

- `errors` (`list_applications_v2.response.200.errors`; array of object, required) — List of errors.
  - default: `[]`
- `messages` (`list_applications_v2.response.200.messages`; array of string, required) — List of messages.
  - default: `[]`
- `result` (`list_applications_v2.response.200.result`; array of object, required) — List of items.
  - `auth_methods` (`list_applications_v2.response.200.result.auth_methods`; array of object, required) — Available auth methods.
    - `display_name` (`list_applications_v2.response.200.result.auth_methods.display_name`; string, required) — Human-readable auth method name.
    - `id` (`list_applications_v2.response.200.result.auth_methods.id`; string, required) — Auth method identifier.
  - `category` (`list_applications_v2.response.200.result.category`; string, required) — Vendor category (e.g. Productivity, AI).
  - `description` (`list_applications_v2.response.200.result.description`; string, required) — Brief description of the integration.
  - `display_name` (`list_applications_v2.response.200.result.display_name`; string, required) — Human-readable vendor name.
  - `dlp_enabled` (`list_applications_v2.response.200.result.dlp_enabled`; boolean, required) — Whether DLP scanning is supported.
  - `id` (`list_applications_v2.response.200.result.id`; string, required) — Vendor identifier (e.g. microsoft_internal, google_workspace). * `ANTHROPIC` - ANTHROPIC * `AWS` - AWS * `BITBUCKET` - BITBUCKET * `BOX` - BOX * `CONFLUENCE` - CONFLUENCE * `DROPBOX` - DROPBOX * `GITHUB` - GITHUB * `GOOGLE_CLOUD_PLATFORM` - GOOGLE_CLOUD_PLATFORM * `GOOGLE_WORKSPACE` - GOOGLE_WORKSPACE * `JIRA` - JIRA * `MICROSOFT_INTERNAL` - MICROSOFT_INTERNAL * `OPENAI` - OPENAI * `SALESFORCE` - SALESFORCE * `SERVICENOW` - SERVICENOW * `SLACK` - SLACK * `ZOOM` - ZOOM
    - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"`
  - `logo` (`list_applications_v2.response.200.result.logo`; string, required, nullable) — Logo path.
  - `permissions` (`list_applications_v2.response.200.result.permissions`; array of object, required) — All permissions with severity.
    - `display_name` (`list_applications_v2.response.200.result.permissions.display_name`; string, required) — Human-readable permission name.
    - `scope` (`list_applications_v2.response.200.result.permissions.scope`; string, required) — Vendor-native scope identifier.
    - `severity` (`list_applications_v2.response.200.result.permissions.severity`; string, required) — Permission sensitivity level. * `low` - low * `medium` - medium * `high` - high * `critical` - critical
      - one of `"low"`, `"medium"`, `"high"`, `"critical"`
  - `supported_environments` (`list_applications_v2.response.200.result.supported_environments`; array of string, required) — Environments this vendor supports (standard, fedramp).
  - `use_cases` (`list_applications_v2.response.200.result.use_cases`; array of object, required) — Supported use cases.
    - `display_name` (`list_applications_v2.response.200.result.use_cases.display_name`; string, required) — Human-readable use case name.
    - `id` (`list_applications_v2.response.200.result.use_cases.id`; string, required) — Use case identifier (e.g. casb, ces).
- `result_info` (`list_applications_v2.response.200.result_info`; object, required) — Pagination metadata.
  - `count` (`list_applications_v2.response.200.result_info.count`; integer, optional) — Number of items in current page.
  - `next` (`list_applications_v2.response.200.result_info.next`; string, optional, nullable) — URL for next page.
    - format: `uri`
  - `page` (`list_applications_v2.response.200.result_info.page`; integer, optional) — Current page number.
  - `per_page` (`list_applications_v2.response.200.result_info.per_page`; integer, optional) — Number of items per page.
  - `previous` (`list_applications_v2.response.200.result_info.previous`; string, optional, nullable) — URL for previous page.
    - format: `uri`
  - `total_count` (`list_applications_v2.response.200.result_info.total_count`; integer, optional) — Total number of items.
- `success` (`list_applications_v2.response.200.success`; boolean, required) — Whether the request succeeded.

### 400

Invalid request.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/applications/methods/list/index.md
