---
title: "Search scanned images"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search scanned images

Path: API Reference › Brand Protection

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/logo/search`

Submit an image and find the n closest matches from the scanned images index without creating any match records. Returns similarity scores and metadata for each match.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_SearchLogoSimilarity.path.account_id`; string, required)
  - minLength: `1`

## Query parameters

- `showHistoric` (`post_SearchLogoSimilarity.query.showHistoric`; string, optional) — Include scanned images without domain metadata (historic data). Default: false (only show images with domain)
  - default: `"false"`
- `download` (`post_SearchLogoSimilarity.query.download`; string, optional) — If true, include base64-encoded image data in the response

## Request body

- `image_data` (`post_SearchLogoSimilarity.image_data`; string, required) — Base64 encoded image data. Can include data URI prefix (e.g., 'data:image/png;base64,...') or just the base64 string.
  - minLength: `1`
- `score_threshold` (`post_SearchLogoSimilarity.score_threshold`; number, optional) — Minimum similarity score threshold for matches (0-1, default: 0)
  - maximum: `1` · minimum: `0` · default: `0`
- `top_k` (`post_SearchLogoSimilarity.top_k`; integer, optional) — Number of closest matches to return. Defaults to 10. Accepts 1 to 100, but values above 50 are treated as 50.
  - maximum: `100` · minimum: `1` · default: `10`

## Example request

```json
{
  "image_data": "string",
  "score_threshold": 0,
  "top_k": 10
}
```

## Code samples

### cf CLI

```cf
cf brand-protection submit \
    --image-data <image-data>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/logo/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"image_data":"<image_data>"}'
```

## Responses

### 200

Scanned images search completed successfully

#### Example

```json
{
  "matches": [
    {
      "account_id": "string",
      "content_type": "string",
      "domain": "string",
      "image_data": "string",
      "query_id": 0,
      "r2_path": "string",
      "similarity_score": 0,
      "similarity_threshold": 0,
      "tag": "string",
      "timestamp": 0,
      "url_scan_id": "string",
      "vector_id": "string"
    }
  ]
}
```

- `matches` (`post_SearchLogoSimilarity.response.200.matches`; array of object, required)
  - `similarity_score` (`post_SearchLogoSimilarity.response.200.matches.similarity_score`; number, required)
  - `account_id` (`post_SearchLogoSimilarity.response.200.matches.account_id`; string, optional)
  - `content_type` (`post_SearchLogoSimilarity.response.200.matches.content_type`; string, optional) — MIME type of the image (only present when download=true)
  - `domain` (`post_SearchLogoSimilarity.response.200.matches.domain`; string, optional)
  - `image_data` (`post_SearchLogoSimilarity.response.200.matches.image_data`; string, optional) — Base64-encoded image data (only present when download=true)
  - `query_id` (`post_SearchLogoSimilarity.response.200.matches.query_id`; integer, optional)
  - `r2_path` (`post_SearchLogoSimilarity.response.200.matches.r2_path`; string, optional)
  - `similarity_threshold` (`post_SearchLogoSimilarity.response.200.matches.similarity_threshold`; number, optional)
  - `tag` (`post_SearchLogoSimilarity.response.200.matches.tag`; string, optional)
  - `timestamp` (`post_SearchLogoSimilarity.response.200.matches.timestamp`; number, optional)
  - `url_scan_id` (`post_SearchLogoSimilarity.response.200.matches.url_scan_id`; string, optional)
  - `vector_id` (`post_SearchLogoSimilarity.response.200.matches.vector_id`; string, optional)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/methods/submit/index.md
