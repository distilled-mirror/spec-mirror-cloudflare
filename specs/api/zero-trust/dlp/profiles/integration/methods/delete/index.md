---
title: "Delete integration profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete integration profile

Path: API Reference › Zero Trust › DLP › Profiles › Integration

`DELETE /accounts/{account_id}/dlp/profiles/integration/{profile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/profiles/integration/{profile_id}`

Deletes a DLP integration profile whose integration no longer exists. If the profile owns
entries, `recursive=1` is required. This also deletes the entries and removes all references to
them, as listed by the references endpoint.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-profiles-delete-integration-profile.path.account_id`; string, required)
- `profile_id` (`dlp-profiles-delete-integration-profile.path.profile_id`; string, required)
  - format: `uuid`

## Query parameters

- `recursive` (`dlp-profiles-delete-integration-profile.query.recursive`; integer, optional) — Set to `1` to also delete the entries owned by the profile and remove all references to them, as listed by the references endpoint. Required if the profile owns any entries. Defaults to `0`.
  - format: `int32` · maximum: `1` · minimum: `0`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/profiles/integration/$PROFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete integration profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`dlp-profiles-delete-integration-profile.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-delete-integration-profile.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-delete-integration-profile.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-profiles-delete-integration-profile.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-profiles-delete-integration-profile.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-profiles-delete-integration-profile.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-profiles-delete-integration-profile.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-delete-integration-profile.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-delete-integration-profile.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-profiles-delete-integration-profile.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-profiles-delete-integration-profile.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-profiles-delete-integration-profile.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-profiles-delete-integration-profile.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-profiles-delete-integration-profile.response.200.result`; object, optional, nullable)

### 4XX

Delete integration profile failure response.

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

- `errors` (`dlp-profiles-delete-integration-profile.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-profiles-delete-integration-profile.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-profiles-delete-integration-profile.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-profiles-delete-integration-profile.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/profiles/integration/methods/delete/index.md
