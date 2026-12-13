---
title: "List client versions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List client versions

Path: API Reference › Zero Trust › Devices › Client Versions

`GET /accounts/{account_id}/devices/client-versions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/client-versions`

Lists available WARP client versions for a specific target environment and release track. This endpoint is in Beta.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-client-versions.path.account_id`; string, required)

## Query parameters

- `target_environment` (`list-client-versions.query.target_environment`; string, required) — The target environment for the client version (e.g., windows, macos).
- `release_track` (`list-client-versions.query.release_track`; string, required) — The release track (ga for General Availability, beta for Beta releases).
  - one of `"ga"`, `"beta"`
- `page` (`list-client-versions.query.page`; integer, optional) — The page number to return.
  - minimum: `1` · default: `1`
- `per_page` (`list-client-versions.query.per_page`; integer, optional) — The maximum number of versions to return per page.
  - maximum: `100` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf zero-trust devices client-versions list \
    --target-environment <target-environment> \
    --release-track <release-track>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/client-versions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "target_environment=$TARGET_ENVIRONMENT" \
    --url-query "release_track=$RELEASE_TRACK"
```

## Responses

### 200

List client versions response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": [
    {
      "package_size": 123125760,
      "package_url": "https://downloads.cloudflareclient.com/v1/download/windows/version/2024.11.309.0",
      "release_date": "2024-11-18T21:57:58.478Z",
      "release_notes": "This release contains minor fixes and improvements.",
      "version": "2024.11.309.0"
    }
  ],
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 10,
    "total_count": 10,
    "total_pages": 1
  },
  "success": true
}
```

- `errors` (`list-client-versions.response.200.errors`; array of object, required)
  - `code` (`list-client-versions.response.200.errors.code`; integer, required)
  - `message` (`list-client-versions.response.200.errors.message`; string, required)
- `messages` (`list-client-versions.response.200.messages`; array of object, required)
  - `code` (`list-client-versions.response.200.messages.code`; integer, required)
  - `message` (`list-client-versions.response.200.messages.message`; string, required)
- `result` (`list-client-versions.response.200.result`; array of object, required)
  - `release_date` (`list-client-versions.response.200.result.release_date`; string, required) — The release date timestamp.
    - example: `"2024-11-18T21:57:58.478Z"`
  - `version` (`list-client-versions.response.200.result.version`; string, required) — The client version string.
    - example: `"2024.11.309.0"`
  - `package_size` (`list-client-versions.response.200.result.package_size`; integer, optional) — Size of the package in bytes.
    - format: `int64` · example: `123125760`
  - `package_url` (`list-client-versions.response.200.result.package_url`; string, optional) — URL to download the package.
    - example: `"https://downloads.cloudflareclient.com/v1/download/windows/version/2024.11.309.0"`
  - `release_notes` (`list-client-versions.response.200.result.release_notes`; string, optional) — Release notes for this version.
    - example: `"This release contains minor fixes and improvements."`
- `result_info` (`list-client-versions.response.200.result_info`; object, required)
  - example: `{"count":1,"page":1,"per_page":10,"total_count":10,"total_pages":1}`
  - `count` (`list-client-versions.response.200.result_info.count`; integer, required) — Number of records in the response.
  - `page` (`list-client-versions.response.200.result_info.page`; integer, required) — The page size number of the response.
  - `per_page` (`list-client-versions.response.200.result_info.per_page`; integer, required) — The limit for the number of records in the response.
  - `total_count` (`list-client-versions.response.200.result_info.total_count`; integer, required) — Total number of records available.
  - `total_pages` (`list-client-versions.response.200.result_info.total_pages`; integer, optional) — Total number of pages available.
- `success` (`list-client-versions.response.200.success`; boolean, required) — Indicates whether the API call was successful.

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`list-client-versions.response.4XX.errors`; array of object, required)
  - `code` (`list-client-versions.response.4XX.errors.code`; integer, required)
  - `message` (`list-client-versions.response.4XX.errors.message`; string, required)
- `messages` (`list-client-versions.response.4XX.messages`; array of object, required)
  - `code` (`list-client-versions.response.4XX.messages.code`; integer, required)
  - `message` (`list-client-versions.response.4XX.messages.message`; string, required)
- `result` (`list-client-versions.response.4XX.result`; object, required, nullable)
- `success` (`list-client-versions.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/client-versions/methods/list/index.md
