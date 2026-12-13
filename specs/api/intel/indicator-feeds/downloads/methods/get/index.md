---
title: "Download indicator feed data"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download indicator feed data

Path: API Reference › Intel › Indicator Feeds › Downloads

`GET /accounts/{account_id}/intel/indicator-feeds/{feed_id}/download`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/indicator-feeds/{feed_id}/download`

Downloads the content of a custom threat indicator feed.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`custom-indicator-feeds-download-indicator-feed-data.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `feed_id` (`custom-indicator-feeds-download-indicator-feed-data.path.feed_id`; integer, required) — Indicator feed ID
  - example: `12`

## Code samples

### cf CLI

```cf
cf intel indicator-feeds downloads get <feed-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/indicator-feeds/$FEED_ID/download \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get indicator feed metadata

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "file_id": 1,
    "filename": "snapshot_file.unified",
    "poll_url": "/intel/indicator-feeds/12/uploads/12345",
    "status": "Unifying",
    "upload_id": 12345
  }
}
```

- `errors` (`custom-indicator-feeds-download-indicator-feed-data.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-download-indicator-feed-data.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-download-indicator-feed-data.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-download-indicator-feed-data.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-download-indicator-feed-data.response.200.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-download-indicator-feed-data.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-download-indicator-feed-data.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-download-indicator-feed-data.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-download-indicator-feed-data.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-download-indicator-feed-data.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-download-indicator-feed-data.response.200.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-download-indicator-feed-data.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-download-indicator-feed-data.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-download-indicator-feed-data.response.200.result`; object, optional)
  - `file_id` (`custom-indicator-feeds-download-indicator-feed-data.response.200.result.file_id`; integer, optional) — Feed id
    - example: `1`
  - `filename` (`custom-indicator-feeds-download-indicator-feed-data.response.200.result.filename`; string, optional) — Name of the file unified in our system
    - example: `"snapshot_file.unified"`
  - `poll_url` (`custom-indicator-feeds-download-indicator-feed-data.response.200.result.poll_url`; string, optional) — Account-relative polling path. Prepend `/accounts/{account_id}` using the same account identifier and API host as the upload request. The path omits the account segment because the service does not have your account identifier in this context.
    - example: `"/intel/indicator-feeds/12/uploads/12345"`
  - `status` (`custom-indicator-feeds-download-indicator-feed-data.response.200.result.status`; string, optional) — Current status of the upload at the moment the request returned. This is NOT a terminal state: the file is unified inline, but the durable loader has only accepted it, so the upload is still `Unifying`. Poll `poll_url` until the status reaches a terminal value (`Unified` or `Error`).
    - example: `"Unifying"`
  - `upload_id` (`custom-indicator-feeds-download-indicator-feed-data.response.200.result.upload_id`; integer, optional) — Identifier of the upload row, for polling this upload to a terminal state via `poll_url`.
    - format: `int64` · example: `12345`

### 4XX

Get indicator feeds response failure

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

- `errors` (`custom-indicator-feeds-download-indicator-feed-data.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-download-indicator-feed-data.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-download-indicator-feed-data.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-download-indicator-feed-data.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/indicator-feeds/downloads/methods/get/index.md
