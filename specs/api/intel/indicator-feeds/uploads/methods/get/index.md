---
title: "Get indicator feed upload status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get indicator feed upload status

Path: API Reference › Intel › Indicator Feeds › Uploads

`GET /accounts/{account_id}/intel/indicator-feeds/{feed_id}/uploads/{upload_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/indicator-feeds/{feed_id}/uploads/{upload_id}`

Polls an asynchronously accepted upload. Continue polling after the
recommended `poll_after_seconds` delay until status is `Unified` or
`Error`. `Unified` is returned only after the durable loader finishes.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`custom-indicator-feeds-get-upload-status.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `feed_id` (`custom-indicator-feeds-get-upload-status.path.feed_id`; integer, required) — Indicator feed ID
  - example: `12`
- `upload_id` (`custom-indicator-feeds-get-upload-status.path.upload_id`; integer, required)
  - format: `int64`

## Code samples

### cf CLI

```cf
cf intel indicator-feeds uploads get <upload-id> \
    --feed-id <feed-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/indicator-feeds/$FEED_ID/uploads/$UPLOAD_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Current upload status

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "attempts": 0,
    "created_at": "2019-08-24T14:15:22Z",
    "error": "string",
    "feed_id": 12,
    "filename": "string",
    "poll_after_seconds": 30,
    "stage": "queued",
    "status": "Unifying (attempt 2/3)",
    "updated_at": "2019-08-24T14:15:22Z",
    "upload_id": 0
  }
}
```

- `errors` (`custom-indicator-feeds-get-upload-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-get-upload-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-get-upload-status.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-get-upload-status.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-get-upload-status.response.200.errors.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-get-upload-status.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-indicator-feeds-get-upload-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-indicator-feeds-get-upload-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-indicator-feeds-get-upload-status.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-indicator-feeds-get-upload-status.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-indicator-feeds-get-upload-status.response.200.messages.source`; object, optional)
    - `pointer` (`custom-indicator-feeds-get-upload-status.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-indicator-feeds-get-upload-status.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-indicator-feeds-get-upload-status.response.200.result`; object, optional)
  - `attempts` (`custom-indicator-feeds-get-upload-status.response.200.result.attempts`; integer, required)
    - minimum: `0`
  - `feed_id` (`custom-indicator-feeds-get-upload-status.response.200.result.feed_id`; integer, required) — Indicator feed ID
    - example: `12`
  - `filename` (`custom-indicator-feeds-get-upload-status.response.200.result.filename`; string, required)
  - `poll_after_seconds` (`custom-indicator-feeds-get-upload-status.response.200.result.poll_after_seconds`; integer, required) — Recommended delay before the next poll; 0 means terminal.
    - maximum: `30` · minimum: `0`
  - `status` (`custom-indicator-feeds-get-upload-status.response.200.result.status`; string, required) — `Unifying` while work is queued or active, optionally with attempt progress; `Unified` or `Error` when terminal.
    - example: `"Unifying (attempt 2/3)"`
  - `upload_id` (`custom-indicator-feeds-get-upload-status.response.200.result.upload_id`; integer, required)
    - format: `int64`
  - `created_at` (`custom-indicator-feeds-get-upload-status.response.200.result.created_at`; string, optional)
    - format: `date-time`
  - `error` (`custom-indicator-feeds-get-upload-status.response.200.result.error`; string, optional) — Sanitized terminal error; omitted for non-error states.
  - `stage` (`custom-indicator-feeds-get-upload-status.response.200.result.stage`; string, optional) — Sanitized durable loader stage, when available.
    - one of `"queued"`, `"loading"`, `"provisioning"`, `"retrying"`, `"complete"`, `"error"`
  - `updated_at` (`custom-indicator-feeds-get-upload-status.response.200.result.updated_at`; string, optional)
    - format: `date-time`

### 4XX

Upload status lookup failure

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

- `errors` (`custom-indicator-feeds-get-upload-status.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-indicator-feeds-get-upload-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-indicator-feeds-get-upload-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-indicator-feeds-get-upload-status.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/indicator-feeds/uploads/methods/get/index.md
