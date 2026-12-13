---
title: "Batch URL ignore pattern operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch URL ignore pattern operations

Path: API Reference › Email Security › URL Ignore Patterns

`POST /accounts/{account_id}/email-security/settings/url_ignore_patterns/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/url_ignore_patterns/batch`

Executes multiple operations atomically. All four operation arrays
(deletes, patches, puts, posts) are required and executed in order.
Send empty arrays for unused operations.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_batch_url_ignore_patterns.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `deletes` (`email_security_batch_url_ignore_patterns.deletes`; array of object, required) — IDs of the URL ignore patterns to delete.
  - `id` (`email_security_batch_url_ignore_patterns.deletes.id`; string, required) — URL ignore pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `patches` (`email_security_batch_url_ignore_patterns.patches`; array of unknown, required) — Partial updates to apply — each entry carries the pattern's ID and only the fields to change.
  - `id` (`email_security_batch_url_ignore_patterns.patches.id`; string, required) — URL ignore pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `comments` (`email_security_batch_url_ignore_patterns.patches.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
    - maxLength: `1024` · example: `"Trusted internal redirect service"`
  - `pattern` (`email_security_batch_url_ignore_patterns.patches.pattern`; string, optional) — Regular expression identifying URLs to exempt from rewriting.
    - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
- `posts` (`email_security_batch_url_ignore_patterns.posts`; array of object, required) — URL ignore patterns to create.
  - `pattern` (`email_security_batch_url_ignore_patterns.posts.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
    - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
  - `comments` (`email_security_batch_url_ignore_patterns.posts.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
    - maxLength: `1024` · example: `"Trusted internal redirect service"`
- `puts` (`email_security_batch_url_ignore_patterns.puts`; array of unknown, required) — Full replacements to apply — each entry carries the pattern's ID and every field of its new value.
  - `pattern` (`email_security_batch_url_ignore_patterns.puts.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
    - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
  - `id` (`email_security_batch_url_ignore_patterns.puts.id`; string, required) — URL ignore pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `comments` (`email_security_batch_url_ignore_patterns.puts.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
    - maxLength: `1024` · example: `"Trusted internal redirect service"`

## Example request

```json
{
  "deletes": [
    {
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "patches": [
    {
      "comments": "Trusted internal redirect service",
      "pattern": "https://example\\.com/.*",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "posts": [
    {
      "comments": "Trusted internal redirect service",
      "pattern": "https://example\\.com/.*"
    }
  ],
  "puts": [
    {
      "comments": "Trusted internal redirect service",
      "pattern": "https://example\\.com/.*",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security url-ignore-patterns bulk-apply \
    --deletes <deletes> \
    --patches <patches> \
    --posts <posts> \
    --puts <puts>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/url_ignore_patterns/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"deletes":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"patches":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"posts":[{"pattern":"https://example\\.com/.*"}],"puts":[{"pattern":"https://example\\.com/.*","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}]}'
```

## Responses

### 200

Batch operation results.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "deletes": [
      {
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      }
    ],
    "patches": [
      {
        "comments": "Trusted internal redirect service",
        "created_at": "2019-08-24T14:15:22Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "last_modified": "2019-08-24T14:15:22Z",
        "modified_at": "2019-08-24T14:15:22Z",
        "pattern": "https://example\\.com/.*"
      }
    ],
    "posts": [
      {
        "comments": "Trusted internal redirect service",
        "created_at": "2019-08-24T14:15:22Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "last_modified": "2019-08-24T14:15:22Z",
        "modified_at": "2019-08-24T14:15:22Z",
        "pattern": "https://example\\.com/.*"
      }
    ],
    "puts": [
      {
        "comments": "Trusted internal redirect service",
        "created_at": "2019-08-24T14:15:22Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "last_modified": "2019-08-24T14:15:22Z",
        "modified_at": "2019-08-24T14:15:22Z",
        "pattern": "https://example\\.com/.*"
      }
    ]
  }
}
```

- `errors` (`email_security_batch_url_ignore_patterns.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_url_ignore_patterns.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_url_ignore_patterns.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_batch_url_ignore_patterns.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_batch_url_ignore_patterns.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_batch_url_ignore_patterns.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_batch_url_ignore_patterns.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_url_ignore_patterns.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_url_ignore_patterns.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_batch_url_ignore_patterns.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_batch_url_ignore_patterns.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_batch_url_ignore_patterns.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_batch_url_ignore_patterns.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_batch_url_ignore_patterns.response.200.result`; object, required)
  - `deletes` (`email_security_batch_url_ignore_patterns.response.200.result.deletes`; array of object, required)
    - `id` (`email_security_batch_url_ignore_patterns.response.200.result.deletes.id`; string, required) — URL ignore pattern identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `patches` (`email_security_batch_url_ignore_patterns.response.200.result.patches`; array of object, required)
    - `created_at` (`email_security_batch_url_ignore_patterns.response.200.result.patches.created_at`; string, required)
      - format: `date-time`
    - `id` (`email_security_batch_url_ignore_patterns.response.200.result.patches.id`; string, required) — URL ignore pattern identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `pattern` (`email_security_batch_url_ignore_patterns.response.200.result.patches.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
      - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
    - `comments` (`email_security_batch_url_ignore_patterns.response.200.result.patches.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
      - maxLength: `1024` · example: `"Trusted internal redirect service"`
    - `last_modified` (`email_security_batch_url_ignore_patterns.response.200.result.patches.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time`
    - `modified_at` (`email_security_batch_url_ignore_patterns.response.200.result.patches.modified_at`; string, optional)
      - format: `date-time`
  - `posts` (`email_security_batch_url_ignore_patterns.response.200.result.posts`; array of object, required)
    - `created_at` (`email_security_batch_url_ignore_patterns.response.200.result.posts.created_at`; string, required)
      - format: `date-time`
    - `id` (`email_security_batch_url_ignore_patterns.response.200.result.posts.id`; string, required) — URL ignore pattern identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `pattern` (`email_security_batch_url_ignore_patterns.response.200.result.posts.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
      - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
    - `comments` (`email_security_batch_url_ignore_patterns.response.200.result.posts.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
      - maxLength: `1024` · example: `"Trusted internal redirect service"`
    - `last_modified` (`email_security_batch_url_ignore_patterns.response.200.result.posts.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time`
    - `modified_at` (`email_security_batch_url_ignore_patterns.response.200.result.posts.modified_at`; string, optional)
      - format: `date-time`
  - `puts` (`email_security_batch_url_ignore_patterns.response.200.result.puts`; array of object, required)
    - `created_at` (`email_security_batch_url_ignore_patterns.response.200.result.puts.created_at`; string, required)
      - format: `date-time`
    - `id` (`email_security_batch_url_ignore_patterns.response.200.result.puts.id`; string, required) — URL ignore pattern identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `pattern` (`email_security_batch_url_ignore_patterns.response.200.result.puts.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
      - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
    - `comments` (`email_security_batch_url_ignore_patterns.response.200.result.puts.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
      - maxLength: `1024` · example: `"Trusted internal redirect service"`
    - `last_modified` (`email_security_batch_url_ignore_patterns.response.200.result.puts.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time`
    - `modified_at` (`email_security_batch_url_ignore_patterns.response.200.result.puts.modified_at`; string, optional)
      - format: `date-time`

### 4XX

Client error.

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

- `errors` (`email_security_batch_url_ignore_patterns.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_batch_url_ignore_patterns.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_batch_url_ignore_patterns.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_batch_url_ignore_patterns.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/url-ignore-patterns/methods/bulk-apply/index.md
