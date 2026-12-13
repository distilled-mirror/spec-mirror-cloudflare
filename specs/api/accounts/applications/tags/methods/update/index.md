---
title: "Set application tags"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set application tags

Path: API Reference › Accounts › Applications › Tags

`PUT /accounts/{account_id}/resource-library/applications/{id}/tags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/resource-library/applications/{id}/tags`

Replace the account's tags on an application. The request holds the full tag set: keys that are left out are removed, and an empty `tags` object removes every tag. An empty value makes a key-only tag.
Any application available to the account can be tagged, including global applications. Tags belong to the account, so other accounts do not see them.
Tagging an application needs the same permission as editing it. Tag-based rules match tags exactly, by key and value, and are case-sensitive.
When two requests for the same application overlap, the one that finishes last decides the tags, and the other may fail.

Accepted token permissions (at least one required): `Zero Trust Write`, `Resource Library Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`setResourceLibraryApplicationTags.path.account_id`; string, required) — Account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`setResourceLibraryApplicationTags.path.id`; integer, required) — Application ID.
  - format: `int64` · maximum: `4294967295` · minimum: `0` · example: `498`

## Request body

_Required._

- `tags` (`setResourceLibraryApplicationTags.tags`; map of string, required) — Tags as key-value pairs. An empty value makes a key-only tag.
  - example: `{"env":"prod","vc":""}`

## Example request

```json
{
  "tags": {
    "env": "prod",
    "vc": ""
  }
}
```

## Code samples

### cf CLI

```cf
cf accounts applications tags update <id> \
    --tags <tags>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/resource-library/applications/$ID/tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"tags":{"env":"prod","vc":""}}'
```

## Responses

### 200

The application's tags after the change.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "tags": {
      "env": "prod",
      "vc": ""
    }
  }
}
```

- `errors` (`setResourceLibraryApplicationTags.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`setResourceLibraryApplicationTags.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`setResourceLibraryApplicationTags.response.200.errors.message`; string, required)
  - `documentation_url` (`setResourceLibraryApplicationTags.response.200.errors.documentation_url`; string, optional)
  - `source` (`setResourceLibraryApplicationTags.response.200.errors.source`; object, optional)
    - `pointer` (`setResourceLibraryApplicationTags.response.200.errors.source.pointer`; string, optional)
- `messages` (`setResourceLibraryApplicationTags.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`setResourceLibraryApplicationTags.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`setResourceLibraryApplicationTags.response.200.messages.message`; string, required)
  - `documentation_url` (`setResourceLibraryApplicationTags.response.200.messages.documentation_url`; string, optional)
  - `source` (`setResourceLibraryApplicationTags.response.200.messages.source`; object, optional)
    - `pointer` (`setResourceLibraryApplicationTags.response.200.messages.source.pointer`; string, optional)
- `success` (`setResourceLibraryApplicationTags.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`setResourceLibraryApplicationTags.response.200.result`; object, required)
  - `tags` (`setResourceLibraryApplicationTags.response.200.result.tags`; map of string, required) — Tags as key-value pairs. An empty value makes a key-only tag.
    - example: `{"env":"prod","vc":""}`

### 403

The authenticated principal does not have access to the requested account, or cannot edit applications.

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

- `errors` (`setResourceLibraryApplicationTags.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`setResourceLibraryApplicationTags.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`setResourceLibraryApplicationTags.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`setResourceLibraryApplicationTags.response.403.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 404

The application is not available to the account.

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

- `errors` (`setResourceLibraryApplicationTags.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`setResourceLibraryApplicationTags.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`setResourceLibraryApplicationTags.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`setResourceLibraryApplicationTags.response.404.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 422

The account has reached its limit of tagged resources.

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

- `errors` (`setResourceLibraryApplicationTags.response.422.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`setResourceLibraryApplicationTags.response.422.messages`; array of object, required)
  - example: `[]`
- `result` (`setResourceLibraryApplicationTags.response.422.result`; object, required, nullable)
  - one of `null`
- `success` (`setResourceLibraryApplicationTags.response.422.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 502

The tag service was unavailable or did not confirm the write. The tags may or may not have changed: if the service applied the write but its answer was lost, the new tags are in place. Sending the request again replaces the full tag set, so it is safe, but it also replaces any change made in between.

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

- `errors` (`setResourceLibraryApplicationTags.response.502.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`setResourceLibraryApplicationTags.response.502.messages`; array of object, required)
  - example: `[]`
- `result` (`setResourceLibraryApplicationTags.response.502.result`; object, required, nullable)
  - one of `null`
- `success` (`setResourceLibraryApplicationTags.response.502.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Set application tags response failure, such as an invalid key or value, or more tags than an application can hold.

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

- `errors` (`setResourceLibraryApplicationTags.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`setResourceLibraryApplicationTags.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`setResourceLibraryApplicationTags.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`setResourceLibraryApplicationTags.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/applications/tags/methods/update/index.md
