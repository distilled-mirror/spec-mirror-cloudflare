---
title: "Get OAuth app"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get OAuth app

Path: API Reference › Zero Trust › CASB › Integrations › Oauth Apps

`GET /accounts/{account_id}/one/integrations/{id}/oauth-apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/integrations/{id}/oauth-apps/{app_id}`

Returns one third-party OAuth app authorized in the integration, with its permissions.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`get_oauth_app_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`get_oauth_app_v2.path.app_id`; string, required) — Vendor app ID.
- `id` (`get_oauth_app_v2.path.id`; string, required) — Integration ID.

## Code samples

### cf CLI

```cf
cf zero-trust casb integrations oauth-apps get <app-id> \
    --id <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/integrations/$ID/oauth-apps/$APP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

OAuth app details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "applies_to_all_users": true,
    "client_id": "c7a3f1d9-2b68-4e0a-8d15-4f9e6b2c7a10",
    "created_at": "2025-03-11T09:14:22Z",
    "enabled": true,
    "id": "5b1c9d2e-3f40-4a8b-9c6d-7e2f1a0b3c45",
    "name": "Contoso Mail Sync",
    "permission_count": 2,
    "permissions": [
      {
        "applies_to_all_users": false,
        "description": "Read user mail",
        "id": "Mail.Read",
        "name": "Mail.Read",
        "resource": {
          "id": "9f2e4c10-6a3b-4d7e-8b15-2c0a9e7d3f66",
          "name": "Microsoft Graph"
        },
        "type": "delegated",
        "user_count": 12
      },
      {
        "applies_to_all_users": true,
        "description": "Sign in and read user profile",
        "id": "User.Read",
        "name": "User.Read",
        "resource": {
          "id": "9f2e4c10-6a3b-4d7e-8b15-2c0a9e7d3f66",
          "name": "Microsoft Graph"
        },
        "type": "delegated",
        "user_count": null
      }
    ],
    "publisher": "Contoso Ltd",
    "user_count": 12
  },
  "success": true
}
```

- `result` (`get_oauth_app_v2.response.200.result`; object, required) — The requested item.
  - `applies_to_all_users` (`get_oauth_app_v2.response.200.result.applies_to_all_users`; boolean, required) — Whether any permission was granted to all users by an admin.
  - `client_id` (`get_oauth_app_v2.response.200.result.client_id`; string, required, nullable) — OAuth client ID, when the vendor provides it.
  - `created_at` (`get_oauth_app_v2.response.200.result.created_at`; string, required, nullable) — When the app was created, when available.
    - format: `date-time`
  - `enabled` (`get_oauth_app_v2.response.200.result.enabled`; boolean, required, nullable) — Whether the app is enabled, when available.
  - `id` (`get_oauth_app_v2.response.200.result.id`; string, required) — Vendor identifier of the app.
  - `name` (`get_oauth_app_v2.response.200.result.name`; string, required) — App display name.
  - `permission_count` (`get_oauth_app_v2.response.200.result.permission_count`; integer, required) — Number of distinct permissions granted to the app.
  - `permissions` (`get_oauth_app_v2.response.200.result.permissions`; array of object, required) — Permissions granted to the app.
    - `applies_to_all_users` (`get_oauth_app_v2.response.200.result.permissions.applies_to_all_users`; boolean, required) — Whether an admin granted the permission to all users.
    - `description` (`get_oauth_app_v2.response.200.result.permissions.description`; string, required, nullable) — Readable description of the permission.
    - `id` (`get_oauth_app_v2.response.200.result.permissions.id`; string, required) — Original vendor scope or permission identifier.
    - `name` (`get_oauth_app_v2.response.200.result.permissions.name`; string, required) — Short permission name.
    - `resource` (`get_oauth_app_v2.response.200.result.permissions.resource`; object, required, nullable) — API the permission applies to. Null when the vendor has no resource concept.
      - `id` (`get_oauth_app_v2.response.200.result.permissions.resource.id`; string, optional) — Vendor identifier of the API the permission applies to.
      - `name` (`get_oauth_app_v2.response.200.result.permissions.resource.name`; string, optional, nullable) — Name of the API, such as Microsoft Graph.
    - `type` (`get_oauth_app_v2.response.200.result.permissions.type`; string, required) — Permission type. Currently always delegated.
    - `user_count` (`get_oauth_app_v2.response.200.result.permissions.user_count`; integer, required, nullable) — Number of users holding the permission. Null when it is granted to all users.
  - `publisher` (`get_oauth_app_v2.response.200.result.publisher`; string, required, nullable) — Verified publisher name, when available.
  - `user_count` (`get_oauth_app_v2.response.200.result.user_count`; integer, required) — Number of users who authorized the app themselves.
- `success` (`get_oauth_app_v2.response.200.success`; boolean, required) — Whether the request succeeded.
- `errors` (`get_oauth_app_v2.response.200.errors`; array of object, optional) — List of errors.
  - default: `[]`
- `messages` (`get_oauth_app_v2.response.200.messages`; array of string, optional) — List of messages.
  - default: `[]`

### 404

Integration or OAuth app not found.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/integrations/oauth-apps/methods/get/index.md
