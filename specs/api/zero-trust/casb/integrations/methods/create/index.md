---
title: "Create integration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create integration

Path: API Reference › Zero Trust › CASB › Integrations

`POST /accounts/{account_id}/one/integrations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/integrations`

Creates a new integration for the specified application. For other auth methods, use `GET /v2/applications/{application_id}/credential-guide` to see the required credential structure and example payloads for each vendor.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`create_integration_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body (application/json)

_Required._

- `application` (`create_integration_v2.application`; string, required) — Vendor/application slug (e.g., GOOGLE_WORKSPACE). * `ANTHROPIC` - ANTHROPIC * `AWS` - AWS * `BITBUCKET` - BITBUCKET * `BOX` - BOX * `CONFLUENCE` - CONFLUENCE * `DROPBOX` - DROPBOX * `GITHUB` - GITHUB * `GOOGLE_CLOUD_PLATFORM` - GOOGLE_CLOUD_PLATFORM * `GOOGLE_WORKSPACE` - GOOGLE_WORKSPACE * `JIRA` - JIRA * `MICROSOFT_INTERNAL` - MICROSOFT_INTERNAL * `OPENAI` - OPENAI * `SALESFORCE` - SALESFORCE * `SERVICENOW` - SERVICENOW * `SLACK` - SLACK * `ZOOM` - ZOOM
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"`
- `credentials` (`create_integration_v2.credentials`; object, required) — Credentials for the integration.
- `name` (`create_integration_v2.name`; string, required) — Name of the integration.
  - maxLength: `256` · minLength: `1`
- `use_cases` (`create_integration_v2.use_cases`; array of string, required) — List of use case or feature slugs to enroll. At least one use case (casb, ces) is required; auto_remediation may be added alongside casb (e.g., ['casb', 'ces', 'auto_remediation']).
  - one of `"casb"`, `"ces"`, `"auto_remediation"`
- `auth_method` (`create_integration_v2.auth_method`; string, optional, nullable) — Authentication method slug (uses default if omitted).
  - minLength: `1`
- `dlp_profiles` (`create_integration_v2.dlp_profiles`; array of string, optional) — List of DLP profile IDs to associate.
  - format: `uuid`
- `permissions` (`create_integration_v2.permissions`; array of string, optional) — List of permission scopes (uses policy defaults if empty).
  - minLength: `1`

## Example requests

### Example integration create request

```json
{
  "application": "GOOGLE_WORKSPACE",
  "auth_method": "service_account",
  "credentials": {
    "admin_email": "admin@corp.com"
  },
  "dlp_profiles": [
    "e91a2360-da51-4fdf-9711-bcdecd462614"
  ],
  "name": "My Google Workspace",
  "permissions": [
    "https://www.googleapis.com/auth/drive.readonly"
  ],
  "use_cases": [
    "casb",
    "ces"
  ]
}
```

## Request body (text/plain;charset=UTF-8)

- `application` (`create_integration_v2.text-plain-charset-utf-8.application`; string, required) — Vendor/application slug (e.g., GOOGLE_WORKSPACE). * `ANTHROPIC` - ANTHROPIC * `AWS` - AWS * `BITBUCKET` - BITBUCKET * `BOX` - BOX * `CONFLUENCE` - CONFLUENCE * `DROPBOX` - DROPBOX * `GITHUB` - GITHUB * `GOOGLE_CLOUD_PLATFORM` - GOOGLE_CLOUD_PLATFORM * `GOOGLE_WORKSPACE` - GOOGLE_WORKSPACE * `JIRA` - JIRA * `MICROSOFT_INTERNAL` - MICROSOFT_INTERNAL * `OPENAI` - OPENAI * `SALESFORCE` - SALESFORCE * `SERVICENOW` - SERVICENOW * `SLACK` - SLACK * `ZOOM` - ZOOM
  - one of `"ANTHROPIC"`, `"AWS"`, `"BITBUCKET"`, `"BOX"`, `"CONFLUENCE"`, `"DROPBOX"`, `"GITHUB"`, `"GOOGLE_CLOUD_PLATFORM"`, `"GOOGLE_WORKSPACE"`, `"JIRA"`, `"MICROSOFT_INTERNAL"`, `"OPENAI"`, `"SALESFORCE"`, `"SERVICENOW"`, `"SLACK"`, `"ZOOM"`
- `credentials` (`create_integration_v2.text-plain-charset-utf-8.credentials`; object, required) — Credentials for the integration.
- `name` (`create_integration_v2.text-plain-charset-utf-8.name`; string, required) — Name of the integration.
  - maxLength: `256` · minLength: `1`
