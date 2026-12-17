---
title: "Update an MCP Portal"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an MCP Portal

Path: API Reference › MCP › Portals

`PUT /accounts/{account_id}/access/ai-controls/mcp/portals/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/ai-controls/mcp/portals/{id}`

Updates an MCP portal configuration.

Accepted token permissions (at least one required): `MCP Portals Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`mcp-portals-api-update-portals.path.id`; string, required) — Unique identifier for the MCP portal.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-portal"`
- `account_id` (`mcp-portals-api-update-portals.path.account_id`; string, required)
  - example: `"a86a8f5c339544d7bdc89926de14fb8c"`

## Request body

- `allow_code_mode` (`mcp-portals-api-update-portals.allow_code_mode`; boolean, optional, deprecated) — Deprecated: use `code_mode` for new integrations. `true` maps to any non-off Code Mode policy; `false` maps to `code_mode: off`. If both fields are sent, they must be consistent or the request returns a 400.
  - example: `true`
- `code_mode` (`mcp-portals-api-update-portals.code_mode`; string, optional) — Code Mode policy for this portal. `off`: Code Mode is unavailable; query parameters are ignored. `opt_in`: Code Mode is off by default; clients turn it on with `?codemode=search_and_execute`. `default_on`: Code Mode is on by default; clients can opt out with `?codemode=off`. `enforced`: Code Mode is always on; query parameters are ignored. Defaults to `opt_in` when omitted on create. If both `code_mode` and `allow_code_mode` are sent, they must be consistent or the request returns a 400.
  - one of `"off"`, `"opt_in"`, `"default_on"`, `"enforced"` · example: `"opt_in"`
- `description` (`mcp-portals-api-update-portals.description`; string, optional) — Optional description of the MCP portal.
  - maxLength: `512` · example: `"This is my custom MCP Portal"`
- `hostname` (`mcp-portals-api-update-portals.hostname`; string, optional) — Hostname where the MCP portal is available.
  - pattern: `^(([a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9-]*[a-zA-Z0-9])\.)*([A-Za-z0-9]|[A-Za-z0-9][A-Za-z0-9-]*[A-Za-z0-9])$` · example: `"example.com"`
- `name` (`mcp-portals-api-update-portals.name`; string, optional) — Display name for the MCP portal.
  - maxLength: `350` · example: `"My MCP Portal"`
- `secure_web_gateway` (`mcp-portals-api-update-portals.secure_web_gateway`; boolean, optional) — Route outbound MCP traffic through Zero Trust Secure Web Gateway.
  - default: `false` · example: `false`
- `servers` (`mcp-portals-api-update-portals.servers`; array of object, optional) — MCP servers attached to the portal and their portal-specific settings.
  - `server_id` (`mcp-portals-api-update-portals.servers.server_id`; string, required) — Unique identifier for the MCP server.
    - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-server"`
  - `default_disabled` (`mcp-portals-api-update-portals.servers.default_disabled`; boolean, optional) — Hide this server's tools and prompts by default. To expose specific capabilities, set enabled: true for them in this server entry's updated_tools or updated_prompts fields when creating or updating the portal.
  - `on_behalf` (`mcp-portals-api-update-portals.servers.on_behalf`; boolean, optional) — Use end-user OAuth credentials when connecting this server to the portal.
  - `updated_prompts` (`mcp-portals-api-update-portals.servers.updated_prompts`; array of object, optional) — Portal-specific prompt overrides.
    - `name` (`mcp-portals-api-update-portals.servers.updated_prompts.name`; string, required) — Name of the tool or prompt capability to override.
    - `alias` (`mcp-portals-api-update-portals.servers.updated_prompts.alias`; string, optional) — Custom name exposed for the capability.
      - maxLength: `40` · pattern: `^[a-zA-Z0-9]+([_-][a-zA-Z0-9]+)*$` · example: `"my-custom-alias"`
    - `description` (`mcp-portals-api-update-portals.servers.updated_prompts.description`; string, optional) — Custom description exposed for the capability.
    - `enabled` (`mcp-portals-api-update-portals.servers.updated_prompts.enabled`; boolean, optional) — Whether the capability is available through the MCP server.
  - `updated_tools` (`mcp-portals-api-update-portals.servers.updated_tools`; array of object, optional) — Portal-specific tool overrides.
    - `name` (`mcp-portals-api-update-portals.servers.updated_tools.name`; string, required) — Name of the tool or prompt capability to override.
    - `alias` (`mcp-portals-api-update-portals.servers.updated_tools.alias`; string, optional) — Custom name exposed for the capability.
      - maxLength: `40` · pattern: `^[a-zA-Z0-9]+([_-][a-zA-Z0-9]+)*$` · example: `"my-custom-alias"`
    - `description` (`mcp-portals-api-update-portals.servers.updated_tools.description`; string, optional) — Custom description exposed for the capability.
    - `enabled` (`mcp-portals-api-update-portals.servers.updated_tools.enabled`; boolean, optional) — Whether the capability is available through the MCP server.

