---
title: "Delete additional audio tracks on a video"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete additional audio tracks on a video

Path: API Reference › Stream › Videos › Audio Tracks

`DELETE /accounts/{account_id}/media/{identifier}/audio/{audio_identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/{identifier}/audio/{audio_identifier}`

Deletes additional audio tracks on a video. Deleting a default audio track is not allowed. You must assign another audio track as default prior to deletion.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete-audio-tracks-media-alias.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `identifier` (`delete-audio-tracks-media-alias.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `audio_identifier` (`delete-audio-tracks-media-alias.path.audio_identifier`; string, required) — The unique identifier for an additional audio track.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/$IDENTIFIER/audio/$AUDIO_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Deletes additional audio tracks on a video.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "ok"
}
```

- `errors` (`delete-audio-tracks-media-alias.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-audio-tracks-media-alias.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-audio-tracks-media-alias.response.200.errors.message`; string, required)
  - `documentation_url` (`delete-audio-tracks-media-alias.response.200.errors.documentation_url`; string, optional)
  - `source` (`delete-audio-tracks-media-alias.response.200.errors.source`; object, optional)
    - `pointer` (`delete-audio-tracks-media-alias.response.200.errors.source.pointer`; string, optional)
- `messages` (`delete-audio-tracks-media-alias.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-audio-tracks-media-alias.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-audio-tracks-media-alias.response.200.messages.message`; string, required)
  - `documentation_url` (`delete-audio-tracks-media-alias.response.200.messages.documentation_url`; string, optional)
  - `source` (`delete-audio-tracks-media-alias.response.200.messages.source`; object, optional)
    - `pointer` (`delete-audio-tracks-media-alias.response.200.messages.source.pointer`; string, optional)
- `success` (`delete-audio-tracks-media-alias.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`delete-audio-tracks-media-alias.response.200.result`; string, optional)
  - example: `"ok"`

### 4XX

Deletes additional audio tracks on a video response failure.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "ok"
}
```

- `errors` (`delete-audio-tracks-media-alias.response.4XX.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-audio-tracks-media-alias.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-audio-tracks-media-alias.response.4XX.errors.message`; string, required)
  - `documentation_url` (`delete-audio-tracks-media-alias.response.4XX.errors.documentation_url`; string, optional)
  - `source` (`delete-audio-tracks-media-alias.response.4XX.errors.source`; object, optional)
    - `pointer` (`delete-audio-tracks-media-alias.response.4XX.errors.source.pointer`; string, optional)
- `messages` (`delete-audio-tracks-media-alias.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-audio-tracks-media-alias.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-audio-tracks-media-alias.response.4XX.messages.message`; string, required)
  - `documentation_url` (`delete-audio-tracks-media-alias.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`delete-audio-tracks-media-alias.response.4XX.messages.source`; object, optional)
    - `pointer` (`delete-audio-tracks-media-alias.response.4XX.messages.source.pointer`; string, optional)
- `success` (`delete-audio-tracks-media-alias.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`delete-audio-tracks-media-alias.response.4XX.result`; string, optional)
  - example: `"ok"`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/audio-tracks/methods/delete-media-alias/index.md
