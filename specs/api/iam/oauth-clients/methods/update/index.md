---
title: "Update OAuth Client"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update OAuth Client

Path: API Reference › IAM › Oauth Clients

`PATCH /accounts/{account_id}/oauth_clients/{oauth_client_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/oauth_clients/{oauth_client_id}`

Update an existing OAuth client. Only include fields you want to update.

Accepted token permissions (at least one required): `OAuth Client Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`oauth-clients-update.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `oauth_client_id` (`oauth-clients-update.path.oauth_client_id`; string, required) — The unique identifier for an OAuth client.
  - example: `"a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4"`

## Request body

_Required._

- `allowed_cors_origins` (`oauth-clients-update.allowed_cors_origins`; array of string, optional) — Array of allowed CORS origins.
  - example: `["https://example.com"]`
- `client_name` (`oauth-clients-update.client_name`; string, optional) — Human-readable name of the OAuth client.
  - example: `"My OAuth App"`
- `client_uri` (`oauth-clients-update.client_uri`; string, optional) — URL of the home page of the client.
  - example: `"https://example.com"`
- `grant_types` (`oauth-clients-update.grant_types`; array of string, optional) — Array of OAuth grant types the client is allowed to use. `authorization_code` is required; `refresh_token` may be included optionally.
  - one of `"authorization_code"`, `"refresh_token"` · example: `["authorization_code","refresh_token"]`
- `logo_uri` (`oauth-clients-update.logo_uri`; string, optional) — URL of the client's logo.
  - example: `"https://example.com/logo.png"`
- `optional_scopes` (`oauth-clients-update.optional_scopes`; array of string, optional) — Scopes that the authorizing user may decline during consent. Each value must also appear in `scopes`. The scopes `openid`, `offline`, and `offline_access` cannot be optional.
  - example: `["account.write"]`
- `policy_uri` (`oauth-clients-update.policy_uri`; string, optional) — URL that points to a privacy policy document.
  - example: `"https://example.com/privacy"`
- `post_logout_redirect_uris` (`oauth-clients-update.post_logout_redirect_uris`; array of string, optional) — Array of allowed post-logout redirect URIs.
  - example: `["https://example.com/logout"]`
- `redirect_uris` (`oauth-clients-update.redirect_uris`; array of string, optional) — Array of allowed redirect URIs for the client.
  - example: `["https://example.com/callback"]`
- `response_types` (`oauth-clients-update.response_types`; array of string, optional) — Array of OAuth response types the client is allowed to use.
  - one of `"token"`, `"id_token"`, `"code"` · example: `["code"]`
- `scopes` (`oauth-clients-update.scopes`; array of string, optional) — Array of OAuth scopes the client is allowed to request. Colon-delimited scopes are not accepted. Dot-delimited scopes are validated against available OAuth API scopes; simple identity scopes are allowed. Protocol scopes `offline_access` and `openid` are added or removed automatically based on `grant_types` and `response_types`.
  - example: `["account.read"]`
- `token_endpoint_auth_method` (`oauth-clients-update.token_endpoint_auth_method`; string, optional) — The authentication method the client uses at the token endpoint.
  - one of `"none"`, `"client_secret_basic"`, `"client_secret_post"` · example: `"client_secret_post"`
- `tos_uri` (`oauth-clients-update.tos_uri`; string, optional) — URL that points to a terms of service document.
  - example: `"https://example.com/tos"`
- `visibility` (`oauth-clients-update.visibility`; string, optional) — Promote the OAuth client from private to public visibility. Only `public` is accepted; demotion to `private` is not supported. Promotion requires a non-empty client name, logo URI, verified client URI host, and at least one non-identity scope.
  - one of `"public"` · example: `"public"`

## Example request

```json
{
  "allowed_cors_origins": [
    "https://example.com"
  ],
  "client_name": "My OAuth App",
  "client_uri": "https://example.com",
  "grant_types": [
    "authorization_code",
    "refresh_token"
  ],
  "logo_uri": "https://example.com/logo.png",
  "optional_scopes": [
    "account.write"
  ],
  "policy_uri": "https://example.com/privacy",
  "post_logout_redirect_uris": [
    "https://example.com/logout"
  ],
  "redirect_uris": [
    "https://example.com/callback"
  ],
  "response_types": [
    "code"
  ],
  "scopes": [
    "account.read"
  ],
  "token_endpoint_auth_method": "client_secret_post",
  "tos_uri": "https://example.com/tos",
  "visibility": "public"
}
```

