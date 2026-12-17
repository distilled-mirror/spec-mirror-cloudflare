---
title: "Read the details of an MCP Server"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Read the details of an MCP Server

Path: API Reference › MCP › Servers

`GET /accounts/{account_id}/access/ai-controls/mcp/servers/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/ai-controls/mcp/servers/{id}`

Retrieves an MCP server's configuration and capability sync state.

Accepted token permissions (at least one required): `MCP Portals Write`, `MCP Portals Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`mcp-portals-api-fetch-servers.path.account_id`; string, required)
  - example: `"a86a8f5c339544d7bdc89926de14fb8c"`
- `id` (`mcp-portals-api-fetch-servers.path.id`; string, required) — Unique identifier for the MCP server.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-server"`

## Code samples

### cf CLI

```cf
cf mcp servers read <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/ai-controls/mcp/servers/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.access.aiControls.mcp.servers.read('my-mcp-server', {
  account_id: 'a86a8f5c339544d7bdc89926de14fb8c',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.access.ai_controls.mcp.servers.read(
    id="my-mcp-server",
    account_id="a86a8f5c339544d7bdc89926de14fb8c",
)
print(response.id)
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
  response, err := client.ZeroTrust.Access.AIControls.Mcp.Servers.Read(
    context.TODO(),
    "my-mcp-server",
    zero_trust.AccessAIControlMcpServerReadParams{
      AccountID: cloudflare.F("a86a8f5c339544d7bdc89926de14fb8c"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_ai_controls_mcp_server" "example_zero_trust_access_ai_controls_mcp_server" {
  account_id = var.cloudflare_account_id
  id         = "github"
  auth_type  = "oauth"
  hostname   = "https://github-mcp.example.com/mcp"
  name       = "GitHub MCP Server"

  auth_credentials = jsonencode({
    auth_mode = "manual"
    config = {
      authorization_endpoint = "https://github.com/login/oauth/authorize"
      token_endpoint         = "https://github.com/login/oauth/access_token"
    }
    registration_info = {
      client_id                  = var.mcp_oauth_client_id
      token_endpoint_auth_method = "client_secret_basic"
      scope                      = "repo read:user"
    }
  })
  client_secret = var.mcp_oauth_client_secret

  # This lets the API fill in Cloudflare's shared callback URL.
  is_shared_oauth_callback_enabled = true
}

variable "cloudflare_account_id" {
  type = string
}

variable "mcp_oauth_client_id" {
  type = string
}

variable "mcp_oauth_client_secret" {
  type      = string
  sensitive = true
}

# Import an existing cloudflare_zero_trust_access_ai_controls_mcp_server:
# terraform import cloudflare_zero_trust_access_ai_controls_mcp_server.example '<account_id>/<id>'

data "cloudflare_zero_trust_access_ai_controls_mcp_server" "example_zero_trust_access_ai_controls_mcp_server" {
  account_id = "a86a8f5c339544d7bdc89926de14fb8c"
  id = "my-mcp-server"
}
```

## Responses

### 200

Returns a single object if found

#### Example

```json
{
  "result": {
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
    "prompts": [
      {}
    ],
    "registered_at": "2019-08-24T14:15:22Z",
    "secure_web_gateway": false,
    "status": "ready",
    "tools": [
      {}
    ],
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
    ],
    "xaa_last_checked_at": "2019-08-24T14:15:22Z",
    "xaa_mode": "automatic",
    "xaa_support": "unknown"
  },
  "success": true
}
```