## Example request

```json
{
  "allow_code_mode": true,
  "code_mode": "opt_in",
  "description": "This is my custom MCP Portal",
  "hostname": "example.com",
  "name": "My MCP Portal",
  "secure_web_gateway": false,
  "servers": [
    {
      "default_disabled": true,
      "on_behalf": true,
      "server_id": "my-mcp-server",
      "updated_prompts": [
        {
          "alias": "my-custom-alias",
          "description": "string",
          "enabled": true,
          "name": "string"
        }
      ],
      "updated_tools": [
        {
          "alias": "my-custom-alias",
          "description": "string",
          "enabled": true,
          "name": "string"
        }
      ]
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf mcp portals update <id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/ai-controls/mcp/portals/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"allow_code_mode":true,"code_mode":"opt_in","description":"This is my custom MCP Portal","hostname":"example.com","name":"My MCP Portal","secure_web_gateway":false}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const portal = await client.zeroTrust.access.aiControls.mcp.portals.update('my-mcp-portal', {
  account_id: 'a86a8f5c339544d7bdc89926de14fb8c',
});

console.log(portal.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
portal = client.zero_trust.access.ai_controls.mcp.portals.update(
    id="my-mcp-portal",
    account_id="a86a8f5c339544d7bdc89926de14fb8c",
)
print(portal.id)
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
  portal, err := client.ZeroTrust.Access.AIControls.Mcp.Portals.Update(
    context.TODO(),
    "my-mcp-portal",
    zero_trust.AccessAIControlMcpPortalUpdateParams{
      AccountID: cloudflare.F("a86a8f5c339544d7bdc89926de14fb8c"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", portal.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_ai_controls_mcp_portal" "example_zero_trust_access_ai_controls_mcp_portal" {
  account_id = "a86a8f5c339544d7bdc89926de14fb8c"
  id = "my-mcp-portal"
  hostname = "example.com"
  name = "My MCP Portal"
  allow_code_mode = true
  code_mode = "opt_in"
  description = "This is my custom MCP Portal"
  secure_web_gateway = false
  servers = [{
    server_id = "my-mcp-server"
    default_disabled = true
    on_behalf = true
    updated_prompts = [{
      name = "name"
      alias = "my-custom-alias"
      description = "description"
      enabled = true
    }]
    updated_tools = [{
      name = "name"
      alias = "my-custom-alias"
      description = "description"
      enabled = true
    }]
  }]
}

# Import an existing cloudflare_zero_trust_access_ai_controls_mcp_portal:
# terraform import cloudflare_zero_trust_access_ai_controls_mcp_portal.example '<account_id>/<id>'
```

## Responses

### 200

Returns the updated Object

#### Example