- `use_cases` (`create_integration_v2.text-plain-charset-utf-8.use_cases`; array of string, required) — List of use case or feature slugs to enroll. At least one use case (casb, ces) is required; auto_remediation may be added alongside casb (e.g., ['casb', 'ces', 'auto_remediation']).
  - one of `"casb"`, `"ces"`, `"auto_remediation"`
- `auth_method` (`create_integration_v2.text-plain-charset-utf-8.auth_method`; string, optional, nullable) — Authentication method slug (uses default if omitted).
  - minLength: `1`
- `dlp_profiles` (`create_integration_v2.text-plain-charset-utf-8.dlp_profiles`; array of string, optional) — List of DLP profile IDs to associate.
  - format: `uuid`
- `permissions` (`create_integration_v2.text-plain-charset-utf-8.permissions`; array of string, optional) — List of permission scopes (uses policy defaults if empty).
  - minLength: `1`

### Example

```text
{
  "application": "ANTHROPIC",
  "auth_method": "string",
  "credentials": {},
  "dlp_profiles": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "name": "string",
  "permissions": [
    "string"
  ],
  "use_cases": [
    "casb"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb integrations create \
    --application <application> \
    --credentials <credentials> \
    --name <name> \
    --use-cases <use-cases>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/integrations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"application":"GOOGLE_WORKSPACE","auth_method":"service_account","credentials":{"admin_email":"admin@corp.com"},"dlp_profiles":["e91a2360-da51-4fdf-9711-bcdecd462614"],"name":"My Google Workspace","permissions":["https://www.googleapis.com/auth/drive.readonly"],"use_cases":["casb","ces"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.casb.integrations.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  application: 'GOOGLE_WORKSPACE',
  credentials: { admin_email: 'admin@corp.com' },
  name: 'My Google Workspace',
  use_cases: ['casb', 'ces'],
  auth_method: 'service_account',
  dlp_profiles: ['e91a2360-da51-4fdf-9711-bcdecd462614'],
  permissions: ['https://www.googleapis.com/auth/drive.readonly'],
});

console.log(integration.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
integration = client.zero_trust.casb.integrations.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    application="GOOGLE_WORKSPACE",
    credentials={
        "admin_email": "admin@corp.com"
    },
    name="My Google Workspace",
    use_cases=["casb", "ces"],
    auth_method="service_account",
    dlp_profiles=["e91a2360-da51-4fdf-9711-bcdecd462614"],
    permissions=["https://www.googleapis.com/auth/drive.readonly"],
)
print(integration.id)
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
  integration, err := client.ZeroTrust.Casb.Integrations.New(context.TODO(), zero_trust.CasbIntegrationNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Application: cloudflare.F(zero_trust.CasbIntegrationNewParamsApplicationGoogleWorkspace),
    Credentials: cloudflare.F(map[string]interface{}{
    "admin_email": "admin@corp.com",
    }),
    Name: cloudflare.F("My Google Workspace"),
    UseCases: cloudflare.F([]zero_trust.CasbIntegrationNewParamsUseCase{zero_trust.CasbIntegrationNewParamsUseCaseCasb, zero_trust.CasbIntegrationNewParamsUseCaseCes}),
    AuthMethod: cloudflare.F("service_account"),
    DLPProfiles: cloudflare.F([]string{"e91a2360-da51-4fdf-9711-bcdecd462614"}),
    Permissions: cloudflare.F([]string{"https://www.googleapis.com/auth/drive.readonly"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", integration.ID)
}

```

### Terraform

