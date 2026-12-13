---
title: "Get current user profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get current user profile

Path: API Reference › Cloudforce One › Requests › User

`GET /accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/user/me`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/{project_type}/user/me`

Get the current user's profile in a specific RFI project.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_UserGetSelf.path.account_id`; string, required) — Account ID
- `project_type` (`get_UserGetSelf.path.project_type`; string, required) — RFI project type

## Code samples

### cf CLI

```cf
cf cloudforce-one requests user get <project-type>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/$PROJECT_TYPE/user/me \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

User profile retrieved successfully

#### Example

```json
{
  "display_name": "string",
  "id": "string"
}
```

- `id` (`get_UserGetSelf.response.200.id`; string, required) — Unique user ID
  - minLength: `1`
- `display_name` (`get_UserGetSelf.response.200.display_name`; string, optional) — User display name

### 404

User not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/user/methods/get/index.md
