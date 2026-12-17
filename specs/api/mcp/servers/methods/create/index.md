---
title: "Create a new MCP Server"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new MCP Server

Path: API Reference › MCP › Servers

`POST /accounts/{account_id}/access/ai-controls/mcp/servers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/ai-controls/mcp/servers`

Creates a new MCP server for connecting to an upstream MCP endpoint.

Accepted token permissions (at least one required): `MCP Portals Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`mcp-portals-api-create-servers.path.account_id`; string, required)
  - example: `"a86a8f5c339544d7bdc89926de14fb8c"`

## Request body

- `auth_type` (`mcp-portals-api-create-servers.auth_type`; string, required) — Authentication method used to connect to the upstream MCP server.
  - one of `"oauth"`, `"bearer"`, `"unauthenticated"` · example: `"unauthenticated"`
- `hostname` (`mcp-portals-api-create-servers.hostname`; string, required) — URL of the upstream MCP endpoint.
  - format: `uri` · example: `"https://example.com/mcp"`
- `id` (`mcp-portals-api-create-servers.id`; string, required) — Unique identifier for the MCP server.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9]+(?:-[a-z0-9]+)*$` · example: `"my-mcp-server"`
- `name` (`mcp-portals-api-create-servers.name`; string, required) — Display name for the MCP server.
  - maxLength: `350` · example: `"My MCP Server"`
- `auth_credentials` (`mcp-portals-api-create-servers.auth_credentials`; string, optional) — Credential configuration for the upstream MCP server. For auth_type "bearer", either a raw token string (e.g. "sk-abc123"), which is wrapped server-side as `Authorization: Bearer <token>`, or a JSON-encoded object of the form `{"headers":{"Header-Name":"value",...}}` for custom or multiple static headers (e.g. Cloudflare Access service tokens: `{"headers":{"cf-access-client-id":"...","cf-access-client-secret":"..."}}`). For auth_type "oauth" with a pre-registered client, send a JSON-encoded object containing `auth_mode:"manual"`, `config.authorization_endpoint`, `config.token_endpoint`, and `registration_info.client_id`. Also provide `registration_info.redirect_uris` unless `is_shared_oauth_callback_enabled` is true. Optional fields include `config.issuer`, `config.revocation_endpoint`, `registration_info.scope`, and `registration_info.token_endpoint_auth_method`. Send the client secret in the separate `client_secret` field. Omit `auth_credentials` on update to preserve the existing configuration.
  - example: `"sk-my-bearer-token"`
- `automatic_xaa_enabled` (`mcp-portals-api-create-servers.automatic_xaa_enabled`; boolean, optional) — Compatibility field for xaa_mode. Both automatic and allow_unadvertised read as true. Writing this field alone selects automatic for true or off for false. Omit it on unrelated updates to preserve the current mode. New servers default to automatic.
- `client_secret` (`mcp-portals-api-create-servers.client_secret`; string, optional) — Provides 'client_secret' for a pre-registered OAuth client. This field is accepted on create or update only when 'auth_credentials.auth_mode' is 'manual'. It is required when creating an MCP server with manual OAuth credentials or changing an existing server to use manual OAuth credentials. Omit 'client_secret' on update to preserve the existing secret. Provide a new 'client_secret' to rotate the secret. The secret is never returned by read, create, or update requests.
- `description` (`mcp-portals-api-create-servers.description`; string, optional, nullable) — Optional description of the MCP server.
  - maxLength: `512` · example: `"This is one remote MCP server"`
- `is_shared_oauth_callback_enabled` (`mcp-portals-api-create-servers.is_shared_oauth_callback_enabled`; boolean, optional) — When true, per-user authorization uses the shared Cloudflare callback URL as the 'redirect_uri' instead of the portal callback URL. The default is false. Set 'is_shared_oauth_callback_enabled' to true to enable the shared Cloudflare callback URL for this MCP server.
- `secure_web_gateway` (`mcp-portals-api-create-servers.secure_web_gateway`; boolean, optional) — Route outbound traffic to this MCP server through Zero Trust Secure Web Gateway.
  - default: `false` · example: `false`