- `result` (`mcp-portals-api-fetch-servers.response.200.result`; object, required)
  - `auth_type` (`mcp-portals-api-fetch-servers.response.200.result.auth_type`; string, required) — Authentication method used to connect to the upstream MCP server.
    - one of `"oauth"`, `"bearer"`, `"unauthenticated"` · example: `"unauthenticated"`
  - `hostname` (`mcp-portals-api-fetch-servers.response.200.result.hostname`; string, required) — URL of the upstream MCP endpoint.
    - format: `uri` · example: `"https://example.com/mcp"`
  - `id` (`mcp-portals-api-fetch-servers.response.200.result.id`; string, required) — Unique identifier for the MCP server.
    - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-server"`
  - `name` (`mcp-portals-api-fetch-servers.response.200.result.name`; string, required) — Display name for the MCP server.
    - maxLength: `350` · example: `"My MCP Server"`
  - `prompts` (`mcp-portals-api-fetch-servers.response.200.result.prompts`; array of object, required)
  - `tools` (`mcp-portals-api-fetch-servers.response.200.result.tools`; array of object, required)
  - `auth_config_summary` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary`; object, optional) — OAuth configuration summary. Server details include the saved public client ID for DCR and CIMD registrations. Manual OAuth configurations can also include endpoint URLs and secret status.
    - `auth_mode` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.auth_mode`; string, optional)
      - one of `"dcr"`, `"manual"`
    - `client_secret_version` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.client_secret_version`; number, optional)
    - `config` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.config`; object, optional)
      - `authorization_endpoint` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.config.authorization_endpoint`; string, optional)
      - `issuer` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.config.issuer`; string, optional)
      - `resource` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.config.resource`; string, optional)
      - `revocation_endpoint` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.config.revocation_endpoint`; string, optional)
      - `token_endpoint` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.config.token_endpoint`; string, optional)
    - `has_client_secret` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.has_client_secret`; boolean, optional)
    - `registration_info` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.registration_info`; object, optional)
      - `client_id` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.registration_info.client_id`; string, optional)
      - `redirect_uris` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.registration_info.redirect_uris`; array of string, optional)
      - `scope` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.registration_info.scope`; string, optional)
      - `token_endpoint_auth_method` (`mcp-portals-api-fetch-servers.response.200.result.auth_config_summary.registration_info.token_endpoint_auth_method`; string, optional)
  - `authentication_status` (`mcp-portals-api-fetch-servers.response.200.result.authentication_status`; string, optional) — Whether administrative authentication is required before capabilities can be synced. Manual OAuth is user-managed and has no administrative authentication flow.
    - one of `"not_required"`, `"required"`, `"connected"`, `"stale"`, `"manual"`
  - `automatic_xaa_enabled` (`mcp-portals-api-fetch-servers.response.200.result.automatic_xaa_enabled`; boolean, optional) — Compatibility field for xaa_mode. Both automatic and allow_unadvertised read as true. Writing this field alone selects automatic for true or off for false. Omit it on unrelated updates to preserve the current mode. New servers default to automatic.
  - `created_at` (`mcp-portals-api-fetch-servers.response.200.result.created_at`; string, optional)
    - format: `date-time`
  - `created_by` (`mcp-portals-api-fetch-servers.response.200.result.created_by`; string, optional)
  - `description` (`mcp-portals-api-fetch-servers.response.200.result.description`; string, optional, nullable) — Optional description of the MCP server.
    - maxLength: `512` · example: `"This is one remote MCP server"`
  - `error` (`mcp-portals-api-fetch-servers.response.200.result.error`; string, optional)
  - `error_details` (`mcp-portals-api-fetch-servers.response.200.result.error_details`; object, optional)
    - `cause` (`mcp-portals-api-fetch-servers.response.200.result.error_details.cause`; string, optional) — Underlying error message
    - `is_upstream` (`mcp-portals-api-fetch-servers.response.200.result.error_details.is_upstream`; boolean, optional) — True = MCP server returned an error. False = couldn't reach the server
    - `mcp_code` (`mcp-portals-api-fetch-servers.response.200.result.error_details.mcp_code`; number, optional) — MCP protocol error code
    - `retryable` (`mcp-portals-api-fetch-servers.response.200.result.error_details.retryable`; boolean, optional) — Whether the error is transient and worth retrying
    - `status_code` (`mcp-portals-api-fetch-servers.response.200.result.error_details.status_code`; number, optional) — HTTP status code from the server
  - `is_shared_oauth_callback_enabled` (`mcp-portals-api-fetch-servers.response.200.result.is_shared_oauth_callback_enabled`; boolean, optional) — When true, per-user authorization uses the shared Cloudflare callback URL as the 'redirect_uri' instead of the portal callback URL. The default is false. Set 'is_shared_oauth_callback_enabled' to true to enable the shared Cloudflare callback URL for this MCP server.
  - `last_successful_sync` (`mcp-portals-api-fetch-servers.response.200.result.last_successful_sync`; string, optional)
    - format: `date-time`
  - `last_synced` (`mcp-portals-api-fetch-servers.response.200.result.last_synced`; string, optional)
    - format: `date-time`
  - `modified_at` (`mcp-portals-api-fetch-servers.response.200.result.modified_at`; string, optional)
    - format: `date-time`
  - `modified_by` (`mcp-portals-api-fetch-servers.response.200.result.modified_by`; string, optional)
  - `registered_at` (`mcp-portals-api-fetch-servers.response.200.result.registered_at`; string, optional, nullable) — Timestamp of the most recent successful admin OAuth registration.
    - format: `date-time`
  - `secure_web_gateway` (`mcp-portals-api-fetch-servers.response.200.result.secure_web_gateway`; boolean, optional) — Route outbound traffic to this MCP server through Zero Trust Secure Web Gateway.
    - default: `false` · example: `false`
  - `status` (`mcp-portals-api-fetch-servers.response.200.result.status`; string, optional) — Current sync state of the server
    - one of `"waiting"`, `"ready"`, `"stale"`, `"error"` · example: `"ready"`
  - `updated_prompts` (`mcp-portals-api-fetch-servers.response.200.result.updated_prompts`; array of object, optional) — Server-wide prompt capability overrides.
    - `name` (`mcp-portals-api-fetch-servers.response.200.result.updated_prompts.name`; string, required) — Name of the tool or prompt capability to override.
    - `alias` (`mcp-portals-api-fetch-servers.response.200.result.updated_prompts.alias`; string, optional) — Custom name exposed for the capability.
      - maxLength: `40` · pattern: `^[a-zA-Z0-9]+([_-][a-zA-Z0-9]+)*$` · example: `"my-custom-alias"`
    - `description` (`mcp-portals-api-fetch-servers.response.200.result.updated_prompts.description`; string, optional) — Custom description exposed for the capability.
    - `enabled` (`mcp-portals-api-fetch-servers.response.200.result.updated_prompts.enabled`; boolean, optional) — Whether the capability is available through the MCP server.
  - `updated_tools` (`mcp-portals-api-fetch-servers.response.200.result.updated_tools`; array of object, optional) — Server-wide tool capability overrides.
    - `name` (`mcp-portals-api-fetch-servers.response.200.result.updated_tools.name`; string, required) — Name of the tool or prompt capability to override.
    - `alias` (`mcp-portals-api-fetch-servers.response.200.result.updated_tools.alias`; string, optional) — Custom name exposed for the capability.
      - maxLength: `40` · pattern: `^[a-zA-Z0-9]+([_-][a-zA-Z0-9]+)*$` · example: `"my-custom-alias"`
    - `description` (`mcp-portals-api-fetch-servers.response.200.result.updated_tools.description`; string, optional) — Custom description exposed for the capability.
    - `enabled` (`mcp-portals-api-fetch-servers.response.200.result.updated_tools.enabled`; boolean, optional) — Whether the capability is available through the MCP server.
  - `xaa_last_checked_at` (`mcp-portals-api-fetch-servers.response.200.result.xaa_last_checked_at`; string, optional, nullable) — Time of the last successful XAA discovery for this registration.
    - format: `date-time`
  - `xaa_mode` (`mcp-portals-api-fetch-servers.response.200.result.xaa_mode`; string, optional) — Per-server XAA preference for on-behalf connections. The automatic mode requires advertised support. The allow_unadvertised mode also permits attempts after successful discovery without the profile. Off skips attempts. Unknown discovery never enables a new attempt. Omit on create for automatic or on update to preserve the setting.
    - one of `"automatic"`, `"allow_unadvertised"`, `"off"`
  - `xaa_support` (`mcp-portals-api-fetch-servers.response.200.result.xaa_support`; string, optional) — Whether the authorization server advertises Cross App Access (XAA) support.
    - one of `"unknown"`, `"advertised"`, `"not_advertised"`
- `success` (`mcp-portals-api-fetch-servers.response.200.success`; boolean, required)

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

- `errors` (`mcp-portals-api-fetch-servers.response.404.errors`; array of object, required)
  - `code` (`mcp-portals-api-fetch-servers.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`mcp-portals-api-fetch-servers.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`mcp-portals-api-fetch-servers.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/mcp/servers/methods/read/index.md