## Code samples

### cf CLI

```cf
cf iam oauth-clients update <oauth-client-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/oauth_clients/$OAUTH_CLIENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"allowed_cors_origins":["https://example.com"],"client_name":"My OAuth App","client_uri":"https://example.com","grant_types":["authorization_code","refresh_token"],"logo_uri":"https://example.com/logo.png","optional_scopes":["account.write"],"policy_uri":"https://example.com/privacy","post_logout_redirect_uris":["https://example.com/logout"],"redirect_uris":["https://example.com/callback"],"response_types":["code"],"scopes":["account.read"],"token_endpoint_auth_method":"client_secret_post","tos_uri":"https://example.com/tos","visibility":"public"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const oauthClient = await client.iam.oauthClients.update('a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(oauthClient.client_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
oauth_client = client.iam.oauth_clients.update(
    oauth_client_id="a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(oauth_client.client_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/iam"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  oauthClient, err := client.IAM.OAuthClients.Update(
    context.TODO(),
    "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    iam.OAuthClientUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", oauthClient.ClientID)
}

```

### Terraform

```terraform
resource "cloudflare_oauth_client" "example_oauth_client" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  client_name = "My OAuth App"
  grant_types = ["authorization_code", "refresh_token"]
  redirect_uris = ["https://example.com/callback"]
  response_types = ["code"]
  scopes = ["account.read"]
  token_endpoint_auth_method = "client_secret_post"
  allowed_cors_origins = ["https://example.com"]
  client_uri = "https://example.com"
  logo_uri = "https://example.com/logo.png"
  optional_scopes = ["account.write"]
  policy_uri = "https://example.com/privacy"
  post_logout_redirect_uris = ["https://example.com/logout"]
  tos_uri = "https://example.com/tos"
}
```

## Responses

### 200

