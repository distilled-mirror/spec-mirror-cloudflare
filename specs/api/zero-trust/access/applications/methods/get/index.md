---
title: "Get an Access application"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an Access application

Path: API Reference › Zero Trust › Access › Applications

`GET /{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}`

Fetches information about an Access application.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-applications-get-an-access-application.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `app_id` (`access-applications-get-an-access-application.path.app_id`; any of, required)
  - any of the following: `access_identifier`, `access_uuid`
- `account_or_zone_id` (`access-applications-get-an-access-application.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access applications get <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/apps/$APP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const application = await client.zeroTrust.access.applications.get(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: 'account_id' },
);

console.log(application);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
application = client.zero_trust.access.applications.get(
    app_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="account_id",
)
print(application)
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
  application, err := client.ZeroTrust.Access.Applications.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    zero_trust.AccessApplicationGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", application)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_application" "example_zero_trust_access_application" {
  domain = "test.example.com/admin"
  type = "self_hosted"
  zone_id = "zone_id"
  allow_authenticate_via_warp = true
  allow_iframe = true
  allowed_idps = ["699d98642c564d2e855e9661899b7252"]
  app_launcher_visible = true
  auto_redirect_to_identity = true
  cors_headers = {
    allow_all_headers = true
    allow_all_methods = true
    allow_all_origins = true
    allow_credentials = true
    allowed_headers = ["string"]
    allowed_methods = ["GET"]
    allowed_origins = ["https://example.com"]
    max_age = -1
  }
  custom_deny_message = "custom_deny_message"
  custom_deny_url = "custom_deny_url"
  custom_non_identity_deny_url = "custom_non_identity_deny_url"
  custom_pages = ["699d98642c564d2e855e9661899b7252"]
  destinations = [{
    type = "public"
    uri = "test.example.com/admin"
  }, {
    type = "public"
    uri = "test.anotherexample.com/staff"
  }, {
    cidr = "10.5.0.0/24"
    hostname = "hostname"
    l4_protocol = "tcp"
    port_range = "80-90"
    type = "private"
    vnet_id = "vnet_id"
  }, {
    cidr = "10.5.0.3/32"
    hostname = "hostname"
    l4_protocol = "tcp"
    port_range = "80"
    type = "private"
    vnet_id = "vnet_id"
  }, {
    cidr = "cidr"
    hostname = "hostname"
    l4_protocol = "tcp"
    port_range = "port_range"
    type = "private"
    vnet_id = "vnet_id"
  }]
  enable_binding_cookie = true
  http_only_cookie_attribute = true
  logo_url = "https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"
  name = "Admin Site"
  options_preflight_bypass = true
  path_cookie_attribute = true
  policies = [{
    id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    precedence = 0
  }]
  read_service_tokens_from_header = "Authorization"
  same_site_cookie_attribute = "strict"
  scim_config = {
    idp_uid = "idp_uid"
    remote_uri = "remote_uri"
    authentication = {
      password = "password"
      scheme = "httpbasic"
      user = "user"
    }
    deactivate_on_delete = true
    enabled = true
    mappings = [{
      schema = "urn:ietf:params:scim:schemas:core:2.0:User"
      enabled = true
      filter = "title pr or userType eq \"Intern\""
      operations = {
        create = true
        delete = true
        update = true
      }
      strictness = "strict"
      transform_jsonata = "$merge([$, {\'userName\': $substringBefore($.userName, \'@\') & \'+test@\' & $substringAfter($.userName, \'@\')}])"
    }]
  }
  self_hosted_domains = ["test.example.com/admin", "test.anotherexample.com/staff"]
  service_auth_401_redirect = true
  session_duration = "24h"
  skip_interstitial = true
  tags = ["engineers"]
}

resource "cloudflare_zero_trust_access_application" "infrastructure_application_with_tags" {
  account_id = "account_id"
  name       = "Production SSH"
  type       = "infrastructure"

  target_criteria = [{
    port     = 22
    protocol = "SSH"
    include = {
      target_attributes = {
        hostname = ["web-*"]
      }
      tags = {
        environment = ["production", "staging"]
      }
    }
    require = {
      tags = {
        team = ["engineering"]
      }
    }
    exclude = {
      tags = {
        environment = ["development"]
      }
    }
  }]
}

# Import an existing cloudflare_zero_trust_access_application:
# terraform import cloudflare_zero_trust_access_application.example '<{accounts|zones}/{account_id|zone_id}>/<app_id>'

data "cloudflare_zero_trust_access_application" "example_zero_trust_access_application" {
  app_id = "023e105f4ecef8ad9ca31a8372d0c353"
  account_id = "account_id"
  zone_id = "zone_id"
}
```

## Responses

### 200

Get an Access application response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "aud": "737646a56ab1df6ec9bddc7e5ca84eaf3b0768850f3ffb5d74f1534911fe3893",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "updated_at": "2014-01-01T05:20:00.12345Z",
    "allowed_idps": [
      "699d98642c564d2e855e9661899b7252"
    ],
    "destinations": [
      {
        "overrides": [
          {
            "behavior": "public",
            "path_pattern": "/health/*"
          }
        ],
        "type": "public",
        "uri": "string"
      }
    ],
    "domain": "test.example.com/admin",
    "name": "Admin Site",
    "oauth_configuration": {
      "device_authorization": {
        "enabled": false
      },
      "dynamic_client_registration": {
        "allow_any_on_localhost": true,
        "allow_any_on_loopback": true,
        "allowed_uris": [
          "https://example.com/callback",
          "com.example.app:/oauth/callback"
        ],
        "enabled": true
      },
      "enabled": true,
      "grant": {
        "access_token_lifetime": "5m",
        "session_duration": "24h"
      }
    },
    "self_hosted_domains": [
      "test.example.com/admin",
      "test.anotherexample.com/staff"
    ],
    "type": "end_user",
    "user_populations": [
      "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    ]
  }
}
```

- `errors` (`access-applications-get-an-access-application.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-applications-get-an-access-application.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-applications-get-an-access-application.response.200.errors.message`; string, required)
  - `documentation_url` (`access-applications-get-an-access-application.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-applications-get-an-access-application.response.200.errors.source`; object, optional)
    - `pointer` (`access-applications-get-an-access-application.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-applications-get-an-access-application.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-applications-get-an-access-application.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-applications-get-an-access-application.response.200.messages.message`; string, required)
  - `documentation_url` (`access-applications-get-an-access-application.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-applications-get-an-access-application.response.200.messages.source`; object, optional)
    - `pointer` (`access-applications-get-an-access-application.response.200.messages.source.pointer`; string, optional)
- `success` (`access-applications-get-an-access-application.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-applications-get-an-access-application.response.200.result`; access\_app\_response, optional)
  - every option has:
    - `aud` (`<option>.aud`; string, optional) — Audience tag.
      - maxLength: `64` · example: `"737646a56ab1df6ec9bddc7e5ca84eaf3b0768850f3ffb5d74f1534911fe3893"`
    - `created_at` (`<option>.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`<option>.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `updated_at` (`<option>.updated_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - any of the following, each adding:
    - `End User Application` (`access-applications-get-an-access-application.response.200.result.1`)
      - `oauth_configuration` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration`; object, required) — **Beta:** Optional configuration for managing an OAuth authorization flow controlled by Access. When set, Access will act as the OAuth authorization server for this application. Only compatible with OAuth clients that support [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707) (Resource Indicators for OAuth 2.0). This feature is currently in beta.
        - `device_authorization` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.device_authorization`; object, optional) — Settings for the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), which lets input-constrained devices and command-line tools obtain tokens by having the user approve the request on another device.
          - `enabled` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.device_authorization.enabled`; boolean, optional) — Whether clients can use the device authorization grant for this application. Has no effect when the OAuth configuration is disabled. Defaults to `false` if omitted.
            - default: `false`
        - `dynamic_client_registration` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.dynamic_client_registration`; object, optional) — Settings for OAuth dynamic client registration.
          - `allow_any_on_localhost` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.dynamic_client_registration.allow_any_on_localhost`; boolean, optional) — Allows any client with redirect URIs on localhost.
          - `allow_any_on_loopback` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.dynamic_client_registration.allow_any_on_loopback`; boolean, optional) — Allows any client with redirect URIs on 127.0.0.1.
          - `allowed_uris` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.dynamic_client_registration.allowed_uris`; array of string, optional) — The URIs that are allowed as redirect URIs for dynamically registered clients. HTTP and HTTPS paths may end in `/*` to match all sub-paths. Custom-scheme URIs must be explicitly configured and match exactly.
            - example: `["https://example.com/callback","com.example.app:/oauth/callback"]`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.dynamic_client_registration.enabled`; boolean, optional) — Whether dynamic client registration is enabled.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.enabled`; boolean, optional) — Managed OAuth is required for end user applications and cannot be disabled.
          - one of `true` · default: `true`
        - `grant` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.grant`; object, optional) — Settings for OAuth grant behavior.
          - `access_token_lifetime` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.grant.access_token_lifetime`; string, optional) — The lifetime of the access token. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"5m"`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.1.oauth_configuration.grant.session_duration`; string, optional) — The duration of the OAuth session. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"24h"`
      - `type` (`access-applications-get-an-access-application.response.200.result.1.type`; string, required) — The application type.
        - one of `"end_user"` · example: `"end_user"`
      - `user_populations` (`access-applications-get-an-access-application.response.200.result.1.user_populations`; array of string, required) — The single user population associated with this application.
        - maxLength: `36`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.1.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `destinations` (`access-applications-get-an-access-application.response.200.result.1.destinations`; access\_end\_user\_destinations (array), optional) — Public hostname and Workers destinations secured by Access.
        - one of the following: `access_end_user_public_destination`, `access_end_user_worker_destination`, `access_end_user_preview_worker_destination`, `access_end_user_all_workers_destination`, `access_end_user_all_preview_workers_destination`
      - `domain` (`access-applications-get-an-access-application.response.200.result.1.domain`; string, optional) — The primary hostname and path secured by Access. This domain will be displayed if the app is visible in the App Launcher.
        - example: `"test.example.com/admin"`
      - `name` (`access-applications-get-an-access-application.response.200.result.1.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `self_hosted_domains` (`access-applications-get-an-access-application.response.200.result.1.self_hosted_domains`; array of string, optional, deprecated) — List of public domains that Access will secure. This field is deprecated in favor of `destinations` and will be supported until **November 21, 2025.** If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `["test.example.com/admin","test.anotherexample.com/staff"]`
    - `Self Hosted Application` (`access-applications-get-an-access-application.response.200.result.2`)
      - `domain` (`access-applications-get-an-access-application.response.200.result.2.domain`; string, required) — The primary hostname and path secured by Access. This domain will be displayed if the app is visible in the App Launcher.
        - example: `"test.example.com/admin"`
      - `type` (`access-applications-get-an-access-application.response.200.result.2.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"self_hosted"`
      - `allow_authenticate_via_warp` (`access-applications-get-an-access-application.response.200.result.2.allow_authenticate_via_warp`; boolean, optional) — When set to true, users can authenticate to this application using their WARP session. When set to false this application will always require direct IdP authentication. This setting always overrides the organization setting for WARP authentication.
        - example: `true`
      - `allow_iframe` (`access-applications-get-an-access-application.response.200.result.2.allow_iframe`; boolean, optional) — Enables loading application content in an iFrame.
        - example: `true`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.2.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `app_launcher_visible` (`access-applications-get-an-access-application.response.200.result.2.app_launcher_visible`; boolean, optional) — Displays the application in the App Launcher.
        - default: `true` · example: `true`
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.2.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.2.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `cors_headers` (`access-applications-get-an-access-application.response.200.result.2.cors_headers`; object, optional)
        - `allow_all_headers` (`access-applications-get-an-access-application.response.200.result.2.cors_headers.allow_all_headers`; boolean, optional) — Allows all HTTP request headers.
          - example: `true`
        - `allow_all_methods` (`access-applications-get-an-access-application.response.200.result.2.cors_headers.allow_all_methods`; boolean, optional) — Allows all HTTP request methods.
        - `allow_all_origins` (`access-applications-get-an-access-application.response.200.result.2.cors_headers.allow_all_origins`; boolean, optional) — Allows all origins.
        - `allow_credentials` (`access-applications-get-an-access-application.response.200.result.2.cors_headers.allow_credentials`; boolean, optional) — When set to `true`, includes credentials (cookies, authorization headers, or TLS client certificates) with requests.
        - `allowed_headers` (`access-applications-get-an-access-application.response.200.result.2.cors_headers.allowed_headers`; array of string, optional) — Allowed HTTP request headers.
        - `allowed_methods` (`access-applications-get-an-access-application.response.200.result.2.cors_headers.allowed_methods`; array of string, optional) — Allowed HTTP request methods.
          - one of `"GET"`, `"POST"`, `"HEAD"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"OPTIONS"`, `"TRACE"`, `"PATCH"` · example: `["GET"]`
        - `allowed_origins` (`access-applications-get-an-access-application.response.200.result.2.cors_headers.allowed_origins`; array of string, optional) — Allowed origins.
          - example: `["https://example.com"]`
        - `max_age` (`access-applications-get-an-access-application.response.200.result.2.cors_headers.max_age`; number, optional) — The maximum number of seconds the results of a preflight request can be cached.
          - maximum: `86400` · minimum: `-1` · example: `-1`
      - `custom_deny_message` (`access-applications-get-an-access-application.response.200.result.2.custom_deny_message`; string, optional) — The custom error message shown to a user when they are denied access to the application.
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.2.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.2.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.2.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `destinations` (`access-applications-get-an-access-application.response.200.result.2.destinations`; access\_destinations (array), optional) — List of destinations secured by Access. This supersedes `self_hosted_domains` to allow for more flexibility in defining different types of domains. If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `[{"type":"public","uri":"test.example.com/admin"},{"type":"public","uri":"test.anotherexample.com/staff"},{"cidr":"10.5.0.0/24","port_range":"80-90","type":"private"},{"cidr":"10.5.0.3/32","port_range":"80","type":"private"},{"hostname":"private-sni.example.com","type":"private"},{"mcp_server_id":"mcp-server-1","type":"via_mcp_server_portal"},{"overrides":[{"behavior":"public","path_pattern":"/health/*"}],"type":"worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"preview_worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"all_workers"},{"type":"all_preview_workers"}]`
        - one of the following:
          - `Public destination`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.2.destinations.1.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.2.destinations.1.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.2.destinations.1.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
            - `type` (`access-applications-get-an-access-application.response.200.result.2.destinations.1.type`; string, optional)
              - one of `"public"`
            - `uri` (`access-applications-get-an-access-application.response.200.result.2.destinations.1.uri`; string, optional) — The URI of the destination. Public destinations' URIs can include a domain and path with [wildcards](https://developers.cloudflare.com/cloudflare-one/policies/access/app-paths/). Non-ASCII whitespace in the path must be percent-encoded.
          - `Private destination`
            - `cidr` (`access-applications-get-an-access-application.response.200.result.2.destinations.2.cidr`; string, optional) — The CIDR range of the destination. Single IPs will be computed as /32.
            - `hostname` (`access-applications-get-an-access-application.response.200.result.2.destinations.2.hostname`; string, optional) — The hostname of the destination. Matches a valid SNI served by an HTTPS origin.
            - `l4_protocol` (`access-applications-get-an-access-application.response.200.result.2.destinations.2.l4_protocol`; string, optional) — The L4 protocol of the destination. When omitted, both UDP and TCP traffic will match.
              - one of `"tcp"`, `"udp"`
            - `port_range` (`access-applications-get-an-access-application.response.200.result.2.destinations.2.port_range`; string, optional) — The port range of the destination. Can be a single port or a range of ports. When omitted, all ports will match.
            - `type` (`access-applications-get-an-access-application.response.200.result.2.destinations.2.type`; string, optional)
              - one of `"private"`
            - `vnet_id` (`access-applications-get-an-access-application.response.200.result.2.destinations.2.vnet_id`; string, optional) — The VNET ID to match the destination. When omitted, all VNETs will match.
          - `Via MCP Server Portal destination`
            - `mcp_server_id` (`access-applications-get-an-access-application.response.200.result.2.destinations.3.mcp_server_id`; string, optional) — The MCP server id configured in ai-controls.
            - `type` (`access-applications-get-an-access-application.response.200.result.2.destinations.3.type`; string, optional)
              - one of `"via_mcp_server_portal"`
          - `Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.2.destinations.4.type`; string, required)
              - one of `"worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.2.destinations.4.worker_id`; string, required) — The ID of the Cloudflare Worker to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.2.destinations.4.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.2.destinations.4.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.2.destinations.4.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `Preview Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.2.destinations.5.type`; string, required)
              - one of `"preview_worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.2.destinations.5.worker_id`; string, required) — The ID of the Cloudflare Worker whose preview deployments to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.2.destinations.5.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.2.destinations.5.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.2.destinations.5.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.2.destinations.6.type`; string, required)
              - one of `"all_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.2.destinations.6.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.2.destinations.6.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.2.destinations.6.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Preview Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.2.destinations.7.type`; string, required)
              - one of `"all_preview_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.2.destinations.7.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.2.destinations.7.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.2.destinations.7.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
      - `eager_redirect_cookie_setting` (`access-applications-get-an-access-application.response.200.result.2.eager_redirect_cookie_setting`; boolean, optional) — Preemptively sets the Access session cookie on every hostname in a multi-hostname self-hosted application during the initial redirect chain, rather than setting it lazily on first visit. Defaults to true. Set to false to disable the eager redirect cookie behavior.
        - default: `true` · example: `true`
      - `enable_binding_cookie` (`access-applications-get-an-access-application.response.200.result.2.enable_binding_cookie`; boolean, optional) — Enables the binding cookie, which increases security against compromised authorization tokens and CSRF attacks.
        - default: `false`
      - `http_only_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.2.http_only_cookie_attribute`; boolean, optional) — Enables the HttpOnly cookie attribute, which increases security against XSS attacks.
        - default: `true` · example: `true`
      - `logo_url` (`access-applications-get-an-access-application.response.200.result.2.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `mfa_config` (`access-applications-get-an-access-application.response.200.result.2.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
        - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.2.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
          - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
        - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.2.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
          - example: `false`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.2.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
          - example: `"24h"`
      - `name` (`access-applications-get-an-access-application.response.200.result.2.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `oauth_configuration` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration`; object, optional) — **Beta:** Optional configuration for managing an OAuth authorization flow controlled by Access. When set, Access will act as the OAuth authorization server for this application. Only compatible with OAuth clients that support [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707) (Resource Indicators for OAuth 2.0). This feature is currently in beta.
        - `device_authorization` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.device_authorization`; object, optional) — Settings for the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), which lets input-constrained devices and command-line tools obtain tokens by having the user approve the request on another device.
          - `enabled` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.device_authorization.enabled`; boolean, optional) — Whether clients can use the device authorization grant for this application. Has no effect when the OAuth configuration is disabled. Defaults to `false` if omitted.
            - default: `false`
        - `dynamic_client_registration` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.dynamic_client_registration`; object, optional) — Settings for OAuth dynamic client registration.
          - `allow_any_on_localhost` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.dynamic_client_registration.allow_any_on_localhost`; boolean, optional) — Allows any client with redirect URIs on localhost.
          - `allow_any_on_loopback` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.dynamic_client_registration.allow_any_on_loopback`; boolean, optional) — Allows any client with redirect URIs on 127.0.0.1.
          - `allowed_uris` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.dynamic_client_registration.allowed_uris`; array of string, optional) — The URIs that are allowed as redirect URIs for dynamically registered clients. HTTP and HTTPS paths may end in `/*` to match all sub-paths. Custom-scheme URIs must be explicitly configured and match exactly.
            - example: `["https://example.com/callback","com.example.app:/oauth/callback"]`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.dynamic_client_registration.enabled`; boolean, optional) — Whether dynamic client registration is enabled.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.enabled`; boolean, optional) — Whether the OAuth configuration is enabled for this application. When set to `false`, Access will not handle OAuth for this application. Defaults to `true` if omitted.
          - default: `true`
        - `grant` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.grant`; object, optional) — Settings for OAuth grant behavior.
          - `access_token_lifetime` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.grant.access_token_lifetime`; string, optional) — The lifetime of the access token. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"5m"`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.2.oauth_configuration.grant.session_duration`; string, optional) — The duration of the OAuth session. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"24h"`
      - `options_preflight_bypass` (`access-applications-get-an-access-application.response.200.result.2.options_preflight_bypass`; boolean, optional) — Allows options preflight requests to bypass Access authentication and go directly to the origin. Cannot turn on if cors_headers is set.
        - example: `true`
      - `path_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.2.path_cookie_attribute`; boolean, optional) — Enables cookie paths to scope an application's JWT to the application path. If disabled, the JWT will scope to the hostname by default
        - default: `false` · example: `true`
      - `read_service_tokens_from_header` (`access-applications-get-an-access-application.response.200.result.2.read_service_tokens_from_header`; string, optional) — Allows matching Access Service Tokens passed HTTP in a single header with this name. This works as an alternative to the (CF-Access-Client-Id, CF-Access-Client-Secret) pair of headers. The header value will be interpreted as a json object similar to: { "cf-access-client-id": "88bf3b6d86161464f6509f7219099e57.access.example.com", "cf-access-client-secret": "bdd31cbc4dec990953e39163fbbb194c93313ca9f0a6e420346af9d326b1d2a5" }
        - example: `"Authorization"`
      - `same_site_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.2.same_site_cookie_attribute`; string, optional) — Sets the SameSite cookie setting, which provides increased security against CSRF attacks.
        - example: `"strict"`
      - `scim_config` (`access-applications-get-an-access-application.response.200.result.2.scim_config`; object, optional) — Configuration for provisioning to this application via SCIM. This is currently in closed beta.
        - `idp_uid` (`access-applications-get-an-access-application.response.200.result.2.scim_config.idp_uid`; string, required) — The UID of the IdP to use as the source for SCIM resources to provision to this application.
        - `remote_uri` (`access-applications-get-an-access-application.response.200.result.2.scim_config.remote_uri`; string, required) — The base URI for the application's SCIM-compatible API.
        - `authentication` (`access-applications-get-an-access-application.response.200.result.2.scim_config.authentication`; one of, optional)
          - one of the following: `access_scim_config_single_authentication`, `access_scim_config_multi_authentication`
        - `deactivate_on_delete` (`access-applications-get-an-access-application.response.200.result.2.scim_config.deactivate_on_delete`; boolean, optional) — If false, propagates DELETE requests to the target application for SCIM resources. If true, sets 'active' to false on the SCIM resource. Note: Some targets do not support DELETE operations.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.2.scim_config.enabled`; boolean, optional) — Whether SCIM provisioning is turned on for this application.
        - `mappings` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings`; array of object, optional) — A list of mappings to apply to SCIM resources before provisioning them in this application. These can transform or filter the resources to be provisioned.
          - `schema` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.schema`; string, required) — Which SCIM resource type this mapping applies to.
            - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.enabled`; boolean, optional) — Whether or not this mapping is enabled.
          - `filter` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.filter`; string, optional) — A [SCIM filter expression](https://datatracker.ietf.org/doc/html/rfc7644#section-3.4.2.2) that matches resources that should be provisioned to this application.
            - example: `"title pr or userType eq \"Intern\""`
          - `operations` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.operations`; object, optional) — Whether or not this mapping applies to creates, updates, or deletes.
            - `create` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.operations.create`; boolean, optional) — Whether or not this mapping applies to create (POST) operations.
            - `delete` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.operations.delete`; boolean, optional) — Whether or not this mapping applies to DELETE operations.
            - `update` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.operations.update`; boolean, optional) — Whether or not this mapping applies to update (PATCH/PUT) operations.
          - `strictness` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.strictness`; string, optional) — The level of adherence to outbound resource schemas when provisioning to this mapping. ‘Strict’ removes unknown values, while ‘passthrough’ passes unknown values to the target.
            - one of `"strict"`, `"passthrough"`
          - `transform_jsonata` (`access-applications-get-an-access-application.response.200.result.2.scim_config.mappings.transform_jsonata`; string, optional) — A [JSONata](https://jsonata.org/) expression that transforms the resource before provisioning it in the application.
            - example: `"$merge([$, {'userName': $substringBefore($.userName, '@') & '+test@' & $substringAfter($.userName, '@')}])"`
      - `self_hosted_domains` (`access-applications-get-an-access-application.response.200.result.2.self_hosted_domains`; array of string, optional, deprecated) — List of public domains that Access will secure. This field is deprecated in favor of `destinations` and will be supported until **November 21, 2025.** If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `["test.example.com/admin","test.anotherexample.com/staff"]`
      - `service_auth_401_redirect` (`access-applications-get-an-access-application.response.200.result.2.service_auth_401_redirect`; boolean, optional) — Returns a 401 status code when the request is blocked by a Service Auth policy.
        - example: `true`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.2.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `skip_interstitial` (`access-applications-get-an-access-application.response.200.result.2.skip_interstitial`; boolean, optional) — Enables automatic authentication through cloudflared.
        - example: `true`
      - `tags` (`access-applications-get-an-access-application.response.200.result.2.tags`; array of string, optional) — The tags you want assigned to an application. Tags are used to filter applications in the App Launcher dashboard.
        - default: `[]`
      - `use_clientless_isolation_app_launcher_url` (`access-applications-get-an-access-application.response.200.result.2.use_clientless_isolation_app_launcher_url`; boolean, optional) — Determines if users can access this application via a clientless browser isolation URL. This allows users to access private domains without connecting to Gateway. The option requires Clientless Browser Isolation to be set up with policies that allow users of this application.
        - default: `false` · example: `false`
      - `policies` (`access-applications-get-an-access-application.response.200.result.2.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.2.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.2.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.2.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.2.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.2.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.2.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.2.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.2.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.2.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.2.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.2.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.2.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.2.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.2.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.2.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.2.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.2.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.2.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.2.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.2.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.2.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.2.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.2.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.2.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.2.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.2.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.2.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.2.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `SaaS Application` (`access-applications-get-an-access-application.response.200.result.3`)
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.3.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `app_launcher_visible` (`access-applications-get-an-access-application.response.200.result.3.app_launcher_visible`; boolean, optional) — Displays the application in the App Launcher.
        - default: `true` · example: `true`
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.3.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.3.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.3.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `logo_url` (`access-applications-get-an-access-application.response.200.result.3.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `name` (`access-applications-get-an-access-application.response.200.result.3.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `saas_app` (`access-applications-get-an-access-application.response.200.result.3.saas_app`; one of, optional)
        - one of the following: `access_saml_saas_app`, `access_oidc_saas_app`
      - `scim_config` (`access-applications-get-an-access-application.response.200.result.3.scim_config`; object, optional) — Configuration for provisioning to this application via SCIM. This is currently in closed beta.
        - `idp_uid` (`access-applications-get-an-access-application.response.200.result.3.scim_config.idp_uid`; string, required) — The UID of the IdP to use as the source for SCIM resources to provision to this application.
        - `remote_uri` (`access-applications-get-an-access-application.response.200.result.3.scim_config.remote_uri`; string, required) — The base URI for the application's SCIM-compatible API.
        - `authentication` (`access-applications-get-an-access-application.response.200.result.3.scim_config.authentication`; one of, optional)
          - one of the following: `access_scim_config_single_authentication`, `access_scim_config_multi_authentication`
        - `deactivate_on_delete` (`access-applications-get-an-access-application.response.200.result.3.scim_config.deactivate_on_delete`; boolean, optional) — If false, propagates DELETE requests to the target application for SCIM resources. If true, sets 'active' to false on the SCIM resource. Note: Some targets do not support DELETE operations.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.3.scim_config.enabled`; boolean, optional) — Whether SCIM provisioning is turned on for this application.
        - `mappings` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings`; array of object, optional) — A list of mappings to apply to SCIM resources before provisioning them in this application. These can transform or filter the resources to be provisioned.
          - `schema` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.schema`; string, required) — Which SCIM resource type this mapping applies to.
            - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.enabled`; boolean, optional) — Whether or not this mapping is enabled.
          - `filter` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.filter`; string, optional) — A [SCIM filter expression](https://datatracker.ietf.org/doc/html/rfc7644#section-3.4.2.2) that matches resources that should be provisioned to this application.
            - example: `"title pr or userType eq \"Intern\""`
          - `operations` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.operations`; object, optional) — Whether or not this mapping applies to creates, updates, or deletes.
            - `create` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.operations.create`; boolean, optional) — Whether or not this mapping applies to create (POST) operations.
            - `delete` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.operations.delete`; boolean, optional) — Whether or not this mapping applies to DELETE operations.
            - `update` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.operations.update`; boolean, optional) — Whether or not this mapping applies to update (PATCH/PUT) operations.
          - `strictness` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.strictness`; string, optional) — The level of adherence to outbound resource schemas when provisioning to this mapping. ‘Strict’ removes unknown values, while ‘passthrough’ passes unknown values to the target.
            - one of `"strict"`, `"passthrough"`
          - `transform_jsonata` (`access-applications-get-an-access-application.response.200.result.3.scim_config.mappings.transform_jsonata`; string, optional) — A [JSONata](https://jsonata.org/) expression that transforms the resource before provisioning it in the application.
            - example: `"$merge([$, {'userName': $substringBefore($.userName, '@') & '+test@' & $substringAfter($.userName, '@')}])"`
      - `tags` (`access-applications-get-an-access-application.response.200.result.3.tags`; array of string, optional) — The tags you want assigned to an application. Tags are used to filter applications in the App Launcher dashboard.
        - default: `[]`
      - `type` (`access-applications-get-an-access-application.response.200.result.3.type`; string, optional) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"saas"`
      - `policies` (`access-applications-get-an-access-application.response.200.result.3.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.3.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.3.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.3.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.3.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.3.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.3.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.3.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.3.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.3.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.3.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.3.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.3.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.3.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.3.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.3.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.3.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.3.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.3.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.3.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.3.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.3.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.3.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.3.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.3.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.3.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.3.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.3.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.3.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `Browser SSH Application` (`access-applications-get-an-access-application.response.200.result.4`)
      - `domain` (`access-applications-get-an-access-application.response.200.result.4.domain`; string, required) — The primary hostname and path secured by Access. This domain will be displayed if the app is visible in the App Launcher.
        - example: `"test.example.com/admin"`
      - `type` (`access-applications-get-an-access-application.response.200.result.4.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"ssh"`
      - `allow_authenticate_via_warp` (`access-applications-get-an-access-application.response.200.result.4.allow_authenticate_via_warp`; boolean, optional) — When set to true, users can authenticate to this application using their WARP session. When set to false this application will always require direct IdP authentication. This setting always overrides the organization setting for WARP authentication.
        - example: `true`
      - `allow_iframe` (`access-applications-get-an-access-application.response.200.result.4.allow_iframe`; boolean, optional) — Enables loading application content in an iFrame.
        - example: `true`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.4.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `app_launcher_visible` (`access-applications-get-an-access-application.response.200.result.4.app_launcher_visible`; boolean, optional) — Displays the application in the App Launcher.
        - default: `true` · example: `true`
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.4.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.4.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `cors_headers` (`access-applications-get-an-access-application.response.200.result.4.cors_headers`; object, optional)
        - `allow_all_headers` (`access-applications-get-an-access-application.response.200.result.4.cors_headers.allow_all_headers`; boolean, optional) — Allows all HTTP request headers.
          - example: `true`
        - `allow_all_methods` (`access-applications-get-an-access-application.response.200.result.4.cors_headers.allow_all_methods`; boolean, optional) — Allows all HTTP request methods.
        - `allow_all_origins` (`access-applications-get-an-access-application.response.200.result.4.cors_headers.allow_all_origins`; boolean, optional) — Allows all origins.
        - `allow_credentials` (`access-applications-get-an-access-application.response.200.result.4.cors_headers.allow_credentials`; boolean, optional) — When set to `true`, includes credentials (cookies, authorization headers, or TLS client certificates) with requests.
        - `allowed_headers` (`access-applications-get-an-access-application.response.200.result.4.cors_headers.allowed_headers`; array of string, optional) — Allowed HTTP request headers.
        - `allowed_methods` (`access-applications-get-an-access-application.response.200.result.4.cors_headers.allowed_methods`; array of string, optional) — Allowed HTTP request methods.
          - one of `"GET"`, `"POST"`, `"HEAD"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"OPTIONS"`, `"TRACE"`, `"PATCH"` · example: `["GET"]`
        - `allowed_origins` (`access-applications-get-an-access-application.response.200.result.4.cors_headers.allowed_origins`; array of string, optional) — Allowed origins.
          - example: `["https://example.com"]`
        - `max_age` (`access-applications-get-an-access-application.response.200.result.4.cors_headers.max_age`; number, optional) — The maximum number of seconds the results of a preflight request can be cached.
          - maximum: `86400` · minimum: `-1` · example: `-1`
      - `custom_deny_message` (`access-applications-get-an-access-application.response.200.result.4.custom_deny_message`; string, optional) — The custom error message shown to a user when they are denied access to the application.
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.4.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.4.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.4.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `destinations` (`access-applications-get-an-access-application.response.200.result.4.destinations`; access\_destinations (array), optional) — List of destinations secured by Access. This supersedes `self_hosted_domains` to allow for more flexibility in defining different types of domains. If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `[{"type":"public","uri":"test.example.com/admin"},{"type":"public","uri":"test.anotherexample.com/staff"},{"cidr":"10.5.0.0/24","port_range":"80-90","type":"private"},{"cidr":"10.5.0.3/32","port_range":"80","type":"private"},{"hostname":"private-sni.example.com","type":"private"},{"mcp_server_id":"mcp-server-1","type":"via_mcp_server_portal"},{"overrides":[{"behavior":"public","path_pattern":"/health/*"}],"type":"worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"preview_worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"all_workers"},{"type":"all_preview_workers"}]`
        - one of the following:
          - `Public destination`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.4.destinations.1.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.4.destinations.1.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.4.destinations.1.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
            - `type` (`access-applications-get-an-access-application.response.200.result.4.destinations.1.type`; string, optional)
              - one of `"public"`
            - `uri` (`access-applications-get-an-access-application.response.200.result.4.destinations.1.uri`; string, optional) — The URI of the destination. Public destinations' URIs can include a domain and path with [wildcards](https://developers.cloudflare.com/cloudflare-one/policies/access/app-paths/). Non-ASCII whitespace in the path must be percent-encoded.
          - `Private destination`
            - `cidr` (`access-applications-get-an-access-application.response.200.result.4.destinations.2.cidr`; string, optional) — The CIDR range of the destination. Single IPs will be computed as /32.
            - `hostname` (`access-applications-get-an-access-application.response.200.result.4.destinations.2.hostname`; string, optional) — The hostname of the destination. Matches a valid SNI served by an HTTPS origin.
            - `l4_protocol` (`access-applications-get-an-access-application.response.200.result.4.destinations.2.l4_protocol`; string, optional) — The L4 protocol of the destination. When omitted, both UDP and TCP traffic will match.
              - one of `"tcp"`, `"udp"`
            - `port_range` (`access-applications-get-an-access-application.response.200.result.4.destinations.2.port_range`; string, optional) — The port range of the destination. Can be a single port or a range of ports. When omitted, all ports will match.
            - `type` (`access-applications-get-an-access-application.response.200.result.4.destinations.2.type`; string, optional)
              - one of `"private"`
            - `vnet_id` (`access-applications-get-an-access-application.response.200.result.4.destinations.2.vnet_id`; string, optional) — The VNET ID to match the destination. When omitted, all VNETs will match.
          - `Via MCP Server Portal destination`
            - `mcp_server_id` (`access-applications-get-an-access-application.response.200.result.4.destinations.3.mcp_server_id`; string, optional) — The MCP server id configured in ai-controls.
            - `type` (`access-applications-get-an-access-application.response.200.result.4.destinations.3.type`; string, optional)
              - one of `"via_mcp_server_portal"`
          - `Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.4.destinations.4.type`; string, required)
              - one of `"worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.4.destinations.4.worker_id`; string, required) — The ID of the Cloudflare Worker to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.4.destinations.4.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.4.destinations.4.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.4.destinations.4.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `Preview Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.4.destinations.5.type`; string, required)
              - one of `"preview_worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.4.destinations.5.worker_id`; string, required) — The ID of the Cloudflare Worker whose preview deployments to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.4.destinations.5.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.4.destinations.5.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.4.destinations.5.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.4.destinations.6.type`; string, required)
              - one of `"all_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.4.destinations.6.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.4.destinations.6.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.4.destinations.6.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Preview Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.4.destinations.7.type`; string, required)
              - one of `"all_preview_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.4.destinations.7.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.4.destinations.7.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.4.destinations.7.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
      - `eager_redirect_cookie_setting` (`access-applications-get-an-access-application.response.200.result.4.eager_redirect_cookie_setting`; boolean, optional) — Preemptively sets the Access session cookie on every hostname in a multi-hostname self-hosted application during the initial redirect chain, rather than setting it lazily on first visit. Defaults to true. Set to false to disable the eager redirect cookie behavior.
        - default: `true` · example: `true`
      - `enable_binding_cookie` (`access-applications-get-an-access-application.response.200.result.4.enable_binding_cookie`; boolean, optional) — Enables the binding cookie, which increases security against compromised authorization tokens and CSRF attacks.
        - default: `false`
      - `http_only_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.4.http_only_cookie_attribute`; boolean, optional) — Enables the HttpOnly cookie attribute, which increases security against XSS attacks.
        - default: `true` · example: `true`
      - `logo_url` (`access-applications-get-an-access-application.response.200.result.4.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `mfa_config` (`access-applications-get-an-access-application.response.200.result.4.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
        - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.4.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
          - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
        - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.4.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
          - example: `false`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.4.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
          - example: `"24h"`
      - `name` (`access-applications-get-an-access-application.response.200.result.4.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `oauth_configuration` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration`; object, optional) — **Beta:** Optional configuration for managing an OAuth authorization flow controlled by Access. When set, Access will act as the OAuth authorization server for this application. Only compatible with OAuth clients that support [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707) (Resource Indicators for OAuth 2.0). This feature is currently in beta.
        - `device_authorization` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.device_authorization`; object, optional) — Settings for the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), which lets input-constrained devices and command-line tools obtain tokens by having the user approve the request on another device.
          - `enabled` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.device_authorization.enabled`; boolean, optional) — Whether clients can use the device authorization grant for this application. Has no effect when the OAuth configuration is disabled. Defaults to `false` if omitted.
            - default: `false`
        - `dynamic_client_registration` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.dynamic_client_registration`; object, optional) — Settings for OAuth dynamic client registration.
          - `allow_any_on_localhost` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.dynamic_client_registration.allow_any_on_localhost`; boolean, optional) — Allows any client with redirect URIs on localhost.
          - `allow_any_on_loopback` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.dynamic_client_registration.allow_any_on_loopback`; boolean, optional) — Allows any client with redirect URIs on 127.0.0.1.
          - `allowed_uris` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.dynamic_client_registration.allowed_uris`; array of string, optional) — The URIs that are allowed as redirect URIs for dynamically registered clients. HTTP and HTTPS paths may end in `/*` to match all sub-paths. Custom-scheme URIs must be explicitly configured and match exactly.
            - example: `["https://example.com/callback","com.example.app:/oauth/callback"]`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.dynamic_client_registration.enabled`; boolean, optional) — Whether dynamic client registration is enabled.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.enabled`; boolean, optional) — Whether the OAuth configuration is enabled for this application. When set to `false`, Access will not handle OAuth for this application. Defaults to `true` if omitted.
          - default: `true`
        - `grant` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.grant`; object, optional) — Settings for OAuth grant behavior.
          - `access_token_lifetime` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.grant.access_token_lifetime`; string, optional) — The lifetime of the access token. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"5m"`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.4.oauth_configuration.grant.session_duration`; string, optional) — The duration of the OAuth session. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"24h"`
      - `options_preflight_bypass` (`access-applications-get-an-access-application.response.200.result.4.options_preflight_bypass`; boolean, optional) — Allows options preflight requests to bypass Access authentication and go directly to the origin. Cannot turn on if cors_headers is set.
        - example: `true`
      - `path_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.4.path_cookie_attribute`; boolean, optional) — Enables cookie paths to scope an application's JWT to the application path. If disabled, the JWT will scope to the hostname by default
        - default: `false` · example: `true`
      - `read_service_tokens_from_header` (`access-applications-get-an-access-application.response.200.result.4.read_service_tokens_from_header`; string, optional) — Allows matching Access Service Tokens passed HTTP in a single header with this name. This works as an alternative to the (CF-Access-Client-Id, CF-Access-Client-Secret) pair of headers. The header value will be interpreted as a json object similar to: { "cf-access-client-id": "88bf3b6d86161464f6509f7219099e57.access.example.com", "cf-access-client-secret": "bdd31cbc4dec990953e39163fbbb194c93313ca9f0a6e420346af9d326b1d2a5" }
        - example: `"Authorization"`
      - `same_site_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.4.same_site_cookie_attribute`; string, optional) — Sets the SameSite cookie setting, which provides increased security against CSRF attacks.
        - example: `"strict"`
      - `scim_config` (`access-applications-get-an-access-application.response.200.result.4.scim_config`; object, optional) — Configuration for provisioning to this application via SCIM. This is currently in closed beta.
        - `idp_uid` (`access-applications-get-an-access-application.response.200.result.4.scim_config.idp_uid`; string, required) — The UID of the IdP to use as the source for SCIM resources to provision to this application.
        - `remote_uri` (`access-applications-get-an-access-application.response.200.result.4.scim_config.remote_uri`; string, required) — The base URI for the application's SCIM-compatible API.
        - `authentication` (`access-applications-get-an-access-application.response.200.result.4.scim_config.authentication`; one of, optional)
          - one of the following: `access_scim_config_single_authentication`, `access_scim_config_multi_authentication`
        - `deactivate_on_delete` (`access-applications-get-an-access-application.response.200.result.4.scim_config.deactivate_on_delete`; boolean, optional) — If false, propagates DELETE requests to the target application for SCIM resources. If true, sets 'active' to false on the SCIM resource. Note: Some targets do not support DELETE operations.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.4.scim_config.enabled`; boolean, optional) — Whether SCIM provisioning is turned on for this application.
        - `mappings` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings`; array of object, optional) — A list of mappings to apply to SCIM resources before provisioning them in this application. These can transform or filter the resources to be provisioned.
          - `schema` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.schema`; string, required) — Which SCIM resource type this mapping applies to.
            - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.enabled`; boolean, optional) — Whether or not this mapping is enabled.
          - `filter` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.filter`; string, optional) — A [SCIM filter expression](https://datatracker.ietf.org/doc/html/rfc7644#section-3.4.2.2) that matches resources that should be provisioned to this application.
            - example: `"title pr or userType eq \"Intern\""`
          - `operations` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.operations`; object, optional) — Whether or not this mapping applies to creates, updates, or deletes.
            - `create` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.operations.create`; boolean, optional) — Whether or not this mapping applies to create (POST) operations.
            - `delete` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.operations.delete`; boolean, optional) — Whether or not this mapping applies to DELETE operations.
            - `update` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.operations.update`; boolean, optional) — Whether or not this mapping applies to update (PATCH/PUT) operations.
          - `strictness` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.strictness`; string, optional) — The level of adherence to outbound resource schemas when provisioning to this mapping. ‘Strict’ removes unknown values, while ‘passthrough’ passes unknown values to the target.
            - one of `"strict"`, `"passthrough"`
          - `transform_jsonata` (`access-applications-get-an-access-application.response.200.result.4.scim_config.mappings.transform_jsonata`; string, optional) — A [JSONata](https://jsonata.org/) expression that transforms the resource before provisioning it in the application.
            - example: `"$merge([$, {'userName': $substringBefore($.userName, '@') & '+test@' & $substringAfter($.userName, '@')}])"`
      - `self_hosted_domains` (`access-applications-get-an-access-application.response.200.result.4.self_hosted_domains`; array of string, optional, deprecated) — List of public domains that Access will secure. This field is deprecated in favor of `destinations` and will be supported until **November 21, 2025.** If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `["test.example.com/admin","test.anotherexample.com/staff"]`
      - `service_auth_401_redirect` (`access-applications-get-an-access-application.response.200.result.4.service_auth_401_redirect`; boolean, optional) — Returns a 401 status code when the request is blocked by a Service Auth policy.
        - example: `true`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.4.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `skip_interstitial` (`access-applications-get-an-access-application.response.200.result.4.skip_interstitial`; boolean, optional) — Enables automatic authentication through cloudflared.
        - example: `true`
      - `tags` (`access-applications-get-an-access-application.response.200.result.4.tags`; array of string, optional) — The tags you want assigned to an application. Tags are used to filter applications in the App Launcher dashboard.
        - default: `[]`
      - `use_clientless_isolation_app_launcher_url` (`access-applications-get-an-access-application.response.200.result.4.use_clientless_isolation_app_launcher_url`; boolean, optional) — Determines if users can access this application via a clientless browser isolation URL. This allows users to access private domains without connecting to Gateway. The option requires Clientless Browser Isolation to be set up with policies that allow users of this application.
        - default: `false` · example: `false`
      - `policies` (`access-applications-get-an-access-application.response.200.result.4.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.4.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.4.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.4.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.4.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.4.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.4.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.4.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.4.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.4.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.4.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.4.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.4.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.4.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.4.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.4.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.4.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.4.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.4.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.4.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.4.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.4.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.4.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.4.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.4.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.4.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.4.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.4.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.4.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `Browser VNC Application` (`access-applications-get-an-access-application.response.200.result.5`)
      - `domain` (`access-applications-get-an-access-application.response.200.result.5.domain`; string, required) — The primary hostname and path secured by Access. This domain will be displayed if the app is visible in the App Launcher.
        - example: `"test.example.com/admin"`
      - `type` (`access-applications-get-an-access-application.response.200.result.5.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"vnc"`
      - `allow_authenticate_via_warp` (`access-applications-get-an-access-application.response.200.result.5.allow_authenticate_via_warp`; boolean, optional) — When set to true, users can authenticate to this application using their WARP session. When set to false this application will always require direct IdP authentication. This setting always overrides the organization setting for WARP authentication.
        - example: `true`
      - `allow_iframe` (`access-applications-get-an-access-application.response.200.result.5.allow_iframe`; boolean, optional) — Enables loading application content in an iFrame.
        - example: `true`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.5.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `app_launcher_visible` (`access-applications-get-an-access-application.response.200.result.5.app_launcher_visible`; boolean, optional) — Displays the application in the App Launcher.
        - default: `true` · example: `true`
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.5.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.5.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `cors_headers` (`access-applications-get-an-access-application.response.200.result.5.cors_headers`; object, optional)
        - `allow_all_headers` (`access-applications-get-an-access-application.response.200.result.5.cors_headers.allow_all_headers`; boolean, optional) — Allows all HTTP request headers.
          - example: `true`
        - `allow_all_methods` (`access-applications-get-an-access-application.response.200.result.5.cors_headers.allow_all_methods`; boolean, optional) — Allows all HTTP request methods.
        - `allow_all_origins` (`access-applications-get-an-access-application.response.200.result.5.cors_headers.allow_all_origins`; boolean, optional) — Allows all origins.
        - `allow_credentials` (`access-applications-get-an-access-application.response.200.result.5.cors_headers.allow_credentials`; boolean, optional) — When set to `true`, includes credentials (cookies, authorization headers, or TLS client certificates) with requests.
        - `allowed_headers` (`access-applications-get-an-access-application.response.200.result.5.cors_headers.allowed_headers`; array of string, optional) — Allowed HTTP request headers.
        - `allowed_methods` (`access-applications-get-an-access-application.response.200.result.5.cors_headers.allowed_methods`; array of string, optional) — Allowed HTTP request methods.
          - one of `"GET"`, `"POST"`, `"HEAD"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"OPTIONS"`, `"TRACE"`, `"PATCH"` · example: `["GET"]`
        - `allowed_origins` (`access-applications-get-an-access-application.response.200.result.5.cors_headers.allowed_origins`; array of string, optional) — Allowed origins.
          - example: `["https://example.com"]`
        - `max_age` (`access-applications-get-an-access-application.response.200.result.5.cors_headers.max_age`; number, optional) — The maximum number of seconds the results of a preflight request can be cached.
          - maximum: `86400` · minimum: `-1` · example: `-1`
      - `custom_deny_message` (`access-applications-get-an-access-application.response.200.result.5.custom_deny_message`; string, optional) — The custom error message shown to a user when they are denied access to the application.
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.5.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.5.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.5.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `destinations` (`access-applications-get-an-access-application.response.200.result.5.destinations`; access\_destinations (array), optional) — List of destinations secured by Access. This supersedes `self_hosted_domains` to allow for more flexibility in defining different types of domains. If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `[{"type":"public","uri":"test.example.com/admin"},{"type":"public","uri":"test.anotherexample.com/staff"},{"cidr":"10.5.0.0/24","port_range":"80-90","type":"private"},{"cidr":"10.5.0.3/32","port_range":"80","type":"private"},{"hostname":"private-sni.example.com","type":"private"},{"mcp_server_id":"mcp-server-1","type":"via_mcp_server_portal"},{"overrides":[{"behavior":"public","path_pattern":"/health/*"}],"type":"worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"preview_worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"all_workers"},{"type":"all_preview_workers"}]`
        - one of the following:
          - `Public destination`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.5.destinations.1.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.5.destinations.1.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.5.destinations.1.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
            - `type` (`access-applications-get-an-access-application.response.200.result.5.destinations.1.type`; string, optional)
              - one of `"public"`
            - `uri` (`access-applications-get-an-access-application.response.200.result.5.destinations.1.uri`; string, optional) — The URI of the destination. Public destinations' URIs can include a domain and path with [wildcards](https://developers.cloudflare.com/cloudflare-one/policies/access/app-paths/). Non-ASCII whitespace in the path must be percent-encoded.
          - `Private destination`
            - `cidr` (`access-applications-get-an-access-application.response.200.result.5.destinations.2.cidr`; string, optional) — The CIDR range of the destination. Single IPs will be computed as /32.
            - `hostname` (`access-applications-get-an-access-application.response.200.result.5.destinations.2.hostname`; string, optional) — The hostname of the destination. Matches a valid SNI served by an HTTPS origin.
            - `l4_protocol` (`access-applications-get-an-access-application.response.200.result.5.destinations.2.l4_protocol`; string, optional) — The L4 protocol of the destination. When omitted, both UDP and TCP traffic will match.
              - one of `"tcp"`, `"udp"`
            - `port_range` (`access-applications-get-an-access-application.response.200.result.5.destinations.2.port_range`; string, optional) — The port range of the destination. Can be a single port or a range of ports. When omitted, all ports will match.
            - `type` (`access-applications-get-an-access-application.response.200.result.5.destinations.2.type`; string, optional)
              - one of `"private"`
            - `vnet_id` (`access-applications-get-an-access-application.response.200.result.5.destinations.2.vnet_id`; string, optional) — The VNET ID to match the destination. When omitted, all VNETs will match.
          - `Via MCP Server Portal destination`
            - `mcp_server_id` (`access-applications-get-an-access-application.response.200.result.5.destinations.3.mcp_server_id`; string, optional) — The MCP server id configured in ai-controls.
            - `type` (`access-applications-get-an-access-application.response.200.result.5.destinations.3.type`; string, optional)
              - one of `"via_mcp_server_portal"`
          - `Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.5.destinations.4.type`; string, required)
              - one of `"worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.5.destinations.4.worker_id`; string, required) — The ID of the Cloudflare Worker to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.5.destinations.4.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.5.destinations.4.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.5.destinations.4.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `Preview Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.5.destinations.5.type`; string, required)
              - one of `"preview_worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.5.destinations.5.worker_id`; string, required) — The ID of the Cloudflare Worker whose preview deployments to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.5.destinations.5.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.5.destinations.5.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.5.destinations.5.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.5.destinations.6.type`; string, required)
              - one of `"all_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.5.destinations.6.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.5.destinations.6.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.5.destinations.6.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Preview Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.5.destinations.7.type`; string, required)
              - one of `"all_preview_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.5.destinations.7.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.5.destinations.7.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.5.destinations.7.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
      - `eager_redirect_cookie_setting` (`access-applications-get-an-access-application.response.200.result.5.eager_redirect_cookie_setting`; boolean, optional) — Preemptively sets the Access session cookie on every hostname in a multi-hostname self-hosted application during the initial redirect chain, rather than setting it lazily on first visit. Defaults to true. Set to false to disable the eager redirect cookie behavior.
        - default: `true` · example: `true`
      - `enable_binding_cookie` (`access-applications-get-an-access-application.response.200.result.5.enable_binding_cookie`; boolean, optional) — Enables the binding cookie, which increases security against compromised authorization tokens and CSRF attacks.
        - default: `false`
      - `http_only_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.5.http_only_cookie_attribute`; boolean, optional) — Enables the HttpOnly cookie attribute, which increases security against XSS attacks.
        - default: `true` · example: `true`
      - `logo_url` (`access-applications-get-an-access-application.response.200.result.5.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `mfa_config` (`access-applications-get-an-access-application.response.200.result.5.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
        - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.5.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
          - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
        - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.5.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
          - example: `false`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.5.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
          - example: `"24h"`
      - `name` (`access-applications-get-an-access-application.response.200.result.5.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `oauth_configuration` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration`; object, optional) — **Beta:** Optional configuration for managing an OAuth authorization flow controlled by Access. When set, Access will act as the OAuth authorization server for this application. Only compatible with OAuth clients that support [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707) (Resource Indicators for OAuth 2.0). This feature is currently in beta.
        - `device_authorization` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.device_authorization`; object, optional) — Settings for the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), which lets input-constrained devices and command-line tools obtain tokens by having the user approve the request on another device.
          - `enabled` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.device_authorization.enabled`; boolean, optional) — Whether clients can use the device authorization grant for this application. Has no effect when the OAuth configuration is disabled. Defaults to `false` if omitted.
            - default: `false`
        - `dynamic_client_registration` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.dynamic_client_registration`; object, optional) — Settings for OAuth dynamic client registration.
          - `allow_any_on_localhost` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.dynamic_client_registration.allow_any_on_localhost`; boolean, optional) — Allows any client with redirect URIs on localhost.
          - `allow_any_on_loopback` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.dynamic_client_registration.allow_any_on_loopback`; boolean, optional) — Allows any client with redirect URIs on 127.0.0.1.
          - `allowed_uris` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.dynamic_client_registration.allowed_uris`; array of string, optional) — The URIs that are allowed as redirect URIs for dynamically registered clients. HTTP and HTTPS paths may end in `/*` to match all sub-paths. Custom-scheme URIs must be explicitly configured and match exactly.
            - example: `["https://example.com/callback","com.example.app:/oauth/callback"]`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.dynamic_client_registration.enabled`; boolean, optional) — Whether dynamic client registration is enabled.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.enabled`; boolean, optional) — Whether the OAuth configuration is enabled for this application. When set to `false`, Access will not handle OAuth for this application. Defaults to `true` if omitted.
          - default: `true`
        - `grant` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.grant`; object, optional) — Settings for OAuth grant behavior.
          - `access_token_lifetime` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.grant.access_token_lifetime`; string, optional) — The lifetime of the access token. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"5m"`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.5.oauth_configuration.grant.session_duration`; string, optional) — The duration of the OAuth session. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"24h"`
      - `options_preflight_bypass` (`access-applications-get-an-access-application.response.200.result.5.options_preflight_bypass`; boolean, optional) — Allows options preflight requests to bypass Access authentication and go directly to the origin. Cannot turn on if cors_headers is set.
        - example: `true`
      - `path_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.5.path_cookie_attribute`; boolean, optional) — Enables cookie paths to scope an application's JWT to the application path. If disabled, the JWT will scope to the hostname by default
        - default: `false` · example: `true`
      - `read_service_tokens_from_header` (`access-applications-get-an-access-application.response.200.result.5.read_service_tokens_from_header`; string, optional) — Allows matching Access Service Tokens passed HTTP in a single header with this name. This works as an alternative to the (CF-Access-Client-Id, CF-Access-Client-Secret) pair of headers. The header value will be interpreted as a json object similar to: { "cf-access-client-id": "88bf3b6d86161464f6509f7219099e57.access.example.com", "cf-access-client-secret": "bdd31cbc4dec990953e39163fbbb194c93313ca9f0a6e420346af9d326b1d2a5" }
        - example: `"Authorization"`
      - `same_site_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.5.same_site_cookie_attribute`; string, optional) — Sets the SameSite cookie setting, which provides increased security against CSRF attacks.
        - example: `"strict"`
      - `scim_config` (`access-applications-get-an-access-application.response.200.result.5.scim_config`; object, optional) — Configuration for provisioning to this application via SCIM. This is currently in closed beta.
        - `idp_uid` (`access-applications-get-an-access-application.response.200.result.5.scim_config.idp_uid`; string, required) — The UID of the IdP to use as the source for SCIM resources to provision to this application.
        - `remote_uri` (`access-applications-get-an-access-application.response.200.result.5.scim_config.remote_uri`; string, required) — The base URI for the application's SCIM-compatible API.
        - `authentication` (`access-applications-get-an-access-application.response.200.result.5.scim_config.authentication`; one of, optional)
          - one of the following: `access_scim_config_single_authentication`, `access_scim_config_multi_authentication`
        - `deactivate_on_delete` (`access-applications-get-an-access-application.response.200.result.5.scim_config.deactivate_on_delete`; boolean, optional) — If false, propagates DELETE requests to the target application for SCIM resources. If true, sets 'active' to false on the SCIM resource. Note: Some targets do not support DELETE operations.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.5.scim_config.enabled`; boolean, optional) — Whether SCIM provisioning is turned on for this application.
        - `mappings` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings`; array of object, optional) — A list of mappings to apply to SCIM resources before provisioning them in this application. These can transform or filter the resources to be provisioned.
          - `schema` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.schema`; string, required) — Which SCIM resource type this mapping applies to.
            - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.enabled`; boolean, optional) — Whether or not this mapping is enabled.
          - `filter` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.filter`; string, optional) — A [SCIM filter expression](https://datatracker.ietf.org/doc/html/rfc7644#section-3.4.2.2) that matches resources that should be provisioned to this application.
            - example: `"title pr or userType eq \"Intern\""`
          - `operations` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.operations`; object, optional) — Whether or not this mapping applies to creates, updates, or deletes.
            - `create` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.operations.create`; boolean, optional) — Whether or not this mapping applies to create (POST) operations.
            - `delete` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.operations.delete`; boolean, optional) — Whether or not this mapping applies to DELETE operations.
            - `update` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.operations.update`; boolean, optional) — Whether or not this mapping applies to update (PATCH/PUT) operations.
          - `strictness` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.strictness`; string, optional) — The level of adherence to outbound resource schemas when provisioning to this mapping. ‘Strict’ removes unknown values, while ‘passthrough’ passes unknown values to the target.
            - one of `"strict"`, `"passthrough"`
          - `transform_jsonata` (`access-applications-get-an-access-application.response.200.result.5.scim_config.mappings.transform_jsonata`; string, optional) — A [JSONata](https://jsonata.org/) expression that transforms the resource before provisioning it in the application.
            - example: `"$merge([$, {'userName': $substringBefore($.userName, '@') & '+test@' & $substringAfter($.userName, '@')}])"`
      - `self_hosted_domains` (`access-applications-get-an-access-application.response.200.result.5.self_hosted_domains`; array of string, optional, deprecated) — List of public domains that Access will secure. This field is deprecated in favor of `destinations` and will be supported until **November 21, 2025.** If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `["test.example.com/admin","test.anotherexample.com/staff"]`
      - `service_auth_401_redirect` (`access-applications-get-an-access-application.response.200.result.5.service_auth_401_redirect`; boolean, optional) — Returns a 401 status code when the request is blocked by a Service Auth policy.
        - example: `true`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.5.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `skip_interstitial` (`access-applications-get-an-access-application.response.200.result.5.skip_interstitial`; boolean, optional) — Enables automatic authentication through cloudflared.
        - example: `true`
      - `tags` (`access-applications-get-an-access-application.response.200.result.5.tags`; array of string, optional) — The tags you want assigned to an application. Tags are used to filter applications in the App Launcher dashboard.
        - default: `[]`
      - `use_clientless_isolation_app_launcher_url` (`access-applications-get-an-access-application.response.200.result.5.use_clientless_isolation_app_launcher_url`; boolean, optional) — Determines if users can access this application via a clientless browser isolation URL. This allows users to access private domains without connecting to Gateway. The option requires Clientless Browser Isolation to be set up with policies that allow users of this application.
        - default: `false` · example: `false`
      - `policies` (`access-applications-get-an-access-application.response.200.result.5.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.5.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.5.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.5.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.5.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.5.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.5.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.5.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.5.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.5.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.5.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.5.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.5.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.5.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.5.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.5.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.5.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.5.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.5.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.5.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.5.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.5.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.5.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.5.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.5.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.5.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.5.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.5.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.5.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `App Launcher Application` (`access-applications-get-an-access-application.response.200.result.6`)
      - `type` (`access-applications-get-an-access-application.response.200.result.6.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"app_launcher"`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.6.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.6.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.6.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.6.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.6.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.6.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `domain` (`access-applications-get-an-access-application.response.200.result.6.domain`; string, optional)
        - example: `"authdomain.cloudflareaccess.com"`
      - `name` (`access-applications-get-an-access-application.response.200.result.6.name`; string, optional)
        - default: `"App Launcher"` · example: `"App Launcher"`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.6.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `app_launcher_logo_url` (`access-applications-get-an-access-application.response.200.result.6.app_launcher_logo_url`; string, optional) — The image URL of the logo shown in the App Launcher header.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `bg_color` (`access-applications-get-an-access-application.response.200.result.6.bg_color`; string, optional) — The background color of the App Launcher page.
        - example: `"#ff0000"`
      - `footer_links` (`access-applications-get-an-access-application.response.200.result.6.footer_links`; array of object, optional) — The links in the App Launcher footer.
        - example: `[{"name":"Cloudflare's Privacy Policy","url":"https://www.cloudflare.com/privacypolicy/"}]`
        - `name` (`access-applications-get-an-access-application.response.200.result.6.footer_links.name`; string, required) — The hypertext in the footer link.
          - example: `"Cloudflare's Privacy Policy"`
        - `url` (`access-applications-get-an-access-application.response.200.result.6.footer_links.url`; string, required) — the hyperlink in the footer link.
          - example: `"https://www.cloudflare.com/privacypolicy/"`
      - `header_bg_color` (`access-applications-get-an-access-application.response.200.result.6.header_bg_color`; string, optional) — The background color of the App Launcher header.
        - example: `"#ff0000"`
      - `landing_page_design` (`access-applications-get-an-access-application.response.200.result.6.landing_page_design`; object, optional) — The design of the App Launcher landing page shown to users when they log in.
        - `button_color` (`access-applications-get-an-access-application.response.200.result.6.landing_page_design.button_color`; string, optional) — The background color of the log in button on the landing page.
          - example: `"#ff0000"`
        - `button_text_color` (`access-applications-get-an-access-application.response.200.result.6.landing_page_design.button_text_color`; string, optional) — The color of the text in the log in button on the landing page.
          - example: `"#ff0000"`
        - `image_url` (`access-applications-get-an-access-application.response.200.result.6.landing_page_design.image_url`; string, optional) — The URL of the image shown on the landing page.
          - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
        - `message` (`access-applications-get-an-access-application.response.200.result.6.landing_page_design.message`; string, optional) — The message shown on the landing page.
          - example: `"Log in below to reach your applications behind Access."`
        - `title` (`access-applications-get-an-access-application.response.200.result.6.landing_page_design.title`; string, optional) — The title shown on the landing page.
          - default: `"Welcome!"` · example: `"Welcome back!"`
      - `skip_app_launcher_login_page` (`access-applications-get-an-access-application.response.200.result.6.skip_app_launcher_login_page`; boolean, optional) — Determines when to skip the App Launcher landing page.
        - default: `false` · example: `true`
      - `policies` (`access-applications-get-an-access-application.response.200.result.6.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.6.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.6.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.6.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.6.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.6.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.6.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.6.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.6.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.6.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.6.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.6.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.6.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.6.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.6.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.6.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.6.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.6.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.6.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.6.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.6.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.6.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.6.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.6.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.6.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.6.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.6.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.6.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.6.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `Device Enrollment Permissions Application` (`access-applications-get-an-access-application.response.200.result.7`)
      - `type` (`access-applications-get-an-access-application.response.200.result.7.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"warp"`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.7.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.7.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.7.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.7.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.7.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.7.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `domain` (`access-applications-get-an-access-application.response.200.result.7.domain`; string, optional)
        - example: `"authdomain.cloudflareaccess.com/warp"`
      - `name` (`access-applications-get-an-access-application.response.200.result.7.name`; string, optional)
        - default: `"Warp Login App"` · example: `"Warp Login App"`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.7.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `policies` (`access-applications-get-an-access-application.response.200.result.7.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.7.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.7.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.7.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.7.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.7.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.7.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.7.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.7.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.7.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.7.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.7.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.7.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.7.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.7.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.7.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.7.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.7.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.7.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.7.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.7.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.7.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.7.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.7.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.7.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.7.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.7.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.7.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.7.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `Browser Isolation Permissions Application` (`access-applications-get-an-access-application.response.200.result.8`)
      - `type` (`access-applications-get-an-access-application.response.200.result.8.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"biso"`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.8.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.8.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.8.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.8.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.8.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.8.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `domain` (`access-applications-get-an-access-application.response.200.result.8.domain`; string, optional)
        - example: `"authdomain.cloudflareaccess.com/browser"`
      - `name` (`access-applications-get-an-access-application.response.200.result.8.name`; string, optional)
        - default: `"Clientless Web Isolation"` · example: `"Clientless Web Isolation"`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.8.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `policies` (`access-applications-get-an-access-application.response.200.result.8.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.8.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.8.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.8.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.8.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.8.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.8.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.8.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.8.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.8.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.8.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.8.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.8.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.8.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.8.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.8.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.8.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.8.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.8.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.8.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.8.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.8.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.8.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.8.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.8.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.8.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.8.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.8.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.8.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `Gateway Identity Proxy Endpoint Application` (`access-applications-get-an-access-application.response.200.result.9`)
      - `type` (`access-applications-get-an-access-application.response.200.result.9.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"proxy_endpoint"`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.9.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.9.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.9.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.9.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.9.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.9.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `domain` (`access-applications-get-an-access-application.response.200.result.9.domain`; string, optional) — The proxy endpoint domain in the format: 10 alphanumeric characters followed by .proxy.cloudflare-gateway.com
        - pattern: `^[A-Za-z0-9]{10}\.proxy\.cloudflare-gateway\.com$` · example: `"abcd123456.proxy.cloudflare-gateway.com"`
      - `name` (`access-applications-get-an-access-application.response.200.result.9.name`; string, optional)
        - default: `"Gateway Proxy"` · example: `"Gateway Proxy"`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.9.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `policies` (`access-applications-get-an-access-application.response.200.result.9.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.9.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.9.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.9.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.9.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.9.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.9.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.9.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.9.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.9.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.9.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.9.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.9.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.9.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.9.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.9.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.9.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.9.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.9.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.9.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.9.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.9.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.9.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.9.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.9.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.9.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.9.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.9.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.9.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `Bookmark application` (`access-applications-get-an-access-application.response.200.result.10`)
      - `app_launcher_visible` (`access-applications-get-an-access-application.response.200.result.10.app_launcher_visible`; boolean, optional) — Displays the application in the App Launcher.
        - default: `true` · example: `true`
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.10.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `domain` (`access-applications-get-an-access-application.response.200.result.10.domain`; string, optional) — The URL or domain of the bookmark.
        - example: `"https://mybookmark.com"`
      - `logo_url` (`access-applications-get-an-access-application.response.200.result.10.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `name` (`access-applications-get-an-access-application.response.200.result.10.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `tags` (`access-applications-get-an-access-application.response.200.result.10.tags`; array of string, optional) — The tags you want assigned to an application. Tags are used to filter applications in the App Launcher dashboard.
        - default: `[]`
      - `type` (`access-applications-get-an-access-application.response.200.result.10.type`; string, optional) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"bookmark"`
      - `policies` (`access-applications-get-an-access-application.response.200.result.10.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.10.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.10.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.10.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.10.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.10.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.10.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.10.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.10.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.10.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.10.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.10.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.10.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.10.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.10.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.10.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.10.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.10.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.10.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.10.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.10.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.10.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.10.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.10.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.10.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.10.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.10.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.10.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.10.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `Infrastructure application` (`access-applications-get-an-access-application.response.200.result.11`)
      - `type` (`access-applications-get-an-access-application.response.200.result.11.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"infrastructure"`
      - `target_criteria` (`access-applications-get-an-access-application.response.200.result.11.target_criteria`; array of access\_target\_criteria\_infra\_app, required)
        - `port` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.port`; integer, required) — The port that the targets use for the chosen communication protocol. A port cannot be assigned to multiple protocols.
          - example: `22`
        - `protocol` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.protocol`; string, required) — The communication protocol your application secures.
          - one of `"SSH"` · example: `"SSH"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.exclude`; object, optional) — Target is excluded when any selector in this rule matches.
          - `tags` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.exclude.tags`; map of array\<string\>, optional) — Map of target tag keys to values. Values within a key are OR'd.
            - example: `{"environment":["production"]}`
          - `target_attributes` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.exclude.target_attributes`; object, optional) — Hostname selector map for include, require, or exclude rules. This is distinct from the deprecated top-level target_attributes field and only supports the hostname key.
            - example: `{"hostname":["web-*"]}`
            - `hostname` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.exclude.target_attributes.hostname`; array of string, optional)
              - minLength: `1`
        - `include` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.include`; object, optional) — Target matches when any selector in this rule matches.
          - `tags` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.include.tags`; map of array\<string\>, optional) — Map of target tag keys to values. Values within a key are OR'd.
            - example: `{"environment":["production"]}`
          - `target_attributes` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.include.target_attributes`; object, optional) — Hostname selector map for include, require, or exclude rules. This is distinct from the deprecated top-level target_attributes field and only supports the hostname key.
            - example: `{"hostname":["web-*"]}`
            - `hostname` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.include.target_attributes.hostname`; array of string, optional)
              - minLength: `1`
        - `require` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.require`; object, optional) — Target matches only when every selector in this rule matches.
          - `tags` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.require.tags`; map of array\<string\>, optional) — Map of target tag keys to values. Values within a key are OR'd.
            - example: `{"environment":["production"]}`
          - `target_attributes` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.require.target_attributes`; object, optional) — Hostname selector map for include, require, or exclude rules. This is distinct from the deprecated top-level target_attributes field and only supports the hostname key.
            - example: `{"hostname":["web-*"]}`
            - `hostname` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.require.target_attributes.hostname`; array of string, optional)
              - minLength: `1`
        - `target_attributes` (`access-applications-get-an-access-application.response.200.result.11.target_criteria.target_attributes`; map of array\<string\>, optional, deprecated) — Contains a map of target attribute keys to target attribute values.
          - example: `{"hostname":["test-server","production-server"]}`
        - and one of the following: `object`, `object`
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.11.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `mfa_config` (`access-applications-get-an-access-application.response.200.result.11.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings for infrastructure applications.
        - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.11.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with. For infrastructure applications, supported values are `piv_key` and `ssh_fido2_key`.
          - one of `"piv_key"`, `"ssh_fido2_key"` · example: `["piv_key","ssh_fido2_key"]`
        - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.11.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
          - example: `false`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.11.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples: `5m` or `24h`.
          - example: `"24h"`
      - `name` (`access-applications-get-an-access-application.response.200.result.11.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.11.session_duration`; string, optional) — The maximum duration of a connection to this application's targets. Connections are terminated once it elapses. Must be in the format `30m` or `2h45m`, in whole seconds. Valid time units are: s, m, h.
        - default: `"24h"` · example: `"8h"`
      - `policies` (`access-applications-get-an-access-application.response.200.result.11.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.11.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.11.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.11.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.11.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.11.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.11.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.11.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.11.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.11.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules`; object, optional) — The rules that define how users may connect to the targets secured by your application.
          - `ssh` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules.ssh`; object, optional) — The SSH-specific rules that define how users may connect to the targets secured by your application.
            - `usernames` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules.ssh.usernames`; array of string, required) — Contains the Unix usernames that may be used when connecting over SSH.
              - example: `["root","ubuntu"]`
            - `allow_email_alias` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules.ssh.allow_email_alias`; boolean, optional) — Enables using Identity Provider email alias as SSH username.
            - `capabilities` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules.ssh.capabilities`; object, optional, nullable) — Sets the SSH actions the policy allows. Omit this field to allow shell, exec and SFTP. Actions you leave out of the object default to false. Set at least one to true. An update that omits this field resets the policy to shell, exec and SFTP.
              - example: `{"exec":true,"local_port_forwarding":false,"sftp":false,"shell":true}`
              - `exec` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules.ssh.capabilities.exec`; boolean, optional) — Allows remote command execution, including rsync and legacy scp.
              - `local_port_forwarding` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules.ssh.capabilities.local_port_forwarding`; boolean, optional) — Allows local and dynamic port forwarding (`ssh -L` and `ssh -D`). The target opens the forwarded connections, subject to its sshd settings.
              - `sftp` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules.ssh.capabilities.sftp`; boolean, optional) — Allows SFTP. On OpenSSH 9.0 and later, scp uses SFTP unless you pass `-O`.
              - `shell` (`access-applications-get-an-access-application.response.200.result.11.policies.connection_rules.ssh.capabilities.shell`; boolean, optional) — Allows an interactive shell.
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.11.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings for infrastructure applications.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.11.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with. For infrastructure applications, supported values are `piv_key` and `ssh_fido2_key`.
            - one of `"piv_key"`, `"ssh_fido2_key"` · example: `["piv_key","ssh_fido2_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.11.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.11.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples: `5m` or `24h`.
            - example: `"24h"`
    - `Browser RDP Application` (`access-applications-get-an-access-application.response.200.result.12`)
      - `target_criteria` (`access-applications-get-an-access-application.response.200.result.12.target_criteria`; array of access\_target\_criteria\_self\_hosted\_app, required)
        - `port` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.port`; integer, required) — The port that the targets use for the chosen communication protocol. A port cannot be assigned to multiple protocols.
          - example: `22`
        - `protocol` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.protocol`; string, required) — The communication protocol your application secures.
          - one of `"RDP"` · example: `"RDP"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.exclude`; object, optional) — Target is excluded when any selector in this rule matches.
          - `tags` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.exclude.tags`; map of array\<string\>, optional) — Map of target tag keys to values. Values within a key are OR'd.
            - example: `{"environment":["production"]}`
          - `target_attributes` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.exclude.target_attributes`; object, optional) — Hostname selector map for include, require, or exclude rules. This is distinct from the deprecated top-level target_attributes field and only supports the hostname key.
            - example: `{"hostname":["web-*"]}`
            - `hostname` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.exclude.target_attributes.hostname`; array of string, optional)
              - minLength: `1`
        - `include` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.include`; object, optional) — Target matches when any selector in this rule matches.
          - `tags` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.include.tags`; map of array\<string\>, optional) — Map of target tag keys to values. Values within a key are OR'd.
            - example: `{"environment":["production"]}`
          - `target_attributes` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.include.target_attributes`; object, optional) — Hostname selector map for include, require, or exclude rules. This is distinct from the deprecated top-level target_attributes field and only supports the hostname key.
            - example: `{"hostname":["web-*"]}`
            - `hostname` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.include.target_attributes.hostname`; array of string, optional)
              - minLength: `1`
        - `require` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.require`; object, optional) — Target matches only when every selector in this rule matches.
          - `tags` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.require.tags`; map of array\<string\>, optional) — Map of target tag keys to values. Values within a key are OR'd.
            - example: `{"environment":["production"]}`
          - `target_attributes` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.require.target_attributes`; object, optional) — Hostname selector map for include, require, or exclude rules. This is distinct from the deprecated top-level target_attributes field and only supports the hostname key.
            - example: `{"hostname":["web-*"]}`
            - `hostname` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.require.target_attributes.hostname`; array of string, optional)
              - minLength: `1`
        - `target_attributes` (`access-applications-get-an-access-application.response.200.result.12.target_criteria.target_attributes`; map of array\<string\>, optional, deprecated) — Contains a map of target attribute keys to target attribute values.
          - example: `{"hostname":["test-server","production-server"]}`
        - and one of the following: `object`, `object`
      - `domain` (`access-applications-get-an-access-application.response.200.result.12.domain`; string, required) — The primary hostname and path secured by Access. This domain will be displayed if the app is visible in the App Launcher.
        - example: `"test.example.com/admin"`
      - `type` (`access-applications-get-an-access-application.response.200.result.12.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"rdp"`
      - `allow_authenticate_via_warp` (`access-applications-get-an-access-application.response.200.result.12.allow_authenticate_via_warp`; boolean, optional) — When set to true, users can authenticate to this application using their WARP session. When set to false this application will always require direct IdP authentication. This setting always overrides the organization setting for WARP authentication.
        - example: `true`
      - `allow_iframe` (`access-applications-get-an-access-application.response.200.result.12.allow_iframe`; boolean, optional) — Enables loading application content in an iFrame.
        - example: `true`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.12.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `app_launcher_visible` (`access-applications-get-an-access-application.response.200.result.12.app_launcher_visible`; boolean, optional) — Displays the application in the App Launcher.
        - default: `true` · example: `true`
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.12.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.12.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `cors_headers` (`access-applications-get-an-access-application.response.200.result.12.cors_headers`; object, optional)
        - `allow_all_headers` (`access-applications-get-an-access-application.response.200.result.12.cors_headers.allow_all_headers`; boolean, optional) — Allows all HTTP request headers.
          - example: `true`
        - `allow_all_methods` (`access-applications-get-an-access-application.response.200.result.12.cors_headers.allow_all_methods`; boolean, optional) — Allows all HTTP request methods.
        - `allow_all_origins` (`access-applications-get-an-access-application.response.200.result.12.cors_headers.allow_all_origins`; boolean, optional) — Allows all origins.
        - `allow_credentials` (`access-applications-get-an-access-application.response.200.result.12.cors_headers.allow_credentials`; boolean, optional) — When set to `true`, includes credentials (cookies, authorization headers, or TLS client certificates) with requests.
        - `allowed_headers` (`access-applications-get-an-access-application.response.200.result.12.cors_headers.allowed_headers`; array of string, optional) — Allowed HTTP request headers.
        - `allowed_methods` (`access-applications-get-an-access-application.response.200.result.12.cors_headers.allowed_methods`; array of string, optional) — Allowed HTTP request methods.
          - one of `"GET"`, `"POST"`, `"HEAD"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"OPTIONS"`, `"TRACE"`, `"PATCH"` · example: `["GET"]`
        - `allowed_origins` (`access-applications-get-an-access-application.response.200.result.12.cors_headers.allowed_origins`; array of string, optional) — Allowed origins.
          - example: `["https://example.com"]`
        - `max_age` (`access-applications-get-an-access-application.response.200.result.12.cors_headers.max_age`; number, optional) — The maximum number of seconds the results of a preflight request can be cached.
          - maximum: `86400` · minimum: `-1` · example: `-1`
      - `custom_deny_message` (`access-applications-get-an-access-application.response.200.result.12.custom_deny_message`; string, optional) — The custom error message shown to a user when they are denied access to the application.
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.12.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.12.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.12.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `destinations` (`access-applications-get-an-access-application.response.200.result.12.destinations`; access\_destinations (array), optional) — List of destinations secured by Access. This supersedes `self_hosted_domains` to allow for more flexibility in defining different types of domains. If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `[{"type":"public","uri":"test.example.com/admin"},{"type":"public","uri":"test.anotherexample.com/staff"},{"cidr":"10.5.0.0/24","port_range":"80-90","type":"private"},{"cidr":"10.5.0.3/32","port_range":"80","type":"private"},{"hostname":"private-sni.example.com","type":"private"},{"mcp_server_id":"mcp-server-1","type":"via_mcp_server_portal"},{"overrides":[{"behavior":"public","path_pattern":"/health/*"}],"type":"worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"preview_worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"all_workers"},{"type":"all_preview_workers"}]`
        - one of the following:
          - `Public destination`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.12.destinations.1.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.12.destinations.1.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.12.destinations.1.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
            - `type` (`access-applications-get-an-access-application.response.200.result.12.destinations.1.type`; string, optional)
              - one of `"public"`
            - `uri` (`access-applications-get-an-access-application.response.200.result.12.destinations.1.uri`; string, optional) — The URI of the destination. Public destinations' URIs can include a domain and path with [wildcards](https://developers.cloudflare.com/cloudflare-one/policies/access/app-paths/). Non-ASCII whitespace in the path must be percent-encoded.
          - `Private destination`
            - `cidr` (`access-applications-get-an-access-application.response.200.result.12.destinations.2.cidr`; string, optional) — The CIDR range of the destination. Single IPs will be computed as /32.
            - `hostname` (`access-applications-get-an-access-application.response.200.result.12.destinations.2.hostname`; string, optional) — The hostname of the destination. Matches a valid SNI served by an HTTPS origin.
            - `l4_protocol` (`access-applications-get-an-access-application.response.200.result.12.destinations.2.l4_protocol`; string, optional) — The L4 protocol of the destination. When omitted, both UDP and TCP traffic will match.
              - one of `"tcp"`, `"udp"`
            - `port_range` (`access-applications-get-an-access-application.response.200.result.12.destinations.2.port_range`; string, optional) — The port range of the destination. Can be a single port or a range of ports. When omitted, all ports will match.
            - `type` (`access-applications-get-an-access-application.response.200.result.12.destinations.2.type`; string, optional)
              - one of `"private"`
            - `vnet_id` (`access-applications-get-an-access-application.response.200.result.12.destinations.2.vnet_id`; string, optional) — The VNET ID to match the destination. When omitted, all VNETs will match.
          - `Via MCP Server Portal destination`
            - `mcp_server_id` (`access-applications-get-an-access-application.response.200.result.12.destinations.3.mcp_server_id`; string, optional) — The MCP server id configured in ai-controls.
            - `type` (`access-applications-get-an-access-application.response.200.result.12.destinations.3.type`; string, optional)
              - one of `"via_mcp_server_portal"`
          - `Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.12.destinations.4.type`; string, required)
              - one of `"worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.12.destinations.4.worker_id`; string, required) — The ID of the Cloudflare Worker to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.12.destinations.4.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.12.destinations.4.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.12.destinations.4.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `Preview Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.12.destinations.5.type`; string, required)
              - one of `"preview_worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.12.destinations.5.worker_id`; string, required) — The ID of the Cloudflare Worker whose preview deployments to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.12.destinations.5.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.12.destinations.5.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.12.destinations.5.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.12.destinations.6.type`; string, required)
              - one of `"all_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.12.destinations.6.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.12.destinations.6.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.12.destinations.6.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Preview Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.12.destinations.7.type`; string, required)
              - one of `"all_preview_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.12.destinations.7.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.12.destinations.7.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.12.destinations.7.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
      - `eager_redirect_cookie_setting` (`access-applications-get-an-access-application.response.200.result.12.eager_redirect_cookie_setting`; boolean, optional) — Preemptively sets the Access session cookie on every hostname in a multi-hostname self-hosted application during the initial redirect chain, rather than setting it lazily on first visit. Defaults to true. Set to false to disable the eager redirect cookie behavior.
        - default: `true` · example: `true`
      - `enable_binding_cookie` (`access-applications-get-an-access-application.response.200.result.12.enable_binding_cookie`; boolean, optional) — Enables the binding cookie, which increases security against compromised authorization tokens and CSRF attacks.
        - default: `false`
      - `http_only_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.12.http_only_cookie_attribute`; boolean, optional) — Enables the HttpOnly cookie attribute, which increases security against XSS attacks.
        - default: `true` · example: `true`
      - `logo_url` (`access-applications-get-an-access-application.response.200.result.12.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `mfa_config` (`access-applications-get-an-access-application.response.200.result.12.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
        - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.12.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
          - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
        - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.12.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
          - example: `false`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.12.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
          - example: `"24h"`
      - `name` (`access-applications-get-an-access-application.response.200.result.12.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `oauth_configuration` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration`; object, optional) — **Beta:** Optional configuration for managing an OAuth authorization flow controlled by Access. When set, Access will act as the OAuth authorization server for this application. Only compatible with OAuth clients that support [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707) (Resource Indicators for OAuth 2.0). This feature is currently in beta.
        - `device_authorization` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.device_authorization`; object, optional) — Settings for the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), which lets input-constrained devices and command-line tools obtain tokens by having the user approve the request on another device.
          - `enabled` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.device_authorization.enabled`; boolean, optional) — Whether clients can use the device authorization grant for this application. Has no effect when the OAuth configuration is disabled. Defaults to `false` if omitted.
            - default: `false`
        - `dynamic_client_registration` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.dynamic_client_registration`; object, optional) — Settings for OAuth dynamic client registration.
          - `allow_any_on_localhost` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.dynamic_client_registration.allow_any_on_localhost`; boolean, optional) — Allows any client with redirect URIs on localhost.
          - `allow_any_on_loopback` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.dynamic_client_registration.allow_any_on_loopback`; boolean, optional) — Allows any client with redirect URIs on 127.0.0.1.
          - `allowed_uris` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.dynamic_client_registration.allowed_uris`; array of string, optional) — The URIs that are allowed as redirect URIs for dynamically registered clients. HTTP and HTTPS paths may end in `/*` to match all sub-paths. Custom-scheme URIs must be explicitly configured and match exactly.
            - example: `["https://example.com/callback","com.example.app:/oauth/callback"]`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.dynamic_client_registration.enabled`; boolean, optional) — Whether dynamic client registration is enabled.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.enabled`; boolean, optional) — Whether the OAuth configuration is enabled for this application. When set to `false`, Access will not handle OAuth for this application. Defaults to `true` if omitted.
          - default: `true`
        - `grant` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.grant`; object, optional) — Settings for OAuth grant behavior.
          - `access_token_lifetime` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.grant.access_token_lifetime`; string, optional) — The lifetime of the access token. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"5m"`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.12.oauth_configuration.grant.session_duration`; string, optional) — The duration of the OAuth session. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"24h"`
      - `options_preflight_bypass` (`access-applications-get-an-access-application.response.200.result.12.options_preflight_bypass`; boolean, optional) — Allows options preflight requests to bypass Access authentication and go directly to the origin. Cannot turn on if cors_headers is set.
        - example: `true`
      - `path_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.12.path_cookie_attribute`; boolean, optional) — Enables cookie paths to scope an application's JWT to the application path. If disabled, the JWT will scope to the hostname by default
        - default: `false` · example: `true`
      - `read_service_tokens_from_header` (`access-applications-get-an-access-application.response.200.result.12.read_service_tokens_from_header`; string, optional) — Allows matching Access Service Tokens passed HTTP in a single header with this name. This works as an alternative to the (CF-Access-Client-Id, CF-Access-Client-Secret) pair of headers. The header value will be interpreted as a json object similar to: { "cf-access-client-id": "88bf3b6d86161464f6509f7219099e57.access.example.com", "cf-access-client-secret": "bdd31cbc4dec990953e39163fbbb194c93313ca9f0a6e420346af9d326b1d2a5" }
        - example: `"Authorization"`
      - `same_site_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.12.same_site_cookie_attribute`; string, optional) — Sets the SameSite cookie setting, which provides increased security against CSRF attacks.
        - example: `"strict"`
      - `scim_config` (`access-applications-get-an-access-application.response.200.result.12.scim_config`; object, optional) — Configuration for provisioning to this application via SCIM. This is currently in closed beta.
        - `idp_uid` (`access-applications-get-an-access-application.response.200.result.12.scim_config.idp_uid`; string, required) — The UID of the IdP to use as the source for SCIM resources to provision to this application.
        - `remote_uri` (`access-applications-get-an-access-application.response.200.result.12.scim_config.remote_uri`; string, required) — The base URI for the application's SCIM-compatible API.
        - `authentication` (`access-applications-get-an-access-application.response.200.result.12.scim_config.authentication`; one of, optional)
          - one of the following: `access_scim_config_single_authentication`, `access_scim_config_multi_authentication`
        - `deactivate_on_delete` (`access-applications-get-an-access-application.response.200.result.12.scim_config.deactivate_on_delete`; boolean, optional) — If false, propagates DELETE requests to the target application for SCIM resources. If true, sets 'active' to false on the SCIM resource. Note: Some targets do not support DELETE operations.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.12.scim_config.enabled`; boolean, optional) — Whether SCIM provisioning is turned on for this application.
        - `mappings` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings`; array of object, optional) — A list of mappings to apply to SCIM resources before provisioning them in this application. These can transform or filter the resources to be provisioned.
          - `schema` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.schema`; string, required) — Which SCIM resource type this mapping applies to.
            - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.enabled`; boolean, optional) — Whether or not this mapping is enabled.
          - `filter` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.filter`; string, optional) — A [SCIM filter expression](https://datatracker.ietf.org/doc/html/rfc7644#section-3.4.2.2) that matches resources that should be provisioned to this application.
            - example: `"title pr or userType eq \"Intern\""`
          - `operations` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.operations`; object, optional) — Whether or not this mapping applies to creates, updates, or deletes.
            - `create` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.operations.create`; boolean, optional) — Whether or not this mapping applies to create (POST) operations.
            - `delete` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.operations.delete`; boolean, optional) — Whether or not this mapping applies to DELETE operations.
            - `update` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.operations.update`; boolean, optional) — Whether or not this mapping applies to update (PATCH/PUT) operations.
          - `strictness` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.strictness`; string, optional) — The level of adherence to outbound resource schemas when provisioning to this mapping. ‘Strict’ removes unknown values, while ‘passthrough’ passes unknown values to the target.
            - one of `"strict"`, `"passthrough"`
          - `transform_jsonata` (`access-applications-get-an-access-application.response.200.result.12.scim_config.mappings.transform_jsonata`; string, optional) — A [JSONata](https://jsonata.org/) expression that transforms the resource before provisioning it in the application.
            - example: `"$merge([$, {'userName': $substringBefore($.userName, '@') & '+test@' & $substringAfter($.userName, '@')}])"`
      - `self_hosted_domains` (`access-applications-get-an-access-application.response.200.result.12.self_hosted_domains`; array of string, optional, deprecated) — List of public domains that Access will secure. This field is deprecated in favor of `destinations` and will be supported until **November 21, 2025.** If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `["test.example.com/admin","test.anotherexample.com/staff"]`
      - `service_auth_401_redirect` (`access-applications-get-an-access-application.response.200.result.12.service_auth_401_redirect`; boolean, optional) — Returns a 401 status code when the request is blocked by a Service Auth policy.
        - example: `true`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.12.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `skip_interstitial` (`access-applications-get-an-access-application.response.200.result.12.skip_interstitial`; boolean, optional) — Enables automatic authentication through cloudflared.
        - example: `true`
      - `tags` (`access-applications-get-an-access-application.response.200.result.12.tags`; array of string, optional) — The tags you want assigned to an application. Tags are used to filter applications in the App Launcher dashboard.
        - default: `[]`
      - `use_clientless_isolation_app_launcher_url` (`access-applications-get-an-access-application.response.200.result.12.use_clientless_isolation_app_launcher_url`; boolean, optional) — Determines if users can access this application via a clientless browser isolation URL. This allows users to access private domains without connecting to Gateway. The option requires Clientless Browser Isolation to be set up with policies that allow users of this application.
        - default: `false` · example: `false`
      - `policies` (`access-applications-get-an-access-application.response.200.result.12.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.12.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.12.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.12.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.12.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.12.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.12.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.12.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.12.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.12.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.12.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.12.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.12.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.12.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.12.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.12.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.12.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.12.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.12.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.12.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.12.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.12.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.12.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.12.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.12.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.12.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.12.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.12.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.12.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `MCP Server Application` (`access-applications-get-an-access-application.response.200.result.13`)
      - `type` (`access-applications-get-an-access-application.response.200.result.13.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"mcp"`
      - `allow_authenticate_via_warp` (`access-applications-get-an-access-application.response.200.result.13.allow_authenticate_via_warp`; boolean, optional) — When set to true, users can authenticate to this application using their WARP session. When set to false this application will always require direct IdP authentication. This setting always overrides the organization setting for WARP authentication.
        - example: `true`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.13.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.13.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.13.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `custom_deny_message` (`access-applications-get-an-access-application.response.200.result.13.custom_deny_message`; string, optional) — The custom error message shown to a user when they are denied access to the application.
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.13.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.13.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.13.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `destinations` (`access-applications-get-an-access-application.response.200.result.13.destinations`; access\_destinations (array), optional) — List of destinations secured by Access. This supersedes `self_hosted_domains` to allow for more flexibility in defining different types of domains. If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `[{"type":"public","uri":"test.example.com/admin"},{"type":"public","uri":"test.anotherexample.com/staff"},{"cidr":"10.5.0.0/24","port_range":"80-90","type":"private"},{"cidr":"10.5.0.3/32","port_range":"80","type":"private"},{"hostname":"private-sni.example.com","type":"private"},{"mcp_server_id":"mcp-server-1","type":"via_mcp_server_portal"},{"overrides":[{"behavior":"public","path_pattern":"/health/*"}],"type":"worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"preview_worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"all_workers"},{"type":"all_preview_workers"}]`
        - one of the following:
          - `Public destination`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.13.destinations.1.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.13.destinations.1.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.13.destinations.1.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
            - `type` (`access-applications-get-an-access-application.response.200.result.13.destinations.1.type`; string, optional)
              - one of `"public"`
            - `uri` (`access-applications-get-an-access-application.response.200.result.13.destinations.1.uri`; string, optional) — The URI of the destination. Public destinations' URIs can include a domain and path with [wildcards](https://developers.cloudflare.com/cloudflare-one/policies/access/app-paths/). Non-ASCII whitespace in the path must be percent-encoded.
          - `Private destination`
            - `cidr` (`access-applications-get-an-access-application.response.200.result.13.destinations.2.cidr`; string, optional) — The CIDR range of the destination. Single IPs will be computed as /32.
            - `hostname` (`access-applications-get-an-access-application.response.200.result.13.destinations.2.hostname`; string, optional) — The hostname of the destination. Matches a valid SNI served by an HTTPS origin.
            - `l4_protocol` (`access-applications-get-an-access-application.response.200.result.13.destinations.2.l4_protocol`; string, optional) — The L4 protocol of the destination. When omitted, both UDP and TCP traffic will match.
              - one of `"tcp"`, `"udp"`
            - `port_range` (`access-applications-get-an-access-application.response.200.result.13.destinations.2.port_range`; string, optional) — The port range of the destination. Can be a single port or a range of ports. When omitted, all ports will match.
            - `type` (`access-applications-get-an-access-application.response.200.result.13.destinations.2.type`; string, optional)
              - one of `"private"`
            - `vnet_id` (`access-applications-get-an-access-application.response.200.result.13.destinations.2.vnet_id`; string, optional) — The VNET ID to match the destination. When omitted, all VNETs will match.
          - `Via MCP Server Portal destination`
            - `mcp_server_id` (`access-applications-get-an-access-application.response.200.result.13.destinations.3.mcp_server_id`; string, optional) — The MCP server id configured in ai-controls.
            - `type` (`access-applications-get-an-access-application.response.200.result.13.destinations.3.type`; string, optional)
              - one of `"via_mcp_server_portal"`
          - `Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.13.destinations.4.type`; string, required)
              - one of `"worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.13.destinations.4.worker_id`; string, required) — The ID of the Cloudflare Worker to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.13.destinations.4.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.13.destinations.4.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.13.destinations.4.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `Preview Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.13.destinations.5.type`; string, required)
              - one of `"preview_worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.13.destinations.5.worker_id`; string, required) — The ID of the Cloudflare Worker whose preview deployments to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.13.destinations.5.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.13.destinations.5.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.13.destinations.5.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.13.destinations.6.type`; string, required)
              - one of `"all_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.13.destinations.6.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.13.destinations.6.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.13.destinations.6.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Preview Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.13.destinations.7.type`; string, required)
              - one of `"all_preview_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.13.destinations.7.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.13.destinations.7.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.13.destinations.7.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
      - `http_only_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.13.http_only_cookie_attribute`; boolean, optional) — Enables the HttpOnly cookie attribute, which increases security against XSS attacks.
        - default: `true` · example: `true`
      - `logo_url` (`access-applications-get-an-access-application.response.200.result.13.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `name` (`access-applications-get-an-access-application.response.200.result.13.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `oauth_configuration` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration`; object, optional) — **Beta:** Optional configuration for managing an OAuth authorization flow controlled by Access. When set, Access will act as the OAuth authorization server for this application. Only compatible with OAuth clients that support [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707) (Resource Indicators for OAuth 2.0). This feature is currently in beta.
        - `device_authorization` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.device_authorization`; object, optional) — Settings for the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), which lets input-constrained devices and command-line tools obtain tokens by having the user approve the request on another device.
          - `enabled` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.device_authorization.enabled`; boolean, optional) — Whether clients can use the device authorization grant for this application. Has no effect when the OAuth configuration is disabled. Defaults to `false` if omitted.
            - default: `false`
        - `dynamic_client_registration` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.dynamic_client_registration`; object, optional) — Settings for OAuth dynamic client registration.
          - `allow_any_on_localhost` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.dynamic_client_registration.allow_any_on_localhost`; boolean, optional) — Allows any client with redirect URIs on localhost.
          - `allow_any_on_loopback` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.dynamic_client_registration.allow_any_on_loopback`; boolean, optional) — Allows any client with redirect URIs on 127.0.0.1.
          - `allowed_uris` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.dynamic_client_registration.allowed_uris`; array of string, optional) — The URIs that are allowed as redirect URIs for dynamically registered clients. HTTP and HTTPS paths may end in `/*` to match all sub-paths. Custom-scheme URIs must be explicitly configured and match exactly.
            - example: `["https://example.com/callback","com.example.app:/oauth/callback"]`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.dynamic_client_registration.enabled`; boolean, optional) — Whether dynamic client registration is enabled.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.enabled`; boolean, optional) — Whether the OAuth configuration is enabled for this application. When set to `false`, Access will not handle OAuth for this application. Defaults to `true` if omitted.
          - default: `true`
        - `grant` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.grant`; object, optional) — Settings for OAuth grant behavior.
          - `access_token_lifetime` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.grant.access_token_lifetime`; string, optional) — The lifetime of the access token. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"5m"`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.13.oauth_configuration.grant.session_duration`; string, optional) — The duration of the OAuth session. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"24h"`
      - `options_preflight_bypass` (`access-applications-get-an-access-application.response.200.result.13.options_preflight_bypass`; boolean, optional) — Allows options preflight requests to bypass Access authentication and go directly to the origin. Cannot turn on if cors_headers is set.
        - example: `true`
      - `same_site_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.13.same_site_cookie_attribute`; string, optional) — Sets the SameSite cookie setting, which provides increased security against CSRF attacks.
        - example: `"strict"`
      - `scim_config` (`access-applications-get-an-access-application.response.200.result.13.scim_config`; object, optional) — Configuration for provisioning to this application via SCIM. This is currently in closed beta.
        - `idp_uid` (`access-applications-get-an-access-application.response.200.result.13.scim_config.idp_uid`; string, required) — The UID of the IdP to use as the source for SCIM resources to provision to this application.
        - `remote_uri` (`access-applications-get-an-access-application.response.200.result.13.scim_config.remote_uri`; string, required) — The base URI for the application's SCIM-compatible API.
        - `authentication` (`access-applications-get-an-access-application.response.200.result.13.scim_config.authentication`; one of, optional)
          - one of the following: `access_scim_config_single_authentication`, `access_scim_config_multi_authentication`
        - `deactivate_on_delete` (`access-applications-get-an-access-application.response.200.result.13.scim_config.deactivate_on_delete`; boolean, optional) — If false, propagates DELETE requests to the target application for SCIM resources. If true, sets 'active' to false on the SCIM resource. Note: Some targets do not support DELETE operations.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.13.scim_config.enabled`; boolean, optional) — Whether SCIM provisioning is turned on for this application.
        - `mappings` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings`; array of object, optional) — A list of mappings to apply to SCIM resources before provisioning them in this application. These can transform or filter the resources to be provisioned.
          - `schema` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.schema`; string, required) — Which SCIM resource type this mapping applies to.
            - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.enabled`; boolean, optional) — Whether or not this mapping is enabled.
          - `filter` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.filter`; string, optional) — A [SCIM filter expression](https://datatracker.ietf.org/doc/html/rfc7644#section-3.4.2.2) that matches resources that should be provisioned to this application.
            - example: `"title pr or userType eq \"Intern\""`
          - `operations` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.operations`; object, optional) — Whether or not this mapping applies to creates, updates, or deletes.
            - `create` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.operations.create`; boolean, optional) — Whether or not this mapping applies to create (POST) operations.
            - `delete` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.operations.delete`; boolean, optional) — Whether or not this mapping applies to DELETE operations.
            - `update` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.operations.update`; boolean, optional) — Whether or not this mapping applies to update (PATCH/PUT) operations.
          - `strictness` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.strictness`; string, optional) — The level of adherence to outbound resource schemas when provisioning to this mapping. ‘Strict’ removes unknown values, while ‘passthrough’ passes unknown values to the target.
            - one of `"strict"`, `"passthrough"`
          - `transform_jsonata` (`access-applications-get-an-access-application.response.200.result.13.scim_config.mappings.transform_jsonata`; string, optional) — A [JSONata](https://jsonata.org/) expression that transforms the resource before provisioning it in the application.
            - example: `"$merge([$, {'userName': $substringBefore($.userName, '@') & '+test@' & $substringAfter($.userName, '@')}])"`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.13.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `tags` (`access-applications-get-an-access-application.response.200.result.13.tags`; array of string, optional) — The tags you want assigned to an application. Tags are used to filter applications in the App Launcher dashboard.
        - default: `[]`
      - `policies` (`access-applications-get-an-access-application.response.200.result.13.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.13.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.13.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.13.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.13.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.13.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.13.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.13.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.13.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.13.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.13.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.13.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.13.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.13.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.13.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.13.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.13.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.13.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.13.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.13.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.13.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.13.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.13.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.13.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.13.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.13.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.13.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.13.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.13.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.
    - `MCP Server Portal Application` (`access-applications-get-an-access-application.response.200.result.14`)
      - `type` (`access-applications-get-an-access-application.response.200.result.14.type`; string, required) — The application type.
        - one of `"self_hosted"`, `"end_user"`, `"saas"`, `"ssh"`, `"vnc"`, `"app_launcher"`, `"warp"`, `"biso"`, `"bookmark"`, `"dash_sso"`, `"infrastructure"`, `"rdp"`, `"mcp"`, `"mcp_portal"`, `"proxy_endpoint"` · example: `"mcp_portal"`
      - `allow_authenticate_via_warp` (`access-applications-get-an-access-application.response.200.result.14.allow_authenticate_via_warp`; boolean, optional) — When set to true, users can authenticate to this application using their WARP session. When set to false this application will always require direct IdP authentication. This setting always overrides the organization setting for WARP authentication.
        - example: `true`
      - `allowed_idps` (`access-applications-get-an-access-application.response.200.result.14.allowed_idps`; array of string, optional) — The identity providers your users can select when connecting to this application. Defaults to all IdPs configured in your account.
      - `assertion_alg` (`access-applications-get-an-access-application.response.200.result.14.assertion_alg`; string, optional) — The algorithm Access uses to sign the JWT sent to the origin. Uses `RS256` when omitted. Setting a value requires post-quantum signing keys to be provisioned for the account.
        - one of `"RS256"`, `"ML-DSA-44"` · example: `"ML-DSA-44"`
      - `auto_redirect_to_identity` (`access-applications-get-an-access-application.response.200.result.14.auto_redirect_to_identity`; boolean, optional) — When set to `true`, users skip the identity provider selection step during login. You must specify only one identity provider in allowed_idps.
        - default: `false`
      - `custom_deny_message` (`access-applications-get-an-access-application.response.200.result.14.custom_deny_message`; string, optional) — The custom error message shown to a user when they are denied access to the application.
      - `custom_deny_url` (`access-applications-get-an-access-application.response.200.result.14.custom_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing identity-based rules.
      - `custom_non_identity_deny_url` (`access-applications-get-an-access-application.response.200.result.14.custom_non_identity_deny_url`; string, optional) — The custom URL a user is redirected to when they are denied access to the application when failing non-identity rules.
      - `custom_pages` (`access-applications-get-an-access-application.response.200.result.14.custom_pages`; array of string, optional) — The custom pages that will be displayed when applicable for this application
      - `destinations` (`access-applications-get-an-access-application.response.200.result.14.destinations`; access\_destinations (array), optional) — List of destinations secured by Access. This supersedes `self_hosted_domains` to allow for more flexibility in defining different types of domains. If `destinations` are provided, then `self_hosted_domains` will be ignored.
        - default: `[]` · example: `[{"type":"public","uri":"test.example.com/admin"},{"type":"public","uri":"test.anotherexample.com/staff"},{"cidr":"10.5.0.0/24","port_range":"80-90","type":"private"},{"cidr":"10.5.0.3/32","port_range":"80","type":"private"},{"hostname":"private-sni.example.com","type":"private"},{"mcp_server_id":"mcp-server-1","type":"via_mcp_server_portal"},{"overrides":[{"behavior":"public","path_pattern":"/health/*"}],"type":"worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"preview_worker","worker_id":"617f1d0431a98306ff61e336d79fce86"},{"type":"all_workers"},{"type":"all_preview_workers"}]`
        - one of the following:
          - `Public destination`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.14.destinations.1.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.14.destinations.1.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.14.destinations.1.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
            - `type` (`access-applications-get-an-access-application.response.200.result.14.destinations.1.type`; string, optional)
              - one of `"public"`
            - `uri` (`access-applications-get-an-access-application.response.200.result.14.destinations.1.uri`; string, optional) — The URI of the destination. Public destinations' URIs can include a domain and path with [wildcards](https://developers.cloudflare.com/cloudflare-one/policies/access/app-paths/). Non-ASCII whitespace in the path must be percent-encoded.
          - `Private destination`
            - `cidr` (`access-applications-get-an-access-application.response.200.result.14.destinations.2.cidr`; string, optional) — The CIDR range of the destination. Single IPs will be computed as /32.
            - `hostname` (`access-applications-get-an-access-application.response.200.result.14.destinations.2.hostname`; string, optional) — The hostname of the destination. Matches a valid SNI served by an HTTPS origin.
            - `l4_protocol` (`access-applications-get-an-access-application.response.200.result.14.destinations.2.l4_protocol`; string, optional) — The L4 protocol of the destination. When omitted, both UDP and TCP traffic will match.
              - one of `"tcp"`, `"udp"`
            - `port_range` (`access-applications-get-an-access-application.response.200.result.14.destinations.2.port_range`; string, optional) — The port range of the destination. Can be a single port or a range of ports. When omitted, all ports will match.
            - `type` (`access-applications-get-an-access-application.response.200.result.14.destinations.2.type`; string, optional)
              - one of `"private"`
            - `vnet_id` (`access-applications-get-an-access-application.response.200.result.14.destinations.2.vnet_id`; string, optional) — The VNET ID to match the destination. When omitted, all VNETs will match.
          - `Via MCP Server Portal destination`
            - `mcp_server_id` (`access-applications-get-an-access-application.response.200.result.14.destinations.3.mcp_server_id`; string, optional) — The MCP server id configured in ai-controls.
            - `type` (`access-applications-get-an-access-application.response.200.result.14.destinations.3.type`; string, optional)
              - one of `"via_mcp_server_portal"`
          - `Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.14.destinations.4.type`; string, required)
              - one of `"worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.14.destinations.4.worker_id`; string, required) — The ID of the Cloudflare Worker to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.14.destinations.4.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.14.destinations.4.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.14.destinations.4.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `Preview Worker destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.14.destinations.5.type`; string, required)
              - one of `"preview_worker"`
            - `worker_id` (`access-applications-get-an-access-application.response.200.result.14.destinations.5.worker_id`; string, required) — The ID of the Cloudflare Worker whose preview deployments to protect with Access.
            - `overrides` (`access-applications-get-an-access-application.response.200.result.14.destinations.5.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.14.destinations.5.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.14.destinations.5.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.14.destinations.6.type`; string, required)
              - one of `"all_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.14.destinations.6.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.14.destinations.6.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.14.destinations.6.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
          - `All Preview Workers destination`
            - `type` (`access-applications-get-an-access-application.response.200.result.14.destinations.7.type`; string, required)
              - one of `"all_preview_workers"`
            - `overrides` (`access-applications-get-an-access-application.response.200.result.14.destinations.7.overrides`; array of object, optional) — Rules that override how Access handles requests to this destination. Each rule can make a matching path public, bypassing Access authentication. Overrides are supported for public destinations and Worker destinations.
              - `behavior` (`access-applications-get-an-access-application.response.200.result.14.destinations.7.overrides.behavior`; string, required) — The behavior to apply to matching requests.
                - one of `"public"`
              - `path_pattern` (`access-applications-get-an-access-application.response.200.result.14.destinations.7.overrides.path_pattern`; string, required) — The request path pattern to match. Wildcards (`*`) are supported, but each path segment may have at most one wildcard. Unlike the `uri` in public destinations, override path patterns do not implicitly cover subpaths; to do that, use a wildcard.
                - maxLength: `512` · pattern: `^/` · example: `"/health/*"`
      - `domain` (`access-applications-get-an-access-application.response.200.result.14.domain`; string, optional) — The primary hostname and path secured by Access. This domain will be displayed if the app is visible in the App Launcher.
        - example: `"test.example.com/admin"`
      - `http_only_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.14.http_only_cookie_attribute`; boolean, optional) — Enables the HttpOnly cookie attribute, which increases security against XSS attacks.
        - default: `true` · example: `true`
      - `logo_url` (`access-applications-get-an-access-application.response.200.result.14.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
        - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
      - `name` (`access-applications-get-an-access-application.response.200.result.14.name`; string, optional) — The name of the application.
        - example: `"Admin Site"`
      - `oauth_configuration` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration`; object, optional) — **Beta:** Optional configuration for managing an OAuth authorization flow controlled by Access. When set, Access will act as the OAuth authorization server for this application. Only compatible with OAuth clients that support [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707) (Resource Indicators for OAuth 2.0). This feature is currently in beta.
        - `device_authorization` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.device_authorization`; object, optional) — Settings for the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), which lets input-constrained devices and command-line tools obtain tokens by having the user approve the request on another device.
          - `enabled` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.device_authorization.enabled`; boolean, optional) — Whether clients can use the device authorization grant for this application. Has no effect when the OAuth configuration is disabled. Defaults to `false` if omitted.
            - default: `false`
        - `dynamic_client_registration` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.dynamic_client_registration`; object, optional) — Settings for OAuth dynamic client registration.
          - `allow_any_on_localhost` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.dynamic_client_registration.allow_any_on_localhost`; boolean, optional) — Allows any client with redirect URIs on localhost.
          - `allow_any_on_loopback` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.dynamic_client_registration.allow_any_on_loopback`; boolean, optional) — Allows any client with redirect URIs on 127.0.0.1.
          - `allowed_uris` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.dynamic_client_registration.allowed_uris`; array of string, optional) — The URIs that are allowed as redirect URIs for dynamically registered clients. HTTP and HTTPS paths may end in `/*` to match all sub-paths. Custom-scheme URIs must be explicitly configured and match exactly.
            - example: `["https://example.com/callback","com.example.app:/oauth/callback"]`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.dynamic_client_registration.enabled`; boolean, optional) — Whether dynamic client registration is enabled.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.enabled`; boolean, optional) — Whether the OAuth configuration is enabled for this application. When set to `false`, Access will not handle OAuth for this application. Defaults to `true` if omitted.
          - default: `true`
        - `grant` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.grant`; object, optional) — Settings for OAuth grant behavior.
          - `access_token_lifetime` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.grant.access_token_lifetime`; string, optional) — The lifetime of the access token. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"5m"`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.14.oauth_configuration.grant.session_duration`; string, optional) — The duration of the OAuth session. Must be in the format `300ms` or `2h45m`. Valid time units are ns, us (or µs), ms, s, m, h.
            - example: `"24h"`
      - `options_preflight_bypass` (`access-applications-get-an-access-application.response.200.result.14.options_preflight_bypass`; boolean, optional) — Allows options preflight requests to bypass Access authentication and go directly to the origin. Cannot turn on if cors_headers is set.
        - example: `true`
      - `same_site_cookie_attribute` (`access-applications-get-an-access-application.response.200.result.14.same_site_cookie_attribute`; string, optional) — Sets the SameSite cookie setting, which provides increased security against CSRF attacks.
        - example: `"strict"`
      - `scim_config` (`access-applications-get-an-access-application.response.200.result.14.scim_config`; object, optional) — Configuration for provisioning to this application via SCIM. This is currently in closed beta.
        - `idp_uid` (`access-applications-get-an-access-application.response.200.result.14.scim_config.idp_uid`; string, required) — The UID of the IdP to use as the source for SCIM resources to provision to this application.
        - `remote_uri` (`access-applications-get-an-access-application.response.200.result.14.scim_config.remote_uri`; string, required) — The base URI for the application's SCIM-compatible API.
        - `authentication` (`access-applications-get-an-access-application.response.200.result.14.scim_config.authentication`; one of, optional)
          - one of the following: `access_scim_config_single_authentication`, `access_scim_config_multi_authentication`
        - `deactivate_on_delete` (`access-applications-get-an-access-application.response.200.result.14.scim_config.deactivate_on_delete`; boolean, optional) — If false, propagates DELETE requests to the target application for SCIM resources. If true, sets 'active' to false on the SCIM resource. Note: Some targets do not support DELETE operations.
        - `enabled` (`access-applications-get-an-access-application.response.200.result.14.scim_config.enabled`; boolean, optional) — Whether SCIM provisioning is turned on for this application.
        - `mappings` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings`; array of object, optional) — A list of mappings to apply to SCIM resources before provisioning them in this application. These can transform or filter the resources to be provisioned.
          - `schema` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.schema`; string, required) — Which SCIM resource type this mapping applies to.
            - example: `"urn:ietf:params:scim:schemas:core:2.0:User"`
          - `enabled` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.enabled`; boolean, optional) — Whether or not this mapping is enabled.
          - `filter` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.filter`; string, optional) — A [SCIM filter expression](https://datatracker.ietf.org/doc/html/rfc7644#section-3.4.2.2) that matches resources that should be provisioned to this application.
            - example: `"title pr or userType eq \"Intern\""`
          - `operations` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.operations`; object, optional) — Whether or not this mapping applies to creates, updates, or deletes.
            - `create` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.operations.create`; boolean, optional) — Whether or not this mapping applies to create (POST) operations.
            - `delete` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.operations.delete`; boolean, optional) — Whether or not this mapping applies to DELETE operations.
            - `update` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.operations.update`; boolean, optional) — Whether or not this mapping applies to update (PATCH/PUT) operations.
          - `strictness` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.strictness`; string, optional) — The level of adherence to outbound resource schemas when provisioning to this mapping. ‘Strict’ removes unknown values, while ‘passthrough’ passes unknown values to the target.
            - one of `"strict"`, `"passthrough"`
          - `transform_jsonata` (`access-applications-get-an-access-application.response.200.result.14.scim_config.mappings.transform_jsonata`; string, optional) — A [JSONata](https://jsonata.org/) expression that transforms the resource before provisioning it in the application.
            - example: `"$merge([$, {'userName': $substringBefore($.userName, '@') & '+test@' & $substringAfter($.userName, '@')}])"`
      - `session_duration` (`access-applications-get-an-access-application.response.200.result.14.session_duration`; string, optional) — The amount of time that tokens issued for this application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
        - default: `"24h"` · example: `"24h"`
      - `tags` (`access-applications-get-an-access-application.response.200.result.14.tags`; array of string, optional) — The tags you want assigned to an application. Tags are used to filter applications in the App Launcher dashboard.
        - default: `[]`
      - `policies` (`access-applications-get-an-access-application.response.200.result.14.policies`; array of object, optional)
        - `created_at` (`access-applications-get-an-access-application.response.200.result.14.policies.created_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `decision` (`access-applications-get-an-access-application.response.200.result.14.policies.decision`; string, optional) — The action Access will take if a user matches this policy. Infrastructure application policies can only use the Allow action.
          - one of `"allow"`, `"deny"`, `"non_identity"`, `"bypass"` · example: `"allow"`
        - `exclude` (`access-applications-get-an-access-application.response.200.result.14.policies.exclude`; access\_exclude-2 (array), optional) — Rules evaluated with a NOT logical operator. To match the policy, a user cannot meet any of the Exclude rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `id` (`access-applications-get-an-access-application.response.200.result.14.policies.id`; string, optional) — The UUID of the policy
          - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
        - `include` (`access-applications-get-an-access-application.response.200.result.14.policies.include`; access\_include-2 (array), optional) — Rules evaluated with an OR logical operator. A user needs to meet only one of the Include rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `name` (`access-applications-get-an-access-application.response.200.result.14.policies.name`; string, optional) — The name of the Access policy.
          - example: `"Allow devs"`
        - `policy_resolution_account_id` (`access-applications-get-an-access-application.response.200.result.14.policies.policy_resolution_account_id`; string, optional) — The account ID used to resolve policy resources and identity for cross-account WARP authentication. The account must be trusted by the account that owns this policy.
        - `require` (`access-applications-get-an-access-application.response.200.result.14.policies.require`; access\_require-2 (array), optional) — Rules evaluated with an AND logical operator. To match the policy, a user must meet all of the Require rules.
          - default: `[]`
          - one of the following: `access_access_group_rule`, `access_any_valid_service_token_rule`, `access_auth_context_rule`, `access_authentication_method_rule`, `access_azure_group_rule`, `access_certificate_rule`, `access_common_name_rule`, `access_country_rule`, `access_device_posture_rule`, `access_domain_rule`, `access_email_list_rule`, `access_email_rule`, `access_everyone_rule`, `access_external_evaluation_rule`, `access_github_organization_rule`, `access_gsuite_group_rule`, `access_login_method_rule`, `access_ip_list_rule`, `access_ip_rule`, `access_okta_group_rule`, `access_saml_group_rule`, `access_oidc_claim_rule`, `access_service_token_rule`, `access_service_token_tag_rule`, `access_linked_app_token_rule`, `access_user_risk_score_rule`, `access_cloudflare_account_member_rule`
        - `updated_at` (`access-applications-get-an-access-application.response.200.result.14.policies.updated_at`; string, optional)
          - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
        - `approval_groups` (`access-applications-get-an-access-application.response.200.result.14.policies.approval_groups`; array of object, optional) — Administrators who can approve a temporary authentication request.
          - example: `[{"approvals_needed":1,"email_addresses":["test1@cloudflare.com","test2@cloudflare.com"]},{"approvals_needed":3,"email_list_uuid":"597147a1-976b-4ef2-9af0-81d5d007fc34"}]`
          - `approvals_needed` (`access-applications-get-an-access-application.response.200.result.14.policies.approval_groups.approvals_needed`; number, required) — The number of approvals needed to obtain access.
            - minimum: `0` · example: `1`
          - `email_addresses` (`access-applications-get-an-access-application.response.200.result.14.policies.approval_groups.email_addresses`; array of string, optional) — A list of emails that can approve the access request.
            - example: `["test@cloudflare.com","test2@cloudflare.com"]`
          - `email_list_uuid` (`access-applications-get-an-access-application.response.200.result.14.policies.approval_groups.email_list_uuid`; string, optional) — The UUID of an re-usable email list.
        - `approval_required` (`access-applications-get-an-access-application.response.200.result.14.policies.approval_required`; boolean, optional) — Requires the user to request access from an administrator at the start of each session.
          - example: `true`
        - `connection_rules` (`access-applications-get-an-access-application.response.200.result.14.policies.connection_rules`; object, optional) — The rules that define how users may connect to targets secured by your application.
          - `rdp` (`access-applications-get-an-access-application.response.200.result.14.policies.connection_rules.rdp`; object, optional) — The RDP-specific rules that define clipboard behavior for RDP connections.
            - `allowed_clipboard_local_to_remote_formats` (`access-applications-get-an-access-application.response.200.result.14.policies.connection_rules.rdp.allowed_clipboard_local_to_remote_formats`; array of string, optional) — Clipboard formats allowed when copying from local machine to remote RDP session.
              - one of `"text"`, `"file"` · example: `["text","file"]`
            - `allowed_clipboard_remote_to_local_formats` (`access-applications-get-an-access-application.response.200.result.14.policies.connection_rules.rdp.allowed_clipboard_remote_to_local_formats`; array of string, optional) — Clipboard formats allowed when copying from remote RDP session to local machine.
              - one of `"text"`, `"file"` · example: `["text","file"]`
        - `isolation_required` (`access-applications-get-an-access-application.response.200.result.14.policies.isolation_required`; boolean, optional) — Require this application to be served in an isolated browser for users matching this policy. 'Client Web Isolation' must be on for the account in order to use this feature.
          - example: `false`
        - `mfa_config` (`access-applications-get-an-access-application.response.200.result.14.policies.mfa_config`; object, optional) — Configures multi-factor authentication (MFA) settings.
          - `allowed_authenticators` (`access-applications-get-an-access-application.response.200.result.14.policies.mfa_config.allowed_authenticators`; array of string, optional) — Lists the MFA methods that users can authenticate with.
            - one of `"totp"`, `"biometrics"`, `"security_key"` · example: `["totp","biometrics","security_key"]`
          - `mfa_disabled` (`access-applications-get-an-access-application.response.200.result.14.policies.mfa_config.mfa_disabled`; boolean, optional) — Indicates whether to disable MFA for this resource. This option is available at the application and policy level.
            - example: `false`
          - `session_duration` (`access-applications-get-an-access-application.response.200.result.14.policies.mfa_config.session_duration`; string, optional) — Defines the duration of an MFA session. Must be in minutes (m) or hours (h). Minimum: 0m. Maximum: 720h (30 days). Examples:`5m` or `24h`.
            - example: `"24h"`
        - `purpose_justification_prompt` (`access-applications-get-an-access-application.response.200.result.14.policies.purpose_justification_prompt`; string, optional) — A custom message that will appear on the purpose justification screen.
          - example: `"Please enter a justification for entering this protected domain."`
        - `purpose_justification_required` (`access-applications-get-an-access-application.response.200.result.14.policies.purpose_justification_required`; boolean, optional) — Require users to enter a justification when they log in to the application.
          - example: `true`
        - `session_duration` (`access-applications-get-an-access-application.response.200.result.14.policies.session_duration`; string, optional, nullable) — The amount of time that tokens issued for the application will be valid. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h.
          - example: `"24h"`
        - `account_id` (`access-applications-get-an-access-application.response.200.result.14.policies.account_id`; string, optional) — Identifier.
          - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
        - `precedence` (`access-applications-get-an-access-application.response.200.result.14.policies.precedence`; integer, optional) — The order of execution for this policy. Must be unique for each policy within an app.

### 4XX

Get an Access application response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`access-applications-get-an-access-application.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-applications-get-an-access-application.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-applications-get-an-access-application.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-applications-get-an-access-application.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/methods/get/index.md
