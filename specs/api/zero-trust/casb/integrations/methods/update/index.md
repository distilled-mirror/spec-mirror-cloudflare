---
title: "Update integration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update integration

Path: API Reference › Zero Trust › CASB › Integrations

`PATCH /accounts/{account_id}/one/integrations/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/integrations/{id}`

Updates an integration's name, permissions, DLP profiles, use cases, credentials, or GitLab resources.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`update_integration_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`update_integration_v2.path.id`; string, required) — Integration ID.

## Request body (application/json)

- `config` (`update_integration_v2.config`; object, optional) — Vendor-specific integration configuration.
  - `gitlab` (`update_integration_v2.config.gitlab`; object, optional) — GitLab-specific configuration. Accepted only for GitLab integrations.
    - `group_ids` (`update_integration_v2.config.gitlab.group_ids`; array of string, optional) — Selected top-level GitLab group IDs as string-encoded positive integers.
      - maxLength: `255` · minLength: `1` · pattern: `^[1-9][0-9]*$`
    - `project_ids` (`update_integration_v2.config.gitlab.project_ids`; array of string, optional) — Selected GitLab project IDs as string-encoded positive integers.
      - maxLength: `255` · minLength: `1` · pattern: `^[1-9][0-9]*$`
- `credentials` (`update_integration_v2.credentials`; object, optional) — Partial credential fields to merge with existing.
- `dlp_profiles` (`update_integration_v2.dlp_profiles`; array of string, optional) — List of DLP profile IDs to associate with the integration.
  - format: `uuid`
- `name` (`update_integration_v2.name`; string, optional) — Name of the integration.
  - maxLength: `256` · minLength: `1`
- `permissions` (`update_integration_v2.permissions`; array of string, optional) — List of permission scopes granted to the integration.
  - minLength: `1`
- `use_cases` (`update_integration_v2.use_cases`; array of string, optional) — List of use case or feature slugs to enroll (e.g., ['casb', 'ces', 'auto_remediation']).
  - one of `"casb"`, `"ces"`, `"auto_remediation"`

## Example requests

### Example credentials update request

```json
{
  "credentials": {
    "access_token": "new_access_token",
    "refresh_token": "new_refresh_token"
  }
}
```

### Example update integration request