Update OAuth Client response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "allowed_cors_origins": [
      "https://example.com"
    ],
    "client_name": "My OAuth App",
    "client_uri": "https://example.com",
    "grant_types": [
      "authorization_code",
      "refresh_token"
    ],
    "logo_uri": "https://example.com/logo.png",
    "optional_scopes": [
      "account.write"
    ],
    "policy_uri": "https://example.com/privacy",
    "post_logout_redirect_uris": [
      "https://example.com/logout"
    ],
    "redirect_uris": [
      "https://example.com/callback"
    ],
    "response_types": [
      "code"
    ],
    "scopes": [
      "account.read"
    ],
    "token_endpoint_auth_method": "client_secret_post",
    "tos_uri": "https://example.com/tos",
    "client_id": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4",
    "client_uri_verification": {
      "status": "in_progress",
      "text": "cloudflare_oauth_client_publisher=example"
    },
    "created_at": "2025-01-01T00:00:00Z",
    "has_rotated_secret": false,
    "promoted_at": "2026-05-13T12:00:00Z",
    "updated_at": "2025-01-01T00:00:00Z",
    "visibility": "private"
  }
}
```

- `errors` (`oauth-clients-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`oauth-clients-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-clients-update.response.200.errors.message`; string, required)
  - `documentation_url` (`oauth-clients-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`oauth-clients-update.response.200.errors.source`; object, optional)
    - `pointer` (`oauth-clients-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`oauth-clients-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`oauth-clients-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`oauth-clients-update.response.200.messages.message`; string, required)
  - `documentation_url` (`oauth-clients-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`oauth-clients-update.response.200.messages.source`; object, optional)
    - `pointer` (`oauth-clients-update.response.200.messages.source.pointer`; string, optional)
- `success` (`oauth-clients-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`oauth-clients-update.response.200.result`; object, optional) — An OAuth 2.0 client registration.
  - `client_id` (`oauth-clients-update.response.200.result.client_id`; string, required) — The unique identifier for an OAuth client.
    - example: `"a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4"`
  - `visibility` (`oauth-clients-update.response.200.result.visibility`; string, required) — Visibility of the OAuth client.
    - one of `"public"`, `"private"` · example: `"private"`
  - `allowed_cors_origins` (`oauth-clients-update.response.200.result.allowed_cors_origins`; array of string, optional) — Array of allowed CORS origins.
    - example: `["https://example.com"]`
  - `client_name` (`oauth-clients-update.response.200.result.client_name`; string, optional) — Human-readable name of the OAuth client.
    - example: `"My OAuth App"`
  - `client_uri` (`oauth-clients-update.response.200.result.client_uri`; string, optional) — URL of the home page of the client.
    - example: `"https://example.com"`
  - `grant_types` (`oauth-clients-update.response.200.result.grant_types`; array of string, optional) — Array of OAuth grant types the client is allowed to use. `authorization_code` is required; `refresh_token` may be included optionally.
    - one of `"authorization_code"`, `"refresh_token"` · example: `["authorization_code","refresh_token"]`
  - `logo_uri` (`oauth-clients-update.response.200.result.logo_uri`; string, optional) — URL of the client's logo.
    - example: `"https://example.com/logo.png"`
  - `optional_scopes` (`oauth-clients-update.response.200.result.optional_scopes`; array of string, optional) — Scopes that the authorizing user may decline during consent. Each value must also appear in `scopes`. The scopes `openid`, `offline`, and `offline_access` cannot be optional.
    - example: `["account.write"]`
  - `policy_uri` (`oauth-clients-update.response.200.result.policy_uri`; string, optional) — URL that points to a privacy policy document.
    - example: `"https://example.com/privacy"`
  - `post_logout_redirect_uris` (`oauth-clients-update.response.200.result.post_logout_redirect_uris`; array of string, optional) — Array of allowed post-logout redirect URIs.
    - example: `["https://example.com/logout"]`
  - `redirect_uris` (`oauth-clients-update.response.200.result.redirect_uris`; array of string, optional) — Array of allowed redirect URIs for the client.
    - example: `["https://example.com/callback"]`
  - `response_types` (`oauth-clients-update.response.200.result.response_types`; array of string, optional) — Array of OAuth response types the client is allowed to use.
    - one of `"token"`, `"id_token"`, `"code"` · example: `["code"]`
  - `scopes` (`oauth-clients-update.response.200.result.scopes`; array of string, optional) — Array of OAuth scopes the client is allowed to request. Colon-delimited scopes are not accepted. Dot-delimited scopes are validated against available OAuth API scopes; simple identity scopes are allowed. Protocol scopes `offline_access` and `openid` are added or removed automatically based on `grant_types` and `response_types`.
    - example: `["account.read"]`
  - `token_endpoint_auth_method` (`oauth-clients-update.response.200.result.token_endpoint_auth_method`; string, optional) — The authentication method the client uses at the token endpoint.
    - one of `"none"`, `"client_secret_basic"`, `"client_secret_post"` · example: `"client_secret_post"`
  - `tos_uri` (`oauth-clients-update.response.200.result.tos_uri`; string, optional) — URL that points to a terms of service document.
    - example: `"https://example.com/tos"`
  - `client_uri_verification` (`oauth-clients-update.response.200.result.client_uri_verification`; object, optional) — Client URI domain control verification state.
    - `status` (`oauth-clients-update.response.200.result.client_uri_verification.status`; string, optional) — Current verification status for the client URI host.
      - one of `"pending"`, `"in_progress"`, `"verified"`, `"failed"` · example: `"in_progress"`
    - `text` (`oauth-clients-update.response.200.result.client_uri_verification.text`; string, optional) — Exact TXT record value that must be added to DNS to prove ownership of the client URI host.
      - example: `"cloudflare_oauth_client_publisher=example"`
  - `created_at` (`oauth-clients-update.response.200.result.created_at`; string, optional) — Timestamp when the OAuth client was created.
    - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
  - `has_rotated_secret` (`oauth-clients-update.response.200.result.has_rotated_secret`; boolean, optional) — Indicates whether the client has a rotated secret that has not yet been deleted.
    - example: `false`
  - `promoted_at` (`oauth-clients-update.response.200.result.promoted_at`; string, optional) — Timestamp when the OAuth client was promoted to public visibility.
    - format: `date-time` · example: `"2026-05-13T12:00:00Z"`
  - `updated_at` (`oauth-clients-update.response.200.result.updated_at`; string, optional) — Timestamp when the OAuth client was last updated.
    - format: `date-time` · example: `"2025-01-01T00:00:00Z"`

### 4XX

Update OAuth Client response failure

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

- `errors` (`oauth-clients-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`oauth-clients-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`oauth-clients-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`oauth-clients-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/oauth-clients/methods/update/index.md