- `updated_prompts` (`mcp-portals-api-create-servers.updated_prompts`; array of object, optional) — Server-wide prompt capability overrides.
  - `name` (`mcp-portals-api-create-servers.updated_prompts.name`; string, required) — Name of the tool or prompt capability to override.
  - `alias` (`mcp-portals-api-create-servers.updated_prompts.alias`; string, optional) — Custom name exposed for the capability.
    - maxLength: `40` · pattern: `^[a-zA-Z0-9]+([_-][a-zA-Z0-9]+)*$` · example: `"my-custom-alias"`
  - `description` (`mcp-portals-api-create-servers.updated_prompts.description`; string, optional) — Custom description exposed for the capability.
  - `enabled` (`mcp-portals-api-create-servers.updated_prompts.enabled`; boolean, optional) — Whether the capability is available through the MCP server.
- `updated_tools` (`mcp-portals-api-create-servers.updated_tools`; array of object, optional) — Server-wide tool capability overrides.
  - `name` (`mcp-portals-api-create-servers.updated_tools.name`; string, required) — Name of the tool or prompt capability to override.
  - `alias` (`mcp-portals-api-create-servers.updated_tools.alias`; string, optional) — Custom name exposed for the capability.
    - maxLength: `40` · pattern: `^[a-zA-Z0-9]+([_-][a-zA-Z0-9]+)*$` · example: `"my-custom-alias"`
  - `description` (`mcp-portals-api-create-servers.updated_tools.description`; string, optional) — Custom description exposed for the capability.
  - `enabled` (`mcp-portals-api-create-servers.updated_tools.enabled`; boolean, optional) — Whether the capability is available through the MCP server.
- `xaa_mode` (`mcp-portals-api-create-servers.xaa_mode`; string, optional) — Per-server XAA preference for on-behalf connections. The automatic mode requires advertised support. The allow_unadvertised mode also permits attempts after successful discovery without the profile. Off skips attempts. Unknown discovery never enables a new attempt. Omit on create for automatic or on update to preserve the setting.
  - one of `"automatic"`, `"allow_unadvertised"`, `"off"`

## Example request

```json
{
  "auth_credentials": "sk-my-bearer-token",
  "auth_type": "unauthenticated",
  "automatic_xaa_enabled": true,
  "client_secret": "string",
  "description": "This is one remote MCP server",
  "hostname": "https://example.com/mcp",
  "id": "my-mcp-server",
  "is_shared_oauth_callback_enabled": true,
  "name": "My MCP Server",
  "secure_web_gateway": false,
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
  "xaa_mode": "automatic"
}
```

## Code samples

### cf CLI

```cf
cf mcp servers create \
    --auth-type <auth-type> \
    --hostname <hostname> \
    --id <id> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/ai-controls/mcp/servers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auth_type":"unauthenticated","hostname":"https://example.com/mcp","id":"my-mcp-server","name":"My MCP Server"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const server = await client.zeroTrust.access.aiControls.mcp.servers.create({
  account_id: 'a86a8f5c339544d7bdc89926de14fb8c',
  id: 'my-mcp-server',
  auth_type: 'unauthenticated',
  hostname: 'https://example.com/mcp',
  name: 'My MCP Server',
});

console.log(server.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
server = client.zero_trust.access.ai_controls.mcp.servers.create(
    account_id="a86a8f5c339544d7bdc89926de14fb8c",
    id="my-mcp-server",
    auth_type="unauthenticated",
    hostname="https://example.com/mcp",
    name="My MCP Server",
)
print(server.id)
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
  server, err := client.ZeroTrust.Access.AIControls.Mcp.Servers.New(context.TODO(), zero_trust.AccessAIControlMcpServerNewParams{
    AccountID: cloudflare.F("a86a8f5c339544d7bdc89926de14fb8c"),
    ID: cloudflare.F("my-mcp-server"),
    AuthType: cloudflare.F(zero_trust.AccessAIControlMcpServerNewParamsAuthTypeUnauthenticated),
    Hostname: cloudflare.F("https://example.com/mcp"),
    Name: cloudflare.F("My MCP Server"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", server.ID)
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
```

## Responses

### 201

Returns the created Object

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

