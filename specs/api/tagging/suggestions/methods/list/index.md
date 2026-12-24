---
title: "Get tag suggestions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get tag suggestions

Path: API Reference › Tags › Suggestions

`GET /accounts/{account_id}/tags/suggestions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tags/suggestions`

Returns account-wide autocomplete suggestions from committed tags: distinct
tag keys (kind=key), or the distinct values of one exact, case-sensitive
original tag key (kind=value&key=...). The query must contain at least two
Unicode code points. Matching uses versioned Unicode simple folding without
normalization; %, _, backslash and punctuation are literal characters, not
operators. Results preserve full original strings and are ordered by match
quality (exact, word-start, then other substring) with original-byte ties.

The suggestions are backed by the asynchronously maintained tag catalogue
and are eventually consistent with committed tags; no cross-page snapshot
is promised.

Accepted token permissions (at least one required): `Tag Write`, `Tag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`tags-suggestions.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `kind` (`tags-suggestions.query.kind`; string, required) — Selects key suggestions, or value suggestions scoped to the exact selected key.
  - one of `"key"`, `"value"`
- `q` (`tags-suggestions.query.q`; string, required) — The query text to match. At least two Unicode code points, counted as decoded code points. Case variants of matched text are preserved and returned in full.
  - minLength: `2`
- `key` (`tags-suggestions.query.key`; string, optional) — Required for kind=value: the exact, case-sensitive original tag key whose values are suggested. Send key= to select the historic empty tag key. Must not be supplied for kind=key.
- `per_page` (`tags-suggestions.query.per_page`; integer, optional) — Number of suggestions per page. The page size is bound to the traversal cursor.
  - maximum: `100` · minimum: `1` · default: `20`
- `cursor` (`tags-suggestions.query.cursor`; string, optional) — The result_info.cursor from the previous page. Send it with the same kind, key, q and per_page.
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf tags suggestions list \
    --kind <kind> \
    --query <query>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tags/suggestions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "kind=$KIND" \
    --url-query "q=$Q"
```

## Responses

### 200

Tag suggestions response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "text": "string",
      "type": "key"
    }
  ],
  "result_info": {
    "count": 20,
    "cursor": "string",
    "per_page": 20
  }
}
```

- `errors` (`tags-suggestions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tags-suggestions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tags-suggestions.response.200.errors.message`; string, required)
  - `documentation_url` (`tags-suggestions.response.200.errors.documentation_url`; string, optional)
  - `source` (`tags-suggestions.response.200.errors.source`; object, optional)
    - `pointer` (`tags-suggestions.response.200.errors.source.pointer`; string, optional)
- `messages` (`tags-suggestions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tags-suggestions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tags-suggestions.response.200.messages.message`; string, required)
  - `documentation_url` (`tags-suggestions.response.200.messages.documentation_url`; string, optional)
  - `source` (`tags-suggestions.response.200.messages.source`; object, optional)
    - `pointer` (`tags-suggestions.response.200.messages.source.pointer`; string, optional)
- `success` (`tags-suggestions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`tags-suggestions.response.200.result`; array of object, optional) — Distinct suggestions in match-quality order.
  - `text` (`tags-suggestions.response.200.result.text`; string, required) — The full original tag key or value string.
  - `type` (`tags-suggestions.response.200.result.type`; string, required) — Whether text is a tag key, or a value of the selected key.
    - one of `"key"`, `"value"`
- `result_info` (`tags-suggestions.response.200.result_info`; object, optional)
  - `count` (`tags-suggestions.response.200.result_info.count`; integer, required) — Indicates the number of suggestions returned in the current page.
    - example: `20`
  - `per_page` (`tags-suggestions.response.200.result_info.per_page`; integer, required) — The page size bound to this traversal.
    - example: `20`
  - `cursor` (`tags-suggestions.response.200.result_info.cursor`; string, optional) — Present only when a following page exists; include it, with the same kind, key, q and per_page, to continue traversal. Absent on the last page. Cursors expire or become invalid on an incompatible request or serving generation, or a missing anchor; a rejected cursor must restart from the first page.

### 4XX

Tag suggestions response failure.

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

- `errors` (`tags-suggestions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-suggestions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-suggestions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-suggestions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Tag suggestions response failure. Retry after the delay in the
Retry-After header, restarting from the first page. No partial
results or cursor are returned.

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

- `errors` (`tags-suggestions.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-suggestions.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-suggestions.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-suggestions.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tagging/suggestions/methods/list/index.md