```json
{
  "config": {
    "gitlab": {
      "group_ids": [
        "11"
      ],
      "project_ids": [
        "22"
      ]
    }
  },
  "credentials": {
    "admin_email": "admin@corp.com"
  },
  "dlp_profiles": [
    "e91a2360-da51-4fdf-9711-bcdecd462614"
  ],
  "name": "My Updated Integration",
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

- `config` (`update_integration_v2.text-plain-charset-utf-8.config`; object, optional) — Vendor-specific integration configuration.
  - `gitlab` (`update_integration_v2.text-plain-charset-utf-8.config.gitlab`; object, optional) — GitLab-specific configuration. Accepted only for GitLab integrations.
    - `group_ids` (`update_integration_v2.text-plain-charset-utf-8.config.gitlab.group_ids`; array of string, optional) — Selected top-level GitLab group IDs as string-encoded positive integers.
      - maxLength: `255` · minLength: `1` · pattern: `^[1-9][0-9]*$`
    - `project_ids` (`update_integration_v2.text-plain-charset-utf-8.config.gitlab.project_ids`; array of string, optional) — Selected GitLab project IDs as string-encoded positive integers.
      - maxLength: `255` · minLength: `1` · pattern: `^[1-9][0-9]*$`
- `credentials` (`update_integration_v2.text-plain-charset-utf-8.credentials`; object, optional) — Partial credential fields to merge with existing.
- `dlp_profiles` (`update_integration_v2.text-plain-charset-utf-8.dlp_profiles`; array of string, optional) — List of DLP profile IDs to associate with the integration.
  - format: `uuid`
- `name` (`update_integration_v2.text-plain-charset-utf-8.name`; string, optional) — Name of the integration.
  - maxLength: `256` · minLength: `1`
- `permissions` (`update_integration_v2.text-plain-charset-utf-8.permissions`; array of string, optional) — List of permission scopes granted to the integration.
  - minLength: `1`
- `use_cases` (`update_integration_v2.text-plain-charset-utf-8.use_cases`; array of string, optional) — List of use case or feature slugs to enroll (e.g., ['casb', 'ces', 'auto_remediation']).
  - one of `"casb"`, `"ces"`, `"auto_remediation"`

### Example

```text
{
  "config": {
    "gitlab": {
      "group_ids": [
        "string"
      ],
      "project_ids": [
        "string"
      ]
    }
  },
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
cf zero-trust casb integrations update <id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/integrations/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"credentials":{"access_token":"new_access_token","refresh_token":"new_refresh_token"}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const integration = await client.zeroTrust.casb.integrations.update('id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  credentials: { access_token: 'new_access_token', refresh_token: 'new_refresh_token' },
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
integration = client.zero_trust.casb.integrations.update(
    id="id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    credentials={
        "access_token": "new_access_token",
        "refresh_token": "new_refresh_token",
    },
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
  integration, err := client.ZeroTrust.Casb.Integrations.Update(
    context.TODO(),
    "id",
    zero_trust.CasbIntegrationUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Credentials: cloudflare.F(map[string]interface{}{
      "access_token": "new_access_token",
      "refresh_token": "new_refresh_token",
      }),
    },
  )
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

### 200

Integration updated successfully.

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

- `result` (`update_integration_v2.response.200.result`; object, required) — The requested item.
  - `application` (`update_integration_v2.response.200.result.application`; map of string, required)
  - `auth_method` (`update_integration_v2.response.200.result.auth_method`; map of string, required, nullable) — The integration's authentication method.
  - `authorization_link` (`update_integration_v2.response.200.result.authorization_link`; object, required, nullable) — Authorization link for the integration.
    - `components` (`update_integration_v2.response.200.result.authorization_link.components`; object, required, nullable)
    - `link` (`update_integration_v2.response.200.result.authorization_link.link`; string, required, nullable)
  - `can_remediate` (`update_integration_v2.response.200.result.can_remediate`; boolean, required) — Whether the integration has auto remediation enabled, so a user can remediate findings.
  - `config` (`update_integration_v2.response.200.result.config`; object, required) — Vendor-specific integration configuration.
    - `gitlab` (`update_integration_v2.response.200.result.config.gitlab`; object, optional) — GitLab-specific configuration. Present only for GitLab integrations.
      - `groups` (`update_integration_v2.response.200.result.config.gitlab.groups`; array of object, required) — Selected top-level GitLab groups.
        - `display_name` (`update_integration_v2.response.200.result.config.gitlab.groups.display_name`; string, required) — Human-readable GitLab resource name.
        - `id` (`update_integration_v2.response.200.result.config.gitlab.groups.id`; string, required) — GitLab resource ID as a string-encoded positive integer.
          - pattern: `^[1-9][0-9]*$`
        - `path` (`update_integration_v2.response.200.result.config.gitlab.groups.path`; string, required) — Full GitLab resource path.
        - `uri` (`update_integration_v2.response.200.result.config.gitlab.groups.uri`; string, required) — URI of the GitLab resource page.
          - format: `uri`
      - `projects` (`update_integration_v2.response.200.result.config.gitlab.projects`; array of object, required) — Selected GitLab projects.
        - `display_name` (`update_integration_v2.response.200.result.config.gitlab.projects.display_name`; string, required) — Human-readable GitLab resource name.
        - `id` (`update_integration_v2.response.200.result.config.gitlab.projects.id`; string, required) — GitLab resource ID as a string-encoded positive integer.
          - pattern: `^[1-9][0-9]*$`
        - `path` (`update_integration_v2.response.200.result.config.gitlab.projects.path`; string, required) — Full GitLab resource path.
        - `uri` (`update_integration_v2.response.200.result.config.gitlab.projects.uri`; string, required) — URI of the GitLab resource page.
          - format: `uri`
  - `created` (`update_integration_v2.response.200.result.created`; string, required) — When the integration was created.
    - format: `date-time`
  - `credentials_expiry` (`update_integration_v2.response.200.result.credentials_expiry`; string, required) — Credentials expiry time.
    - format: `date-time`
  - `dlp_profiles` (`update_integration_v2.response.200.result.dlp_profiles`; array of string, required) — DLP Profiles enabled for the integration.
    - format: `uuid`
  - `health_details` (`update_integration_v2.response.200.result.health_details`; array of object, required) — Health details with remediation hints.
  - `id` (`update_integration_v2.response.200.result.id`; string, required) — Integration ID.
    - format: `uuid`
  - `is_paused` (`update_integration_v2.response.200.result.is_paused`; boolean, required) — Whether the user paused the integration.
  - `last_hydrated` (`update_integration_v2.response.200.result.last_hydrated`; string, required) — Last time the integration was hydrated.
    - format: `date-time`
  - `name` (`update_integration_v2.response.200.result.name`; string, required) — Name of the integration.
  - `status` (`update_integration_v2.response.200.result.status`; string, required) — Integration status.
  - `updated` (`update_integration_v2.response.200.result.updated`; string, required) — When the integration was last updated.
    - format: `date-time`
  - `use_cases` (`update_integration_v2.response.200.result.use_cases`; array of object, required) — Use cases enabled for the integration.
- `success` (`update_integration_v2.response.200.success`; boolean, required) — Whether the request succeeded.
- `errors` (`update_integration_v2.response.200.errors`; array of object, optional) — List of errors.
  - default: `[]`
- `messages` (`update_integration_v2.response.200.messages`; array of string, optional) — List of messages.
  - default: `[]`

### 400

Invalid request.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/integrations/methods/update/index.md