- `result` (`mcp-portals-api-create-servers.response.201.result`; object, required)
  - `auth_type` (`mcp-portals-api-create-servers.response.201.result.auth_type`; string, required) — Authentication method used to connect to the upstream MCP server.
    - one of `"oauth"`, `"bearer"`, `"unauthenticated"` · example: `"unauthenticated"`
  - `hostname` (`mcp-portals-api-create-servers.response.201.result.hostname`; string, required) — URL of the upstream MCP endpoint.
    - format: `uri` · example: `"https://example.com/mcp"`
  - `id` (`mcp-portals-api-create-servers.response.201.result.id`; string, required) — Unique identifier for the MCP server.
    - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-server"`
  - `name` (`mcp-portals-api-create-servers.response.201.result.name`; string, required) — Display name for the MCP server.
    - maxLength: `350` · example: `"My MCP Server"`
  - `prompts` (`mcp-portals-api-create-servers.response.201.result.prompts`; array of object, required)
  - `tools` (`mcp-portals-api-create-servers.response.201.result.tools`; array of object, required)
  - `auth_config_summary` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary`; object, optional) — OAuth configuration summary. Server details include the saved public client ID for DCR and CIMD registrations. Manual OAuth configurations can also include endpoint URLs and secret status.
    - `auth_mode` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.auth_mode`; string, optional)
      - one of `"dcr"`, `"manual"`
    - `client_secret_version` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.client_secret_version`; number, optional)
    - `config` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.config`; object, optional)
      - `authorization_endpoint` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.config.authorization_endpoint`; string, optional)
      - `issuer` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.config.issuer`; string, optional)
      - `resource` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.config.resource`; string, optional)
      - `revocation_endpoint` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.config.revocation_endpoint`; string, optional)
      - `token_endpoint` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.config.token_endpoint`; string, optional)
    - `has_client_secret` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.has_client_secret`; boolean, optional)
    - `registration_info` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.registration_info`; object, optional)
      - `client_id` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.registration_info.client_id`; string, optional)
      - `redirect_uris` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.registration_info.redirect_uris`; array of string, optional)
      - `scope` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.registration_info.scope`; string, optional)
      - `token_endpoint_auth_method` (`mcp-portals-api-create-servers.response.201.result.auth_config_summary.registration_info.token_endpoint_auth_method`; string, optional)
  - `authentication_status` (`mcp-portals-api-create-servers.response.201.result.authentication_status`; string, optional) — Whether administrative authentication is required before capabilities can be synced. Manual OAuth is user-managed and has no administrative authentication flow.
    - one of `"not_required"`, `"required"`, `"connected"`, `"stale"`, `"manual"`
  - `automatic_xaa_enabled` (`mcp-portals-api-create-servers.response.201.result.automatic_xaa_enabled`; boolean, optional) — Compatibility field for xaa_mode. Both automatic and allow_unadvertised read as true. Writing this field alone selects automatic for true or off for false. Omit it on unrelated updates to preserve the current mode. New servers default to automatic.
  - `created_at` (`mcp-portals-api-create-servers.response.201.result.created_at`; string, optional)
    - format: `date-time`
  - `created_by` (`mcp-portals-api-create-servers.response.201.result.created_by`; string, optional)
  - `description` (`mcp-portals-api-create-servers.response.201.result.description`; string, optional, nullable) — Optional description of the MCP server.
    - maxLength: `512` · example: `"This is one remote MCP server"`
  - `error` (`mcp-portals-api-create-servers.response.201.result.error`; string, optional)
  - `error_details` (`mcp-portals-api-create-servers.response.201.result.error_details`; object, optional)
    - `cause` (`mcp-portals-api-create-servers.response.201.result.error_details.cause`; string, optional) — Underlying error message
    - `is_upstream` (`mcp-portals-api-create-servers.response.201.result.error_details.is_upstream`; boolean, optional) — True = MCP server returned an error. False = couldn't reach the server
    - `mcp_code` (`mcp-portals-api-create-servers.response.201.result.error_details.mcp_code`; number, optional) — MCP protocol error code
    - `retryable` (`mcp-portals-api-create-servers.response.201.result.error_details.retryable`; boolean, optional) — Whether the error is transient and worth retrying
    - `status_code` (`mcp-portals-api-create-servers.response.201.result.error_details.status_code`; number, optional) — HTTP status code from the server
  - `is_shared_oauth_callback_enabled` (`mcp-portals-api-create-servers.response.201.result.is_shared_oauth_callback_enabled`; boolean, optional) — When true, per-user authorization uses the shared Cloudflare callback URL as the 'redirect_uri' instead of the portal callback URL. The default is false. Set 'is_shared_oauth_callback_enabled' to true to enable the shared Cloudflare callback URL for this MCP server.
  - `last_successful_sync` (`mcp-portals-api-create-servers.response.201.result.last_successful_sync`; string, optional)
    - format: `date-time`
  - `last_synced` (`mcp-portals-api-create-servers.response.201.result.last_synced`; string, optional)
    - format: `date-time`
  - `modified_at` (`mcp-portals-api-create-servers.response.201.result.modified_at`; string, optional)
    - format: `date-time`
  - `modified_by` (`mcp-portals-api-create-servers.response.201.result.modified_by`; string, optional)
  - `registered_at` (`mcp-portals-api-create-servers.response.201.result.registered_at`; string, optional, nullable) — Timestamp of the most recent successful admin OAuth registration.
    - format: `date-time`
  - `secure_web_gateway` (`mcp-portals-api-create-servers.response.201.result.secure_web_gateway`; boolean, optional) — Route outbound traffic to this MCP server through Zero Trust Secure Web Gateway.
    - default: `false` · example: `false`
  - `status` (`mcp-portals-api-create-servers.response.201.result.status`; string, optional) — Current sync state of the server
    - one of `"waiting"`, `"ready"`, `"stale"`, `"error"` · example: `"ready"`
  - `updated_prompts` (`mcp-portals-api-create-servers.response.201.result.updated_prompts`; array of object, optional) — Server-wide prompt capability overrides.
    - `name` (`mcp-portals-api-create-servers.response.201.result.updated_prompts.name`; string, required) — Name of the tool or prompt capability to override.
    - `alias` (`mcp-portals-api-create-servers.response.201.result.updated_prompts.alias`; string, optional) — Custom name exposed for the capability.
      - maxLength: `40` · pattern: `^[a-zA-Z0-9]+([_-][a-zA-Z0-9]+)*$` · example: `"my-custom-alias"`
    - `description` (`mcp-portals-api-create-servers.response.201.result.updated_prompts.description`; string, optional) — Custom description exposed for the capability.
    - `enabled` (`mcp-portals-api-create-servers.response.201.result.updated_prompts.enabled`; boolean, optional) — Whether the capability is available through the MCP server.
  - `updated_tools` (`mcp-portals-api-create-servers.response.201.result.updated_tools`; array of object, optional) — Server-wide tool capability overrides.
    - `name` (`mcp-portals-api-create-servers.response.201.result.updated_tools.name`; string, required) — Name of the tool or prompt capability to override.
    - `alias` (`mcp-portals-api-create-servers.response.201.result.updated_tools.alias`; string, optional) — Custom name exposed for the capability.
      - maxLength: `40` · pattern: `^[a-zA-Z0-9]+([_-][a-zA-Z0-9]+)*$` · example: `"my-custom-alias"`
    - `description` (`mcp-portals-api-create-servers.response.201.result.updated_tools.description`; string, optional) — Custom description exposed for the capability.
    - `enabled` (`mcp-portals-api-create-servers.response.201.result.updated_tools.enabled`; boolean, optional) — Whether the capability is available through the MCP server.
  - `xaa_last_checked_at` (`mcp-portals-api-create-servers.response.201.result.xaa_last_checked_at`; string, optional, nullable) — Time of the last successful XAA discovery for this registration.
    - format: `date-time`
  - `xaa_mode` (`mcp-portals-api-create-servers.response.201.result.xaa_mode`; string, optional) — Per-server XAA preference for on-behalf connections. The automatic mode requires advertised support. The allow_unadvertised mode also permits attempts after successful discovery without the profile. Off skips attempts. Unknown discovery never enables a new attempt. Omit on create for automatic or on update to preserve the setting.
    - one of `"automatic"`, `"allow_unadvertised"`, `"off"`
  - `xaa_support` (`mcp-portals-api-create-servers.response.201.result.xaa_support`; string, optional) — Whether the authorization server advertises Cross App Access (XAA) support.
    - one of `"unknown"`, `"advertised"`, `"not_advertised"`
- `success` (`mcp-portals-api-create-servers.response.201.success`; boolean, required)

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

- `errors` (`mcp-portals-api-create-servers.response.400.errors`; array of object, required)
  - `code` (`mcp-portals-api-create-servers.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`mcp-portals-api-create-servers.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`mcp-portals-api-create-servers.response.400.errors.path`; array of string, required)
- `success` (`mcp-portals-api-create-servers.response.400.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/mcp/servers/methods/create/index.md
