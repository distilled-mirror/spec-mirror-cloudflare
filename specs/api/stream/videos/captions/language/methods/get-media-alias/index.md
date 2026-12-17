---
title: "List captions or subtitles for a provided language"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List captions or subtitles for a provided language

Path: API Reference › Stream › Videos › Captions › Language

`GET /accounts/{account_id}/media/{identifier}/captions/{language}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/{identifier}/captions/{language}`

Lists the captions or subtitles for provided language.

Accepted token permissions (at least one required): `Stream Metadata Read`, `AI Search Index Engine`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `language` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.path.language`; string, required) — The language tag in BCP 47 format.
  - example: `"tr"`
- `identifier` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/$IDENTIFIER/captions/$LANGUAGE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List captions or subtitles response for a provided language.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "generated": true,
    "label": "Türkçe",
    "language": "tr",
    "status": "ready"
  }
}
```

- `errors` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.errors.source`; object, optional)
    - `pointer` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.messages.source`; object, optional)
    - `pointer` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.result`; object, optional)
  - `generated` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.result.generated`; boolean, optional) — Whether the caption was generated via AI.
    - example: `true`
  - `label` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.result.label`; string, optional) — The language label displayed in the native language to users.
    - example: `"Türkçe"`
  - `language` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.result.language`; string, optional) — The language tag in BCP 47 format.
    - example: `"tr"`
  - `status` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.200.result.status`; string, optional) — The status of a generated caption.
    - one of `"ready"`, `"inprogress"`, `"error"`

### 4XX

List captions or subtitles response for a provided language.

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

- `errors` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-subtitles/-captions-get-caption-or-subtitle-for-language-media-alias.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/captions/language/methods/get-media-alias/index.md
