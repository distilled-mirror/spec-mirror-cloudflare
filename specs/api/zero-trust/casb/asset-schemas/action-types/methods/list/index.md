---
title: "List action types for an asset class"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List action types for an asset class

Path: API Reference › Zero Trust › CASB › Asset Schemas › Action Types

`GET /accounts/{account_id}/data-security/posture/asset_schemas/{asset_class}/action_types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/asset_schemas/{asset_class}/action_types`

Lists the actions that can be run on assets of the given asset class, ordered by display name.
Actions behind a feature gate the account does not hold are not returned.
Results are paginated with a cursor; pass `result_info.cursor` from a response as `cursor` to get the next page.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListAssetSchemaActionTypes.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `asset_class` (`ListAssetSchemaActionTypes.path.asset_class`; string, required) — Asset class identifier (PascalCase), e.g. GoogleWorkspaceThirdPartyApp.
  - one of `"GoogleWorkspaceThirdPartyApp"`, `"MicrosoftOAuth2PermissionGrant"` · example: `"GoogleWorkspaceThirdPartyApp"`

## Query parameters

- `cursor` (`ListAssetSchemaActionTypes.query.cursor`; string, optional) — A cursor for pagination. Obtained from the `result_info.cursor` field of a previous response.
- `per_page` (`ListAssetSchemaActionTypes.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`

## Code samples

### cf CLI

```cf
cf zero-trust casb asset-schemas action-types list \
    --asset-class <asset-class>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/asset_schemas/$ASSET_CLASS/action_types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

OK: Successful HTTP request

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "action_type": "Google Workspace: Revoke Third-Party App Access",
      "asset_class": "GoogleWorkspaceThirdPartyApp",
      "description": "Disconnects a single third-party OAuth application from a single user.",
      "display_name": "Revoke Third-Party App Access",
      "id": "7d736ac5-ed3b-46d5-9375-7025175ba1d9"
    }
  ],
  "result_info": {
    "cursor": "next_cursor_value"
  }
}
```

- `errors` (`ListAssetSchemaActionTypes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.200.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemaActionTypes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.200.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemaActionTypes.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListAssetSchemaActionTypes.response.200.result`; array of object, required) — Action types available for the asset class.
  - `action_type` (`ListAssetSchemaActionTypes.response.200.result.action_type`; string, required) — The machine name of the action type.
    - example: `"Google Workspace: Revoke Third-Party App Access"`
  - `asset_class` (`ListAssetSchemaActionTypes.response.200.result.asset_class`; string, required) — The asset class (PascalCase) the action runs on.
    - example: `"GoogleWorkspaceThirdPartyApp"`
  - `description` (`ListAssetSchemaActionTypes.response.200.result.description`; string, required) — What the action does.
    - example: `"Disconnects a single third-party OAuth application from a single user."`
  - `display_name` (`ListAssetSchemaActionTypes.response.200.result.display_name`; string, required) — The name shown to users.
    - example: `"Revoke Third-Party App Access"`
  - `id` (`ListAssetSchemaActionTypes.response.200.result.id`; string, required) — The action type identifier.
    - format: `uuid` · example: `"7d736ac5-ed3b-46d5-9375-7025175ba1d9"`
- `result_info` (`ListAssetSchemaActionTypes.response.200.result_info`; object, required) — Pagination and result information.
  - `cursor` (`ListAssetSchemaActionTypes.response.200.result_info.cursor`; string, optional, nullable) — Cursor for the next page. Null when there are no more results.
    - example: `"next_cursor_value"`

### 400

Bad Request: Unsupported asset class or invalid cursor or per_page

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListAssetSchemaActionTypes.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.400.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemaActionTypes.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.400.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemaActionTypes.response.400.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 401

Unauthorized: Authentication required

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListAssetSchemaActionTypes.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.401.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemaActionTypes.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.401.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemaActionTypes.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Insufficient permissions or feature gate disabled

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListAssetSchemaActionTypes.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.403.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemaActionTypes.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.403.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemaActionTypes.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 429

Too Many Requests: the request was rate limited. Retry after the number of
seconds in the `Retry-After` header (always present; 1 when no more specific
delay is known).
Errors contain code 11024 (`posture.api.rate_limited`).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

Headers:

- `Retry-After` (`ListAssetSchemaActionTypes.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListAssetSchemaActionTypes.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.429.errors.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListAssetSchemaActionTypes.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListAssetSchemaActionTypes.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListAssetSchemaActionTypes.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListAssetSchemaActionTypes.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListAssetSchemaActionTypes.response.429.messages.source`; object, optional)
    - `pointer` (`ListAssetSchemaActionTypes.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListAssetSchemaActionTypes.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/asset-schemas/action-types/methods/list/index.md
