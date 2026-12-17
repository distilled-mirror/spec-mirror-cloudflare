---
title: "List live inputs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List live inputs

Path: API Reference › Stream › Live Inputs

`GET /accounts/{account_id}/media/live_inputs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/live_inputs`

Lists the live inputs created for an account. To get the credentials needed to stream to a specific live input, request a single live input.

Accepted token permissions (at least one required): `Stream Metadata Read`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-live-inputs-list-live-inputs-media-alias.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `include_counts` (`stream-live-inputs-list-live-inputs-media-alias.query.include_counts`; boolean, optional) — Includes the total number of videos associated with the submitted query parameters.
  - default: `false` · example: `true`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/live_inputs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List live inputs response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "liveInputs": [
      {
        "created": "2014-01-02T02:20:00Z",
        "deleteRecordingAfterDays": 45,
        "enabled": true,
        "meta": {
          "name": "test stream 1"
        },
        "modified": "2014-01-02T02:20:00Z",
        "uid": "66be4bf738797e01e1fca35a7bdecdcd"
      }
    ],
    "range": 1000,
    "total": 35586
  }
}
```

- `errors` (`stream-live-inputs-list-live-inputs-media-alias.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-live-inputs-list-live-inputs-media-alias.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-live-inputs-list-live-inputs-media-alias.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-live-inputs-list-live-inputs-media-alias.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-live-inputs-list-live-inputs-media-alias.response.200.errors.source`; object, optional)
    - `pointer` (`stream-live-inputs-list-live-inputs-media-alias.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-live-inputs-list-live-inputs-media-alias.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-live-inputs-list-live-inputs-media-alias.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-live-inputs-list-live-inputs-media-alias.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-live-inputs-list-live-inputs-media-alias.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-live-inputs-list-live-inputs-media-alias.response.200.messages.source`; object, optional)
    - `pointer` (`stream-live-inputs-list-live-inputs-media-alias.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-live-inputs-list-live-inputs-media-alias.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result`; object, optional)
  - `liveInputs` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.liveInputs`; array of object, optional)
    - `created` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.liveInputs.created`; string, optional) — The date and time the live input was created.
      - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
    - `deleteRecordingAfterDays` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.liveInputs.deleteRecordingAfterDays`; number, optional, nullable) — Indicates the number of days after which the live inputs recordings will be deleted. When a stream completes and the recording is ready, the value is used to calculate a scheduled deletion date for that recording. Omit the field to indicate no change, or include with a `null` value to remove an existing scheduled deletion.
      - minimum: `30` · example: `45`
    - `enabled` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.liveInputs.enabled`; boolean, optional) — Indicates whether the live input is enabled and can accept streams.
      - default: `true` · example: `true`
    - `meta` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.liveInputs.meta`; object, optional) — A user modifiable key-value store used to reference other systems of record for managing live inputs.
      - example: `{"name":"test stream 1"}`
    - `modified` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.liveInputs.modified`; string, optional) — The date and time the live input was last modified.
      - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
    - `uid` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.liveInputs.uid`; string, optional) — A unique identifier for a live input.
      - maxLength: `32` · example: `"66be4bf738797e01e1fca35a7bdecdcd"`
  - `range` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.range`; integer, optional) — The total number of remaining live inputs based on cursor position.
    - example: `1000`
  - `total` (`stream-live-inputs-list-live-inputs-media-alias.response.200.result.total`; integer, optional) — The total number of live inputs that match the provided filters.
    - example: `35586`

### 4XX

List live inputs response failure.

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

- `errors` (`stream-live-inputs-list-live-inputs-media-alias.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-live-inputs-list-live-inputs-media-alias.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-live-inputs-list-live-inputs-media-alias.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-live-inputs-list-live-inputs-media-alias.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/live-inputs/methods/list-media-alias/index.md