```terraform
# Exactly one vendor and exactly one authentication method must be configured.
#
# Confidential arguments (API keys, service account keys) are write-only:
# Terraform sends them to the provider but does not store them directly in state.
# Only a secure digest is stored so Terraform can detect secret rotation. Rotating
# a secret updates the integration in place; it does not recreate it.
#
# Non-confidential arguments are stored in state and diffed normally.
#
# Changing the vendor or the authentication method does force the integration to
# be recreated, because the update API cannot change either one.
#
# Write-only arguments require Terraform 1.11 or later, and may be fed from
# ephemeral resources so the secret never touches disk.

resource "cloudflare_zero_trust_casb_integration" "google_cloud_platform" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name       = "My Google Cloud Platform integration"
  paused     = false

  google_cloud_platform = {
    google_cloud_platform_service_account = {
      service_account_key_json = file("service-account-key.json")
    }
  }
}

resource "cloudflare_zero_trust_casb_integration" "google_workspace" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name       = "My Google Workspace integration"
  paused     = false

  google_workspace = {
    google_domain_wide_delegation_service_account = {
      service_account_key_json = file("service-account-key.json")
      administrator_email      = "admin@example.com"
    }
  }
}

resource "cloudflare_zero_trust_casb_integration" "anthropic" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name       = "My Anthropic integration"
  paused     = false

  anthropic = {
    # One of anthropic_admin_api_key, anthropic_workspace_api_key or
    # anthropic_compliance_api_key.
    anthropic_admin_api_key = {
      api_key = var.anthropic_admin_api_key

      # Optional: auto-extracted from the key when omitted.
      tenant_id = "org_01234567-89ab-cdef-0123-456789abcdef"
    }
  }
}

resource "cloudflare_zero_trust_casb_integration" "openai" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name       = "My OpenAI integration"
  paused     = false

  # Also enrol the integration in continuous evaluation and let it remediate
  # findings automatically. Defaults to ["casb"] when omitted.
  use_cases = ["casb", "ces", "auto_remediation"]

  openai = {
    # chatgpt_compliance_api_key requires an OpenAI Enterprise plan.
    chatgpt_standard_api_key = {
      admin_api_key   = var.openai_admin_api_key
      organization_id = "org-abc123"

      # Optional: only needed for DLP scanning.
      project_api_key = var.openai_project_api_key
      project_id      = "proj_abc123"
    }
  }
}

resource "cloudflare_zero_trust_casb_integration" "aws" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name       = "My AWS integration"
  paused     = false

  aws = {
    # Nothing here is confidential: the external ID is useless without
    # Cloudflare's AWS principal, so no secrets_digest is needed to track it.
    aws_iam_role = {
      role_arn    = "arn:aws:iam::123456789012:role/Cloudflare_DSPM_Auditor"
      external_id = var.aws_external_id
    }
  }
}

# Before creating a Box integration, add the Cloudflare CASB application to
# your Box account:
#
# 1. Sign in to the Box Admin Console with Admin permission.
# 2. Open Integrations > Platform Apps Manager and select Server Authentication Apps.
# 3. Click Add Platform App and enter the Cloudflare CASB client ID:
#    puaghckpy0578r8p6f3g0rf860unup4r
# 4. In Accounts & Billing, copy the Enterprise ID and use it below.
#
# For details, refer to:
# https://developer.box.com/guides/authorization/platform-app-approval/#as-an-admin
resource "cloudflare_zero_trust_casb_integration" "box" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name       = "My Box integration"
  paused     = false

  # Restrict DLP scanning to specific profiles. Omit to let Cloudflare assign
  # the account defaults.
  dlp_profiles = ["b0d1e2f3-4567-89ab-cdef-0123456789ab"]

  box = {
    box_server_authentication = {
      enterprise_id = "1234567"
    }
  }
}

# Import an existing cloudflare_zero_trust_casb_integration:
# Define the resource with its vendor, authentication method, and credentials before importing.
# terraform import cloudflare_zero_trust_casb_integration.example '<account_id>/<id>'
```

## Responses

### 201

