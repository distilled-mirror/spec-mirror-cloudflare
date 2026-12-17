---
title: "Create download"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create download

Path: API Reference › Stream › Videos › Downloads

`POST /accounts/{account_id}/media/{identifier}/downloads/{download_type}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/{identifier}/downloads/{download_type}`

Creates a download for a video of specified type. For backwards-compatibility, POST requests to /downloads will enable the default download.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`stream-downloads-create-type-specific-downloads-media-alias.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`stream-downloads-create-type-specific-downloads-media-alias.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `download_type` (`stream-downloads-create-type-specific-downloads-media-alias.path.download_type`; string, required) — The type of downloads available are: `default`, `audio`.
  - one of `"default"`, `"audio"` · default: `"default"` · example: `"audio"`

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/$IDENTIFIER/downloads/$DOWNLOAD_TYPE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Create download of specified type response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "audio": {
      "percentComplete": 100,
      "status": "ready",
      "url": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/downloads/default.mp4"
    },
    "default": {
      "percentComplete": 100,
      "status": "ready",
      "url": "https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/downloads/default.mp4"
    }
  }
}
```

- `errors` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.errors.source`; object, optional)
    - `pointer` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.messages.source`; object, optional)
    - `pointer` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result`; object, optional) — An object with download type keys. Each key is optional and only present if that download type has been created.
  - `audio` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result.audio`; object, optional) — The audio-only download. Only present if this download type has been created.
    - `percentComplete` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result.audio.percentComplete`; number, required) — Indicates the progress as a percentage between 0 and 100.
      - maximum: `100` · minimum: `0`
    - `status` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result.audio.status`; string, required) — The status of a generated download.
      - one of `"ready"`, `"inprogress"`, `"error"`
    - `url` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result.audio.url`; string, optional) — The URL to access the generated download.
      - format: `uri` · example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/downloads/default.mp4"`
  - `default` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result.default`; object, optional) — The default video download. Only present if this download type has been created.
    - `percentComplete` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result.default.percentComplete`; number, required) — Indicates the progress as a percentage between 0 and 100.
      - maximum: `100` · minimum: `0`
    - `status` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result.default.status`; string, required) — The status of a generated download.
      - one of `"ready"`, `"inprogress"`, `"error"`
    - `url` (`stream-downloads-create-type-specific-downloads-media-alias.response.200.result.default.url`; string, optional) — The URL to access the generated download.
      - format: `uri` · example: `"https://customer-m033z5x00ks6nunl.cloudflarestream.com/ea95132c15732412d22c1476fa83f27a/downloads/default.mp4"`

### 4XX

Create downloads of specified type response failure.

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

- `errors` (`stream-downloads-create-type-specific-downloads-media-alias.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-downloads-create-type-specific-downloads-media-alias.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-downloads-create-type-specific-downloads-media-alias.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-downloads-create-type-specific-downloads-media-alias.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/downloads/methods/create-media-alias/index.md