```json
{
  "result": {
    "allow_code_mode": true,
    "code_mode": "opt_in",
    "created_at": "2019-08-24T14:15:22Z",
    "created_by": "string",
    "description": "This is my custom MCP Portal",
    "hostname": "example.com",
    "id": "my-mcp-portal",
    "modified_at": "2019-08-24T14:15:22Z",
    "modified_by": "string",
    "name": "My MCP Portal",
    "secure_web_gateway": false,
    "servers": [
      {
        "auth_config_summary": {
          "auth_mode": "dcr",
          "client_secret_version": 0,
          "config": {
            "authorization_endpoint": "string",
            "issuer": "string",
            "resource": "string",
            "revocation_endpoint": "string",
            "token_endpoint": "string"
          },
          "has_client_secret": true,
          "registration_info": {
            "client_id": "string",
            "redirect_uris": [
              "string"
            ],
            "scope": "string",
            "token_endpoint_auth_method": "string"
          }
        },
        "auth_type": "unauthenticated",
        "authentication_status": "not_required",
        "automatic_xaa_enabled": true,
        "created_at": "2019-08-24T14:15:22Z",
        "created_by": "string",
        "default_disabled": true,
        "description": "This is one remote MCP server",
        "error": "string",
        "error_details": {
          "cause": "string",
          "is_upstream": true,
          "mcp_code": 0,
          "retryable": true,
          "status_code": 0
        },
        "hostname": "https://example.com/mcp",
        "id": "my-mcp-server",
        "is_shared_oauth_callback_enabled": true,
        "last_successful_sync": "2019-08-24T14:15:22Z",
        "last_synced": "2019-08-24T14:15:22Z",
        "modified_at": "2019-08-24T14:15:22Z",
        "modified_by": "string",
        "name": "My MCP Server",
        "on_behalf": true,
        "prompts": [
          {}
        ],
        "registered_at": "2019-08-24T14:15:22Z",
        "secure_web_gateway": false,
        "server_id": "my-mcp-server",
        "status": "ready",
        "tools": [
          {}
        ],
        "updated_prompts": [
          {
            "enabled": true,
            "name": "string",
            "portal_alias": "portal-tool-alias",
            "portal_description": "portal-level description",
            "portal_enabled": true,
            "server_alias": "server-tool-alias",
            "server_description": "server-level description",
            "server_enabled": true
          }
        ],
        "updated_tools": [
          {
            "enabled": true,
            "name": "string",
            "portal_alias": "portal-tool-alias",
            "portal_description": "portal-level description",
            "portal_enabled": true,
            "server_alias": "server-tool-alias",
            "server_description": "server-level description",
            "server_enabled": true
          }
        ],
        "xaa_last_checked_at": "2019-08-24T14:15:22Z",
        "xaa_mode": "automatic",
        "xaa_support": "unknown"
      }
    ]
  },
  "success": true
}
```