Integration created successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "application": {
      "category": "Productivity",
      "display_name": "Google Workspace",
      "logo": "https://dash.cloudflare.com/v2/static/google_workspace.png"
    },
    "auth_method": {
      "display_name": "OAuth 2.0",
      "id": "oauth"
    },
    "authorization_link": {
      "components": {
        "client_id": "abc",
        "instance_name": "example"
      },
      "link": "https://example.cloudflare.com/authorize"
    },
    "can_remediate": true,
    "config": {},
    "created": "2025-01-01T00:00:00Z",
    "credentials_expiry": "2026-01-01T00:00:00Z",
    "dlp_profiles": [
      "e91a2360-da51-4fdf-9711-bcdecd462614"
    ],
    "health_details": [],
    "id": "019d2e6a-d995-7185-afbd-4feead9e42ec",
    "is_paused": false,
    "last_hydrated": "2025-04-10T08:30:00Z",
    "name": "My Google Workspace",
    "status": "Healthy",
    "updated": "2025-04-10T08:30:00Z",
    "use_cases": [
      {
        "description": "Discover and secure SaaS applications",
        "features": [
          {
            "description": "Automatically remediate security issues (requires write permissions)",
            "id": "auto_remediation",
            "is_enabled": true,
            "name": "Auto Remediation",
            "permissions": [
              {
                "display_name": "Manage users",
                "scope": "https://www.googleapis.com/auth/admin.directory.user",
                "status": "granted"
              }
            ]
          }
        ],
        "id": "casb",
        "is_enabled": true,
        "name": "Cloud Access Security Broker",
        "permissions": [
          {
            "display_name": "Drive (Read Only)",
            "scope": "https://www.googleapis.com/auth/drive.readonly",
            "status": "granted"
          },
          {
            "display_name": "Gmail (Read Only)",
            "scope": "https://www.googleapis.com/auth/gmail.readonly",
            "status": "missing"
          }
        ]
      },
      {
        "description": "Protect against email-based threats",
        "features": [],
        "id": "ces",
        "is_enabled": false,
        "name": "Cloud Email Security",
        "permissions": []
      }
    ]
  },
  "success": true
}
```

- `result` (`create_integration_v2.response.201.result`; object, required) — The requested item.
  - `application` (`create_integration_v2.response.201.result.application`; map of string, required)
  - `auth_method` (`create_integration_v2.response.201.result.auth_method`; map of string, required, nullable) — The integration's authentication method.
  - `authorization_link` (`create_integration_v2.response.201.result.authorization_link`; object, required, nullable) — Authorization link for the integration.
    - `components` (`create_integration_v2.response.201.result.authorization_link.components`; object, required, nullable)
    - `link` (`create_integration_v2.response.201.result.authorization_link.link`; string, required, nullable)
  - `can_remediate` (`create_integration_v2.response.201.result.can_remediate`; boolean, required) — Whether the integration has auto remediation enabled, so a user can remediate findings.
  - `config` (`create_integration_v2.response.201.result.config`; object, required) — Vendor-specific integration configuration.
    - `gitlab` (`create_integration_v2.response.201.result.config.gitlab`; object, optional) — GitLab-specific configuration. Present only for GitLab integrations.
      - `groups` (`create_integration_v2.response.201.result.config.gitlab.groups`; array of object, required) — Selected top-level GitLab groups.
        - `display_name` (`create_integration_v2.response.201.result.config.gitlab.groups.display_name`; string, required) — Human-readable GitLab resource name.
        - `id` (`create_integration_v2.response.201.result.config.gitlab.groups.id`; string, required) — GitLab resource ID as a string-encoded positive integer.
          - pattern: `^[1-9][0-9]*$`
        - `path` (`create_integration_v2.response.201.result.config.gitlab.groups.path`; string, required) — Full GitLab resource path.
        - `uri` (`create_integration_v2.response.201.result.config.gitlab.groups.uri`; string, required) — URI of the GitLab resource page.
          - format: `uri`
      - `projects` (`create_integration_v2.response.201.result.config.gitlab.projects`; array of object, required) — Selected GitLab projects.
        - `display_name` (`create_integration_v2.response.201.result.config.gitlab.projects.display_name`; string, required) — Human-readable GitLab resource name.
        - `id` (`create_integration_v2.response.201.result.config.gitlab.projects.id`; string, required) — GitLab resource ID as a string-encoded positive integer.
          - pattern: `^[1-9][0-9]*$`
        - `path` (`create_integration_v2.response.201.result.config.gitlab.projects.path`; string, required) — Full GitLab resource path.
        - `uri` (`create_integration_v2.response.201.result.config.gitlab.projects.uri`; string, required) — URI of the GitLab resource page.
          - format: `uri`
  - `created` (`create_integration_v2.response.201.result.created`; string, required) — When the integration was created.
    - format: `date-time`
  - `credentials_expiry` (`create_integration_v2.response.201.result.credentials_expiry`; string, required) — Credentials expiry time.
    - format: `date-time`
  - `dlp_profiles` (`create_integration_v2.response.201.result.dlp_profiles`; array of string, required) — DLP Profiles enabled for the integration.
    - format: `uuid`
  - `health_details` (`create_integration_v2.response.201.result.health_details`; array of object, required) — Health details with remediation hints.
  - `id` (`create_integration_v2.response.201.result.id`; string, required) — Integration ID.
    - format: `uuid`
  - `is_paused` (`create_integration_v2.response.201.result.is_paused`; boolean, required) — Whether the user paused the integration.
  - `last_hydrated` (`create_integration_v2.response.201.result.last_hydrated`; string, required) — Last time the integration was hydrated.
    - format: `date-time`
  - `name` (`create_integration_v2.response.201.result.name`; string, required) — Name of the integration.
  - `status` (`create_integration_v2.response.201.result.status`; string, required) — Integration status.
  - `updated` (`create_integration_v2.response.201.result.updated`; string, required) — When the integration was last updated.
    - format: `date-time`
  - `use_cases` (`create_integration_v2.response.201.result.use_cases`; array of object, required) — Use cases enabled for the integration.
- `success` (`create_integration_v2.response.201.success`; boolean, required) — Whether the request succeeded.
- `errors` (`create_integration_v2.response.201.errors`; array of object, optional) — List of errors.
  - default: `[]`
- `messages` (`create_integration_v2.response.201.messages`; array of string, optional) — List of messages.
  - default: `[]`

### 400

Invalid request.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/integrations/methods/create/index.md
