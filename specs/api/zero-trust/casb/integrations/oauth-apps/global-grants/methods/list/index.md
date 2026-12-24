---
title: "List OAuth app global grants"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List OAuth app global grants

Path: API Reference › Zero Trust › CASB › Integrations › Oauth Apps › Global Grants

`GET /accounts/{account_id}/one/integrations/{id}/oauth-apps/{app_id}/global-grants`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/integrations/{id}/oauth-apps/{app_id}/global-grants`

Returns the app's grants to all users, one per vendor grant.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`list_oauth_app_global_grants_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`list_oauth_app_global_grants_v2.path.app_id`; string, required) — Vendor app ID.
- `id` (`list_oauth_app_global_grants_v2.path.id`; string, required) — Integration ID.

## Code samples

### cf CLI

```cf
cf zero-trust casb integrations oauth-apps global-grants list \
    --id <id> \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/integrations/$ID/oauth-apps/$APP_ID/global-grants \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of global grants.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "asset_id": "0194f3a2-ab12-7c43-d5e7-8a1b2c3d4e5f",
      "asset_type": "MicrosoftOAuth2PermissionGrant",
      "id": "cMmjItSKIEGBJzAIN_h_LJWd3Ji2SVpAs8CDTpaacIs33-jCp8aITYmx_rTx_afF",
      "permissions": [
        {
          "id": "User.Read",
          "name": "User.Read",
          "resource": {
            "id": "9f2e4c10-6a3b-4d7e-8b15-2c0a9e7d3f66",
            "name": "Microsoft Graph"
          }
        }
      ]
    }
  ],
  "result_info": {
    "count": 0,
    "next": null,
    "page": 0,
    "per_page": 0,
    "previous": null,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`list_oauth_app_global_grants_v2.response.200.errors`; array of object, required) — List of errors.
  - default: `[]`
- `messages` (`list_oauth_app_global_grants_v2.response.200.messages`; array of string, required) — List of messages.
  - default: `[]`
- `result` (`list_oauth_app_global_grants_v2.response.200.result`; array of object, required) — List of items.
  - `asset_id` (`list_oauth_app_global_grants_v2.response.200.result.asset_id`; string, required, nullable) — Asset identifier of the grant, if known.
    - format: `uuid`
  - `asset_type` (`list_oauth_app_global_grants_v2.response.200.result.asset_type`; string, required, nullable) — Asset type of the grant, such as GoogleWorkspaceThirdPartyApp. Null when asset_id is null.
  - `id` (`list_oauth_app_global_grants_v2.response.200.result.id`; string, required, nullable) — Vendor identifier of the grant. Null when the vendor has no grant object, as with Google Workspace.
  - `permissions` (`list_oauth_app_global_grants_v2.response.200.result.permissions`; array of object, required) — Permissions the grant gives the app.
    - `id` (`list_oauth_app_global_grants_v2.response.200.result.permissions.id`; string, required) — Original vendor scope or permission identifier.
    - `name` (`list_oauth_app_global_grants_v2.response.200.result.permissions.name`; string, required) — Short permission name.
    - `resource` (`list_oauth_app_global_grants_v2.response.200.result.permissions.resource`; object, required, nullable) — API the permission applies to. Null when the vendor has no resource concept.
      - `id` (`list_oauth_app_global_grants_v2.response.200.result.permissions.resource.id`; string, optional) — Vendor identifier of the API the permission applies to.
      - `name` (`list_oauth_app_global_grants_v2.response.200.result.permissions.resource.name`; string, optional, nullable) — Name of the API, such as Microsoft Graph.
- `result_info` (`list_oauth_app_global_grants_v2.response.200.result_info`; object, required) — Pagination metadata.
  - `count` (`list_oauth_app_global_grants_v2.response.200.result_info.count`; integer, optional) — Number of items in current page.
  - `next` (`list_oauth_app_global_grants_v2.response.200.result_info.next`; string, optional, nullable) — URL for next page.
    - format: `uri`
  - `page` (`list_oauth_app_global_grants_v2.response.200.result_info.page`; integer, optional) — Current page number.
  - `per_page` (`list_oauth_app_global_grants_v2.response.200.result_info.per_page`; integer, optional) — Number of items per page.
  - `previous` (`list_oauth_app_global_grants_v2.response.200.result_info.previous`; string, optional, nullable) — URL for previous page.
    - format: `uri`
  - `total_count` (`list_oauth_app_global_grants_v2.response.200.result_info.total_count`; integer, optional) — Total number of items.
- `success` (`list_oauth_app_global_grants_v2.response.200.success`; boolean, required) — Whether the request succeeded.

### 404

Integration or OAuth app not found.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/integrations/oauth-apps/global-grants/methods/list/index.md
