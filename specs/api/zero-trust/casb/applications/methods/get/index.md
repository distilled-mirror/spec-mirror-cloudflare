---
title: "Get application details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get application details

Path: API Reference › Zero Trust › CASB › Applications

`GET /accounts/{account_id}/one/applications/{application_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/applications/{application_id}`

Returns full application details including auth methods, use cases, and permissions.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_application_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `application_id` (`get_application_v2.path.application_id`; string, required) — Application/vendor identifier.
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"`

## Query parameters

- `environment` (`get_application_v2.query.environment`; string, optional) — Environment to request (standard, fedramp). The result follows the account's FedRAMP entitlement: FedRAMP-enabled accounts always receive FedRAMP applications and other accounts receive standard applications. Any other non-empty value returns 400.
  - one of `"fedramp"`, `"standard"`

## Code samples

### cf CLI

```cf
cf zero-trust casb applications get <application-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/applications/$APPLICATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const application = await client.zeroTrust.casb.applications.get('ANTHROPIC', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(application.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
application = client.zero_trust.casb.applications.get(
    application_id="ANTHROPIC",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(application.id)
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
  application, err := client.ZeroTrust.Casb.Applications.Get(
    context.TODO(),
    zero_trust.CasbApplicationGetParamsApplicationIDAnthropic,
    zero_trust.CasbApplicationGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", application.ID)
}

```

## Responses

### 200

Application details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "auth_methods": [
      {
        "display_name": "OAuth 2.0 Admin Consent",
        "id": "oauth2",
        "is_default": true,
        "supported_environments": [
          "standard",
          "fedramp"
        ]
      }
    ],
    "category": "Productivity",
    "description": "Monitor OneDrive, SharePoint, Teams, and Outlook.",
    "display_name": "Microsoft",
    "dlp_enabled": true,
    "id": "MICROSOFT_INTERNAL",
    "instructions": "You'll need a Microsoft 365 admin account with Global Admin or Application Admin role.",
    "logo": "https://dash.cloudflare.com/v2/static/microsoft_internal.svg",
    "use_cases": [
      {
        "base_scopes": [
          {
            "display_name": "Read all users' full profiles",
            "scope": "User.Read.All",
            "severity": "high"
          },
          {
            "display_name": "Read all files",
            "scope": "Files.Read.All",
            "severity": "high"
          }
        ],
        "description": "Discover and secure SaaS applications",
        "display_name": "Cloud Access Security Broker",
        "features": [
          {
            "description": "Automatically remediate security issues",
            "display_name": "Auto Remediation",
            "id": "auto_remediation",
            "scopes": [
              {
                "display_name": "Read and write all files",
                "scope": "Files.ReadWrite.All",
                "severity": "critical"
              }
            ]
          }
        ],
        "id": "casb"
      }
    ]
  },
  "success": true
}
```

- `result` (`get_application_v2.response.200.result`; object, required) — The requested item.
  - `auth_methods` (`get_application_v2.response.200.result.auth_methods`; array of object, required) — Available authentication methods.
    - `display_name` (`get_application_v2.response.200.result.auth_methods.display_name`; string, required) — Human-readable auth method name.
    - `id` (`get_application_v2.response.200.result.auth_methods.id`; string, required) — Auth method identifier.
    - `is_default` (`get_application_v2.response.200.result.auth_methods.is_default`; boolean, required) — Whether this is the default auth method.
    - `supported_environments` (`get_application_v2.response.200.result.auth_methods.supported_environments`; array of string, required) — Environments this auth method supports.
  - `category` (`get_application_v2.response.200.result.category`; string, required) — Vendor category.
  - `description` (`get_application_v2.response.200.result.description`; string, required) — Brief description.
  - `display_name` (`get_application_v2.response.200.result.display_name`; string, required) — Human-readable vendor name.
  - `dlp_enabled` (`get_application_v2.response.200.result.dlp_enabled`; boolean, required) — Whether DLP scanning is supported.
  - `id` (`get_application_v2.response.200.result.id`; string, required) — Vendor identifier. * `ANTHROPIC` - ANTHROPIC * `AWS` - AWS * `BITBUCKET` - BITBUCKET * `BOX` - BOX * `CONFLUENCE` - CONFLUENCE * `DROPBOX` - DROPBOX * `GITHUB` - GITHUB * `GOOGLE_CLOUD_PLATFORM` - GOOGLE_CLOUD_PLATFORM * `GOOGLE_WORKSPACE` - GOOGLE_WORKSPACE * `JIRA` - JIRA * `MICROSOFT_INTERNAL` - MICROSOFT_INTERNAL * `OPENAI` - OPENAI * `SALESFORCE` - SALESFORCE * `SERVICENOW` - SERVICENOW * `SLACK` - SLACK * `ZOOM` - ZOOM
    - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"`
  - `instructions` (`get_application_v2.response.200.result.instructions`; string, required, nullable) — Setup instructions for the user.
  - `logo` (`get_application_v2.response.200.result.logo`; string, required, nullable) — Logo path.
  - `use_cases` (`get_application_v2.response.200.result.use_cases`; array of object, required) — Use cases with full scope details.
    - `base_scopes` (`get_application_v2.response.200.result.use_cases.base_scopes`; array of object, required) — Scopes always required for this use case.
      - `display_name` (`get_application_v2.response.200.result.use_cases.base_scopes.display_name`; string, required) — Human-readable permission name.
      - `scope` (`get_application_v2.response.200.result.use_cases.base_scopes.scope`; string, required) — Vendor-native scope identifier.
      - `severity` (`get_application_v2.response.200.result.use_cases.base_scopes.severity`; string, required) — Permission sensitivity level. * `low` - low * `medium` - medium * `high` - high * `critical` - critical
        - one of `"low"`, `"medium"`, `"high"`, `"critical"`
    - `description` (`get_application_v2.response.200.result.use_cases.description`; string, required) — Use case description.
    - `display_name` (`get_application_v2.response.200.result.use_cases.display_name`; string, required) — Human-readable use case name.
    - `features` (`get_application_v2.response.200.result.use_cases.features`; array of object, required) — Optional features with extra scopes.
      - `description` (`get_application_v2.response.200.result.use_cases.features.description`; string, required) — Feature description.
      - `display_name` (`get_application_v2.response.200.result.use_cases.features.display_name`; string, required) — Human-readable feature name.
      - `id` (`get_application_v2.response.200.result.use_cases.features.id`; string, required) — Feature identifier.
      - `scopes` (`get_application_v2.response.200.result.use_cases.features.scopes`; array of object, required) — Additional scopes when feature is enabled.
        - `display_name` (`get_application_v2.response.200.result.use_cases.features.scopes.display_name`; string, required) — Human-readable permission name.
        - `scope` (`get_application_v2.response.200.result.use_cases.features.scopes.scope`; string, required) — Vendor-native scope identifier.
        - `severity` (`get_application_v2.response.200.result.use_cases.features.scopes.severity`; string, required) — Permission sensitivity level. * `low` - low * `medium` - medium * `high` - high * `critical` - critical
          - one of `"low"`, `"medium"`, `"high"`, `"critical"`
    - `id` (`get_application_v2.response.200.result.use_cases.id`; string, required) — Use case identifier.
- `success` (`get_application_v2.response.200.success`; boolean, required) — Whether the request succeeded.
- `errors` (`get_application_v2.response.200.errors`; array of object, optional) — List of errors.
  - default: `[]`
- `messages` (`get_application_v2.response.200.messages`; array of string, optional) — List of messages.
  - default: `[]`

### 400

Invalid environment.

### 404

Application not found.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/applications/methods/get/index.md
