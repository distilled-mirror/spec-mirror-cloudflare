---
title: "List OAuth app users"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List OAuth app users

Path: API Reference › Zero Trust › CASB › Integrations › Oauth Apps › Users

`GET /accounts/{account_id}/one/integrations/{id}/oauth-apps/{app_id}/users`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/integrations/{id}/oauth-apps/{app_id}/users`

Returns a paginated list of users who authorized the OAuth app.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`list_oauth_app_users_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`list_oauth_app_users_v2.path.app_id`; string, required) — Vendor app ID.
- `id` (`list_oauth_app_users_v2.path.id`; string, required) — Integration ID.

## Query parameters

- `page` (`list_oauth_app_users_v2.query.page`; integer, optional) — Page number.
- `page_size` (`list_oauth_app_users_v2.query.page_size`; integer, optional) — Number of results per page (max 100).
- `permission` (`list_oauth_app_users_v2.query.permission`; string, optional) — Only return users holding this permission, on any resource unless resource is set.
- `resource` (`list_oauth_app_users_v2.query.resource`; string, optional) — Only return users holding a permission on this resource, given as a resource ID.
- `search` (`list_oauth_app_users_v2.query.search`; string, optional) — Case-insensitive prefix search on the user email.

## Code samples

### cf CLI

```cf
cf zero-trust casb integrations oauth-apps users list \
    --id <id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/integrations/$ID/oauth-apps/$APP_ID/users \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of users.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "consent_type": "user",
      "granted_at": null,
      "grants": [
        {
          "asset_id": "0194f3a2-8d4f-7a21-b3c5-6e9f0a1b2c3d",
          "asset_type": "GoogleWorkspaceThirdPartyApp",
          "id": null,
          "permissions": [
            {
              "id": "https://www.googleapis.com/auth/drive.readonly",
              "name": "drive.readonly",
              "resource": null
            },
            {
              "id": "openid",
              "name": "openid",
              "resource": null
            }
          ]
        }
      ],
      "last_used_at": null,
      "use_count": null,
      "user": {
        "asset_id": "0194f3a2-7c1e-7d40-9b2a-3f6e8c1d5a90",
        "asset_type": "GoogleWorkspaceUser",
        "email": "alex@acme.com",
        "id": "101801618477698336072",
        "name": "Alex Rivera"
      }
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

- `errors` (`list_oauth_app_users_v2.response.200.errors`; array of object, required) — List of errors.
  - default: `[]`
- `messages` (`list_oauth_app_users_v2.response.200.messages`; array of string, required) — List of messages.
  - default: `[]`
- `result` (`list_oauth_app_users_v2.response.200.result`; array of object, required) — List of items.
  - `consent_type` (`list_oauth_app_users_v2.response.200.result.consent_type`; string, required) — How the user's grant was given. Currently always user.
  - `granted_at` (`list_oauth_app_users_v2.response.200.result.granted_at`; string, required, nullable) — When the user first granted access.
    - format: `date-time`
  - `grants` (`list_oauth_app_users_v2.response.200.result.grants`; array of object, required) — The user's grants of the app. A Microsoft user has one grant per resource.
    - `asset_id` (`list_oauth_app_users_v2.response.200.result.grants.asset_id`; string, required, nullable) — Asset identifier of the grant, if known.
      - format: `uuid`
    - `asset_type` (`list_oauth_app_users_v2.response.200.result.grants.asset_type`; string, required, nullable) — Asset type of the grant, such as GoogleWorkspaceThirdPartyApp. Null when asset_id is null.
    - `id` (`list_oauth_app_users_v2.response.200.result.grants.id`; string, required, nullable) — Vendor identifier of the grant. Null when the vendor has no grant object, as with Google Workspace.
    - `permissions` (`list_oauth_app_users_v2.response.200.result.grants.permissions`; array of object, required) — Permissions the grant gives the app.
      - `id` (`list_oauth_app_users_v2.response.200.result.grants.permissions.id`; string, required) — Original vendor scope or permission identifier.
      - `name` (`list_oauth_app_users_v2.response.200.result.grants.permissions.name`; string, required) — Short permission name.
      - `resource` (`list_oauth_app_users_v2.response.200.result.grants.permissions.resource`; object, required, nullable) — API the permission applies to. Null when the vendor has no resource concept.
        - `id` (`list_oauth_app_users_v2.response.200.result.grants.permissions.resource.id`; string, optional) — Vendor identifier of the API the permission applies to.
        - `name` (`list_oauth_app_users_v2.response.200.result.grants.permissions.resource.name`; string, optional, nullable) — Name of the API, such as Microsoft Graph.
  - `last_used_at` (`list_oauth_app_users_v2.response.200.result.last_used_at`; string, required, nullable) — When the user's grant was last used.
    - format: `date-time`
  - `use_count` (`list_oauth_app_users_v2.response.200.result.use_count`; integer, required, nullable) — Number of times the user's grant was used.
  - `user` (`list_oauth_app_users_v2.response.200.result.user`; object, required) — The user who authorized the app.
    - `asset_id` (`list_oauth_app_users_v2.response.200.result.user.asset_id`; string, required, nullable) — Asset identifier of the user, if known.
      - format: `uuid`
    - `asset_type` (`list_oauth_app_users_v2.response.200.result.user.asset_type`; string, required, nullable) — Asset type of the user, such as GoogleWorkspaceUser. Null when asset_id is null.
    - `email` (`list_oauth_app_users_v2.response.200.result.user.email`; string, required, nullable) — User email address.
    - `id` (`list_oauth_app_users_v2.response.200.result.user.id`; string, required) — Vendor identifier of the user.
    - `name` (`list_oauth_app_users_v2.response.200.result.user.name`; string, required, nullable) — User display name.
- `result_info` (`list_oauth_app_users_v2.response.200.result_info`; object, required) — Pagination metadata.
  - `count` (`list_oauth_app_users_v2.response.200.result_info.count`; integer, optional) — Number of items in current page.
  - `next` (`list_oauth_app_users_v2.response.200.result_info.next`; string, optional, nullable) — URL for next page.
    - format: `uri`
  - `page` (`list_oauth_app_users_v2.response.200.result_info.page`; integer, optional) — Current page number.
  - `per_page` (`list_oauth_app_users_v2.response.200.result_info.per_page`; integer, optional) — Number of items per page.
  - `previous` (`list_oauth_app_users_v2.response.200.result_info.previous`; string, optional, nullable) — URL for previous page.
    - format: `uri`
  - `total_count` (`list_oauth_app_users_v2.response.200.result_info.total_count`; integer, optional) — Total number of items.
- `success` (`list_oauth_app_users_v2.response.200.success`; boolean, required) — Whether the request succeeded.

### 400

Invalid request.

### 404

Integration, OAuth app, permission or resource not found.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/integrations/oauth-apps/users/methods/list/index.md
