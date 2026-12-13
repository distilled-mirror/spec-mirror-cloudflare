---
title: "Get application references"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get application references

Path: API Reference › Accounts › Applications

`GET /accounts/{account_id}/resource-library/applications/{id}/references`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/resource-library/applications/{id}/references`

List the resources in the account that reference a custom application, such as Gateway rules. This is the same list a delete of the application returns when it is rejected. A delete checks the references again, so the list can change before the delete runs.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`, `Resource Library Read`, `Resource Library Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getResourceLibraryApplicationReferences.path.account_id`; string, required) — Account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`getResourceLibraryApplicationReferences.path.id`; integer, required) — Application ID of a custom application in the account.
  - format: `int64` · maximum: `4294967295` · minimum: `0` · example: `498`

## Code samples

### cf CLI

```cf
cf accounts applications references <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/resource-library/applications/$ID/references \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The resources that reference the application. The list is empty when nothing references it.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "name": "Allow Spotify",
      "type": "Rule"
    }
  ]
}
```

- `errors` (`getResourceLibraryApplicationReferences.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getResourceLibraryApplicationReferences.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getResourceLibraryApplicationReferences.response.200.errors.message`; string, required)
  - `documentation_url` (`getResourceLibraryApplicationReferences.response.200.errors.documentation_url`; string, optional)
  - `source` (`getResourceLibraryApplicationReferences.response.200.errors.source`; object, optional)
    - `pointer` (`getResourceLibraryApplicationReferences.response.200.errors.source.pointer`; string, optional)
- `messages` (`getResourceLibraryApplicationReferences.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getResourceLibraryApplicationReferences.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getResourceLibraryApplicationReferences.response.200.messages.message`; string, required)
  - `documentation_url` (`getResourceLibraryApplicationReferences.response.200.messages.documentation_url`; string, optional)
  - `source` (`getResourceLibraryApplicationReferences.response.200.messages.source`; object, optional)
    - `pointer` (`getResourceLibraryApplicationReferences.response.200.messages.source.pointer`; string, optional)
- `success` (`getResourceLibraryApplicationReferences.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`getResourceLibraryApplicationReferences.response.200.result`; array of object, required) — The complete list of resources in the account that reference the application.
  - `id` (`getResourceLibraryApplicationReferences.response.200.result.id`; string, required) — The public identifier of the referencing resource.
    - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `name` (`getResourceLibraryApplicationReferences.response.200.result.name`; string, required) — The name of the referencing resource.
    - example: `"Allow Spotify"`
  - `type` (`getResourceLibraryApplicationReferences.response.200.result.type`; string, required) — The resource type, such as Rule or Profile. Additional types may be returned.
    - example: `"Rule"`

### 403

The authenticated principal does not have access to the requested account.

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

- `errors` (`getResourceLibraryApplicationReferences.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryApplicationReferences.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryApplicationReferences.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryApplicationReferences.response.403.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 502

The references could not be listed because a required validation was unavailable.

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

- `errors` (`getResourceLibraryApplicationReferences.response.502.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryApplicationReferences.response.502.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryApplicationReferences.response.502.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryApplicationReferences.response.502.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Get application references response failure. The application ID must be a custom application in the account.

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

- `errors` (`getResourceLibraryApplicationReferences.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryApplicationReferences.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryApplicationReferences.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryApplicationReferences.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/applications/methods/references/index.md