- `result` (`mcp-portals-api-update-portals.response.200.result`; object, required)
  - `hostname` (`mcp-portals-api-update-portals.response.200.result.hostname`; string, required) — Hostname where the MCP portal is available.
    - pattern: `^(([a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9-]*[a-zA-Z0-9])\.)*([A-Za-z0-9]|[A-Za-z0-9][A-Za-z0-9-]*[A-Za-z0-9])$` · example: `"example.com"`
  - `id` (`mcp-portals-api-update-portals.response.200.result.id`; string, required) — Unique identifier for the MCP portal.
    - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-portal"`
  - `name` (`mcp-portals-api-update-portals.response.200.result.name`; string, required) — Display name for the MCP portal.
    - maxLength: `350` · example: `"My MCP Portal"`
  - `servers` (`mcp-portals-api-update-portals.response.200.result.servers`; array of object, required)
    - `auth_type` (`mcp-portals-api-update-portals.response.200.result.servers.auth_type`; string, required) — Authentication method used to connect to the upstream MCP server.
      - one of `"oauth"`, `"bearer"`, `"unauthenticated"` · example: `"unauthenticated"`
    - `hostname` (`mcp-portals-api-update-portals.response.200.result.servers.hostname`; string, required) — URL of the upstream MCP endpoint.
      - format: `uri` · example: `"https://example.com/mcp"`
    - `id` (`mcp-portals-api-update-portals.response.200.result.servers.id`; string, required) — Unique identifier for the MCP server.
      - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-server"`
    - `name` (`mcp-portals-api-update-portals.response.200.result.servers.name`; string, required) — Display name for the MCP server.
      - maxLength: `350` · example: `"My MCP Server"`
    - `prompts` (`mcp-portals-api-update-portals.response.200.result.servers.prompts`; array of object, required)
    - `server_id` (`mcp-portals-api-update-portals.response.200.result.servers.server_id`; string, required) — Unique identifier for the MCP server.
      - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-server"`
    - `tools` (`mcp-portals-api-update-portals.response.200.result.servers.tools`; array of object, required)
    - `auth_config_summary` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary`; object, optional) — OAuth configuration summary. Server details include the saved public client ID for DCR and CIMD registrations. Manual OAuth configurations can also include endpoint URLs and secret status.
      - `auth_mode` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.auth_mode`; string, optional)
        - one of `"dcr"`, `"manual"`
      - `client_secret_version` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.client_secret_version`; number, optional)
      - `config` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.config`; object, optional)
        - `authorization_endpoint` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.config.authorization_endpoint`; string, optional)
        - `issuer` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.config.issuer`; string, optional)
        - `resource` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.config.resource`; string, optional)
        - `revocation_endpoint` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.config.revocation_endpoint`; string, optional)
        - `token_endpoint` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.config.token_endpoint`; string, optional)
      - `has_client_secret` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.has_client_secret`; boolean, optional)
      - `registration_info` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.registration_info`; object, optional)
        - `client_id` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.registration_info.client_id`; string, optional)
        - `redirect_uris` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.registration_info.redirect_uris`; array of string, optional)
        - `scope` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.registration_info.scope`; string, optional)
        - `token_endpoint_auth_method` (`mcp-portals-api-update-portals.response.200.result.servers.auth_config_summary.registration_info.token_endpoint_auth_method`; string, optional)
    - `authentication_status` (`mcp-portals-api-update-portals.response.200.result.servers.authentication_status`; string, optional) — Whether administrative authentication is required before capabilities can be synced. Manual OAuth is user-managed and has no administrative authentication flow.
      - one of `"not_required"`, `"required"`, `"connected"`, `"stale"`, `"manual"`
    - `automatic_xaa_enabled` (`mcp-portals-api-update-portals.response.200.result.servers.automatic_xaa_enabled`; boolean, optional) — Compatibility field for xaa_mode. Both automatic and allow_unadvertised read as true. Writing this field alone selects automatic for true or off for false. Omit it on unrelated updates to preserve the current mode. New servers default to automatic.
    - `created_at` (`mcp-portals-api-update-portals.response.200.result.servers.created_at`; string, optional)
      - format: `date-time`
    - `created_by` (`mcp-portals-api-update-portals.response.200.result.servers.created_by`; string, optional)
    - `default_disabled` (`mcp-portals-api-update-portals.response.200.result.servers.default_disabled`; boolean, optional) — Hide this server's tools and prompts by default. To expose specific capabilities, set enabled: true for them in updated_tools or updated_prompts.
    - `description` (`mcp-portals-api-update-portals.response.200.result.servers.description`; string, optional, nullable) — Optional description of the MCP server.
      - maxLength: `512` · example: `"This is one remote MCP server"`
    - `error` (`mcp-portals-api-update-portals.response.200.result.servers.error`; string, optional)
    - `error_details` (`mcp-portals-api-update-portals.response.200.result.servers.error_details`; object, optional)
      - `cause` (`mcp-portals-api-update-portals.response.200.result.servers.error_details.cause`; string, optional) — Underlying error message
      - `is_upstream` (`mcp-portals-api-update-portals.response.200.result.servers.error_details.is_upstream`; boolean, optional) — True = MCP server returned an error. False = couldn't reach the server
      - `mcp_code` (`mcp-portals-api-update-portals.response.200.result.servers.error_details.mcp_code`; number, optional) — MCP protocol error code
      - `retryable` (`mcp-portals-api-update-portals.response.200.result.servers.error_details.retryable`; boolean, optional) — Whether the error is transient and worth retrying
      - `status_code` (`mcp-portals-api-update-portals.response.200.result.servers.error_details.status_code`; number, optional) — HTTP status code from the server
    - `is_shared_oauth_callback_enabled` (`mcp-portals-api-update-portals.response.200.result.servers.is_shared_oauth_callback_enabled`; boolean, optional) — When true, per-user authorization uses the shared Cloudflare callback URL as the 'redirect_uri' instead of the portal callback URL. The default is false. Set 'is_shared_oauth_callback_enabled' to true to enable the shared Cloudflare callback URL for this MCP server.
    - `last_successful_sync` (`mcp-portals-api-update-portals.response.200.result.servers.last_successful_sync`; string, optional)
      - format: `date-time`
    - `last_synced` (`mcp-portals-api-update-portals.response.200.result.servers.last_synced`; string, optional)
      - format: `date-time`
    - `modified_at` (`mcp-portals-api-update-portals.response.200.result.servers.modified_at`; string, optional)
      - format: `date-time`
    - `modified_by` (`mcp-portals-api-update-portals.response.200.result.servers.modified_by`; string, optional)
    - `on_behalf` (`mcp-portals-api-update-portals.response.200.result.servers.on_behalf`; boolean, optional)
    - `registered_at` (`mcp-portals-api-update-portals.response.200.result.servers.registered_at`; string, optional, nullable) — Timestamp of the most recent successful admin OAuth registration.
      - format: `date-time`
    - `secure_web_gateway` (`mcp-portals-api-update-portals.response.200.result.servers.secure_web_gateway`; boolean, optional) — Route outbound traffic to this MCP server through Zero Trust Secure Web Gateway.
      - default: `false` · example: `false`
    - `status` (`mcp-portals-api-update-portals.response.200.result.servers.status`; string, optional) — Current sync state of the server
      - one of `"waiting"`, `"ready"`, `"stale"`, `"error"` · example: `"ready"`
    - `updated_prompts` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts`; array of object, optional)
      - `name` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts.name`; string, required)
      - `enabled` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts.enabled`; boolean, optional) — Effective availability of the capability: the portal-level value when set, otherwise the server-level value.
      - `portal_alias` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts.portal_alias`; string, optional)
        - example: `"portal-tool-alias"`
      - `portal_description` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts.portal_description`; string, optional)
        - example: `"portal-level description"`
      - `portal_enabled` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts.portal_enabled`; boolean, optional) — Availability set on this portal. Absent when the portal does not set it.
      - `server_alias` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts.server_alias`; string, optional)
        - example: `"server-tool-alias"`
      - `server_description` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts.server_description`; string, optional)
        - example: `"server-level description"`
      - `server_enabled` (`mcp-portals-api-update-portals.response.200.result.servers.updated_prompts.server_enabled`; boolean, optional) — Availability set on the MCP server. Absent when the server does not set it.
    - `updated_tools` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools`; array of object, optional)
      - `name` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools.name`; string, required)
      - `enabled` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools.enabled`; boolean, optional) — Effective availability of the capability: the portal-level value when set, otherwise the server-level value.
      - `portal_alias` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools.portal_alias`; string, optional)
        - example: `"portal-tool-alias"`
      - `portal_description` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools.portal_description`; string, optional)
        - example: `"portal-level description"`
      - `portal_enabled` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools.portal_enabled`; boolean, optional) — Availability set on this portal. Absent when the portal does not set it.
      - `server_alias` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools.server_alias`; string, optional)
        - example: `"server-tool-alias"`
      - `server_description` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools.server_description`; string, optional)
        - example: `"server-level description"`
      - `server_enabled` (`mcp-portals-api-update-portals.response.200.result.servers.updated_tools.server_enabled`; boolean, optional) — Availability set on the MCP server. Absent when the server does not set it.
    - `xaa_last_checked_at` (`mcp-portals-api-update-portals.response.200.result.servers.xaa_last_checked_at`; string, optional, nullable) — Time of the last successful XAA discovery for this registration.
      - format: `date-time`
    - `xaa_mode` (`mcp-portals-api-update-portals.response.200.result.servers.xaa_mode`; string, optional) — Per-server XAA preference for on-behalf connections. The automatic mode requires advertised support. The allow_unadvertised mode also permits attempts after successful discovery without the profile. Off skips attempts. Unknown discovery never enables a new attempt. Omit on create for automatic or on update to preserve the setting.
      - one of `"automatic"`, `"allow_unadvertised"`, `"off"`
    - `xaa_support` (`mcp-portals-api-update-portals.response.200.result.servers.xaa_support`; string, optional) — Whether the authorization server advertises Cross App Access (XAA) support.
      - one of `"unknown"`, `"advertised"`, `"not_advertised"`
  - `allow_code_mode` (`mcp-portals-api-update-portals.response.200.result.allow_code_mode`; boolean, optional, deprecated) — Deprecated: use `code_mode` for new integrations. `true` maps to any non-off Code Mode policy; `false` maps to `code_mode: off`. If both fields are sent, they must be consistent or the request returns a 400.
    - example: `true`
  - `code_mode` (`mcp-portals-api-update-portals.response.200.result.code_mode`; string, optional) — Code Mode policy for this portal. `off`: Code Mode is unavailable; query parameters are ignored. `opt_in`: Code Mode is off by default; clients turn it on with `?codemode=search_and_execute`. `default_on`: Code Mode is on by default; clients can opt out with `?codemode=off`. `enforced`: Code Mode is always on; query parameters are ignored. Defaults to `opt_in` when omitted on create. If both `code_mode` and `allow_code_mode` are sent, they must be consistent or the request returns a 400.
    - one of `"off"`, `"opt_in"`, `"default_on"`, `"enforced"` · example: `"opt_in"`
  - `created_at` (`mcp-portals-api-update-portals.response.200.result.created_at`; string, optional)
    - format: `date-time`
  - `created_by` (`mcp-portals-api-update-portals.response.200.result.created_by`; string, optional)
  - `description` (`mcp-portals-api-update-portals.response.200.result.description`; string, optional) — Optional description of the MCP portal.
    - maxLength: `512` · example: `"This is my custom MCP Portal"`
  - `modified_at` (`mcp-portals-api-update-portals.response.200.result.modified_at`; string, optional)
    - format: `date-time`
  - `modified_by` (`mcp-portals-api-update-portals.response.200.result.modified_by`; string, optional)
  - `secure_web_gateway` (`mcp-portals-api-update-portals.response.200.result.secure_web_gateway`; boolean, optional) — Route outbound MCP traffic through Zero Trust Secure Web Gateway.
    - default: `false` · example: `false`
- `success` (`mcp-portals-api-update-portals.response.200.success`; boolean, required)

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
  "success": false
}
```

- `errors` (`mcp-portals-api-update-portals.response.400.errors`; array of object, required)
  - `code` (`mcp-portals-api-update-portals.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`mcp-portals-api-update-portals.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`mcp-portals-api-update-portals.response.400.errors.path`; array of string, required)
- `success` (`mcp-portals-api-update-portals.response.400.success`; boolean, required)
  - one of `false`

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
  "success": false
}
```

- `errors` (`mcp-portals-api-update-portals.response.404.errors`; array of object, required)
  - `code` (`mcp-portals-api-update-portals.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`mcp-portals-api-update-portals.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`mcp-portals-api-update-portals.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/mcp/portals/methods/update/index.md
