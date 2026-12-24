---
title: "List OAuth apps"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List OAuth apps

Path: API Reference › Zero Trust › CASB › Oauth Apps

`GET /accounts/{account_id}/one/oauth-apps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/one/oauth-apps`

Returns a paginated list of third-party OAuth apps authorized in the account's integrations.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`list_oauth_apps_v2.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `integration` (`list_oauth_apps_v2.query.integration`; string, optional) — Only return apps of this integration.
- `page` (`list_oauth_apps_v2.query.page`; integer, optional) — Page number.
- `page_size` (`list_oauth_apps_v2.query.page_size`; integer, optional) — Number of results per page (max 100).
- `search` (`list_oauth_apps_v2.query.search`; string, optional) — Case-insensitive prefix search on the app name or the integration name.

## Code samples

### cf CLI

```cf
cf zero-trust casb oauth-apps list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/one/oauth-apps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of OAuth apps.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "applies_to_all_users": true,
      "client_id": "c7a3f1d9-2b68-4e0a-8d15-4f9e6b2c7a10",
      "created_at": "2025-03-11T09:14:22Z",
      "enabled": true,
      "id": "5b1c9d2e-3f40-4a8b-9c6d-7e2f1a0b3c45",
      "integration": {
        "application": "MICROSOFT_INTERNAL",
        "can_remediate": true,
        "id": "0192f3a1-7c2e-7b10-9a4d-5e8c1f2a3b44",
        "name": "Contoso Microsoft 365"
      },
      "name": "Contoso Mail Sync",
      "permission_count": 2,
      "permission_types": [
        {
          "id": "Mail.Read",
          "name": "Mail.Read"
        },
        {
          "id": "User.Read",
          "name": "User.Read"
        }
      ],
      "publisher": "Contoso Ltd",
      "user_count": 12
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

- `errors` (`list_oauth_apps_v2.response.200.errors`; array of object, required) — List of errors.
  - default: `[]`
- `messages` (`list_oauth_apps_v2.response.200.messages`; array of string, required) — List of messages.
  - default: `[]`
- `result` (`list_oauth_apps_v2.response.200.result`; array of object, required) — List of items.
  - `applies_to_all_users` (`list_oauth_apps_v2.response.200.result.applies_to_all_users`; boolean, required) — Whether any permission was granted to all users by an admin.
  - `client_id` (`list_oauth_apps_v2.response.200.result.client_id`; string, required, nullable) — OAuth client ID, when the vendor provides it.
  - `created_at` (`list_oauth_apps_v2.response.200.result.created_at`; string, required, nullable) — When the app was created, when available.
    - format: `date-time`
  - `enabled` (`list_oauth_apps_v2.response.200.result.enabled`; boolean, required, nullable) — Whether the app is enabled, when available.
  - `id` (`list_oauth_apps_v2.response.200.result.id`; string, required) — Vendor identifier of the app.
  - `integration` (`list_oauth_apps_v2.response.200.result.integration`; object, required) — Integration the app is authorized in.
    - `application` (`list_oauth_apps_v2.response.200.result.integration.application`; string, required) — Application of the integration.
    - `can_remediate` (`list_oauth_apps_v2.response.200.result.integration.can_remediate`; boolean, required) — Whether the integration has auto remediation enabled, so a user can remediate the app manually.
    - `id` (`list_oauth_apps_v2.response.200.result.integration.id`; string, required) — Integration ID.
      - format: `uuid`
    - `name` (`list_oauth_apps_v2.response.200.result.integration.name`; string, required) — Name of the integration.
  - `name` (`list_oauth_apps_v2.response.200.result.name`; string, required) — App display name.
  - `permission_count` (`list_oauth_apps_v2.response.200.result.permission_count`; integer, required) — Number of distinct permissions granted to the app.
  - `permission_types` (`list_oauth_apps_v2.response.200.result.permission_types`; array of object, required) — Distinct permissions granted to the app, sorted by name.
    - `id` (`list_oauth_apps_v2.response.200.result.permission_types.id`; string, required) — Original vendor scope or permission identifier.
    - `name` (`list_oauth_apps_v2.response.200.result.permission_types.name`; string, required) — Short permission name.
  - `publisher` (`list_oauth_apps_v2.response.200.result.publisher`; string, required, nullable) — Verified publisher name, when available.
  - `user_count` (`list_oauth_apps_v2.response.200.result.user_count`; integer, required) — Number of users who authorized the app themselves.
- `result_info` (`list_oauth_apps_v2.response.200.result_info`; object, required) — Pagination metadata.
  - `count` (`list_oauth_apps_v2.response.200.result_info.count`; integer, optional) — Number of items in current page.
  - `next` (`list_oauth_apps_v2.response.200.result_info.next`; string, optional, nullable) — URL for next page.
    - format: `uri`
  - `page` (`list_oauth_apps_v2.response.200.result_info.page`; integer, optional) — Current page number.
  - `per_page` (`list_oauth_apps_v2.response.200.result_info.per_page`; integer, optional) — Number of items per page.
  - `previous` (`list_oauth_apps_v2.response.200.result_info.previous`; string, optional, nullable) — URL for previous page.
    - format: `uri`
  - `total_count` (`list_oauth_apps_v2.response.200.result_info.total_count`; integer, optional) — Total number of items.
- `success` (`list_oauth_apps_v2.response.200.success`; boolean, required) — Whether the request succeeded.

### 400

Invalid request.

### 404

Integration not found.


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/oauth-apps/methods/list/index.md
