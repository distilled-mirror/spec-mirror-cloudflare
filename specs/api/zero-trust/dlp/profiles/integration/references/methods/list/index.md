---
title: "List integration profile references"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List integration profile references

Path: API Reference › Zero Trust › DLP › Profiles › Integration › References

`GET /accounts/{account_id}/dlp/profiles/integration/{profile_id}/references`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/profiles/integration/{profile_id}/references`

Lists the profiles and data classes that reference the entries of a DLP integration profile,
shows how each data class would change if the profile is deleted with `recursive=1`, and
reports whether the integration that manages the profile still exists.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-profiles-list-integration-profile-references.path.account_id`; string, required)
- `profile_id` (`dlp-profiles-list-integration-profile-references.path.profile_id`; string, required)
  - format: `uuid`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/profiles/integration/$PROFILE_ID/references \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List integration profile references response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "data_classes": [
      {
        "current_expression": "string",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string",
        "resulting_expression": "string"
      }
    ],
    "entries": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string",
        "referenced_by_data_classes": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string"
          }
        ],
        "referenced_by_profiles": [
          {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "name": "string"
          }
        ]
      }
    ],
    "integration_exists": true
  }
}
```

- `errors` (`dlp-profiles-list-integration-profile-references.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-list-integration-profile-references.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-list-integration-profile-references.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-profiles-list-integration-profile-references.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-profiles-list-integration-profile-references.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-profiles-list-integration-profile-references.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-profiles-list-integration-profile-references.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-list-integration-profile-references.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-list-integration-profile-references.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-profiles-list-integration-profile-references.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-profiles-list-integration-profile-references.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-profiles-list-integration-profile-references.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-profiles-list-integration-profile-references.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-profiles-list-integration-profile-references.response.200.result`; object, optional) — The profiles and data classes that reference the entries of an integration profile, and how they will change if the profile is deleted with `recursive=1`.
  - `data_classes` (`dlp-profiles-list-integration-profile-references.response.200.result.data_classes`; array of object, required) — Data classes that reference entries owned by this profile, sorted by ID.
    - `current_expression` (`dlp-profiles-list-integration-profile-references.response.200.result.data_classes.current_expression`; string, required) — The expression of the data class before the profile is deleted.
    - `id` (`dlp-profiles-list-integration-profile-references.response.200.result.data_classes.id`; string, required) — The ID of the data class.
      - format: `uuid`
    - `name` (`dlp-profiles-list-integration-profile-references.response.200.result.data_classes.name`; string, required) — The name of the data class.
    - `resulting_expression` (`dlp-profiles-list-integration-profile-references.response.200.result.data_classes.resulting_expression`; string, required, nullable) — The expression with every condition on this profile's entries removed, or `null` if no condition would remain. The profile cannot be deleted until data classes with a `null` value are updated or deleted.
  - `entries` (`dlp-profiles-list-integration-profile-references.response.200.result.entries`; array of object, required) — Entries owned by this profile, sorted by ID.
    - `id` (`dlp-profiles-list-integration-profile-references.response.200.result.entries.id`; string, required) — The ID of the entry.
      - format: `uuid`
    - `name` (`dlp-profiles-list-integration-profile-references.response.200.result.entries.name`; string, required) — The name of the entry.
    - `referenced_by_data_classes` (`dlp-profiles-list-integration-profile-references.response.200.result.entries.referenced_by_data_classes`; array of object, required) — Data classes that reference this entry, sorted by ID.
      - `id` (`dlp-profiles-list-integration-profile-references.response.200.result.entries.referenced_by_data_classes.id`; string, required) — The ID of the data class.
        - format: `uuid`
      - `name` (`dlp-profiles-list-integration-profile-references.response.200.result.entries.referenced_by_data_classes.name`; string, required) — The name of the data class.
    - `referenced_by_profiles` (`dlp-profiles-list-integration-profile-references.response.200.result.entries.referenced_by_profiles`; array of object, required) — Other profiles that share this entry, sorted by ID.
      - `id` (`dlp-profiles-list-integration-profile-references.response.200.result.entries.referenced_by_profiles.id`; string, required)
        - format: `uuid`
      - `name` (`dlp-profiles-list-integration-profile-references.response.200.result.entries.referenced_by_profiles.name`; string, required)
  - `integration_exists` (`dlp-profiles-list-integration-profile-references.response.200.result.integration_exists`; boolean, required) — Whether the integration that manages this profile still exists in CASB. The profile cannot be deleted while this is `true`.

### 4XX

List integration profile references failure response.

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

- `errors` (`dlp-profiles-list-integration-profile-references.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-profiles-list-integration-profile-references.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-profiles-list-integration-profile-references.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-profiles-list-integration-profile-references.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/profiles/integration/references/methods/list/index.md
