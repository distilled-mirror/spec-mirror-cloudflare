---
title: "Batch trusted domain operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch trusted domain operations

Path: API Reference › Email Security › Trusted Domains

`POST /accounts/{account_id}/email-security/settings/trusted_domains/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/trusted_domains/batch`

Executes multiple trusted domain operations atomically: delete, partially update,
replace, and create trusted domain patterns in a single request. All four operation
arrays (deletes, patches, puts, posts) are required and executed in order.
Send empty arrays for unused operations.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_batch_trusted_domains.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `deletes` (`email_security_batch_trusted_domains.deletes`; array of object, required) — IDs of the trusted domain patterns to delete.
  - `id` (`email_security_batch_trusted_domains.deletes.id`; string, required) — Trusted domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `patches` (`email_security_batch_trusted_domains.patches`; array of unknown, required) — Partial updates to apply — each entry carries the pattern's ID and only the fields to change.
  - `id` (`email_security_batch_trusted_domains.patches.id`; string, required) — Trusted domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `comments` (`email_security_batch_trusted_domains.patches.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trusted partner domain"`
  - `is_recent` (`email_security_batch_trusted_domains.patches.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
    - example: `true`
  - `is_regex` (`email_security_batch_trusted_domains.patches.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
    - example: `false`
  - `is_similarity` (`email_security_batch_trusted_domains.patches.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
    - example: `false`
  - `pattern` (`email_security_batch_trusted_domains.patches.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
    - maxLength: `1024` · minLength: `1` · example: `"example.com"`
- `posts` (`email_security_batch_trusted_domains.posts`; array of unknown, required) — Trusted domain patterns to create.
  - `is_recent` (`email_security_batch_trusted_domains.posts.is_recent`; boolean, required) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
    - example: `true`
  - `is_regex` (`email_security_batch_trusted_domains.posts.is_regex`; boolean, required) — Whether `pattern` is a regular expression instead of a literal domain.
    - example: `false`
  - `is_similarity` (`email_security_batch_trusted_domains.posts.is_similarity`; boolean, required) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
    - example: `false`
  - `pattern` (`email_security_batch_trusted_domains.posts.pattern`; string, required) — The domain pattern to trust, e.g. `example.com`.
    - maxLength: `1024` · minLength: `1` · example: `"example.com"`
  - `comments` (`email_security_batch_trusted_domains.posts.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trusted partner domain"`
- `puts` (`email_security_batch_trusted_domains.puts`; array of unknown, required) — Full replacements to apply — each entry carries the pattern's ID and every field of its new value.
  - `id` (`email_security_batch_trusted_domains.puts.id`; string, required) — Trusted domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_recent` (`email_security_batch_trusted_domains.puts.is_recent`; boolean, required) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
    - example: `true`
  - `is_regex` (`email_security_batch_trusted_domains.puts.is_regex`; boolean, required) — Whether `pattern` is a regular expression instead of a literal domain.
    - example: `false`
  - `is_similarity` (`email_security_batch_trusted_domains.puts.is_similarity`; boolean, required) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
    - example: `false`
  - `pattern` (`email_security_batch_trusted_domains.puts.pattern`; string, required) — The domain pattern to trust, e.g. `example.com`.
    - maxLength: `1024` · minLength: `1` · example: `"example.com"`
  - `comments` (`email_security_batch_trusted_domains.puts.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trusted partner domain"`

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
      "comments": "Trusted partner domain",
      "is_recent": true,
      "is_regex": false,
      "is_similarity": false,
      "pattern": "example.com",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "posts": [
    {
      "comments": "Trusted partner domain",
      "is_recent": true,
      "is_regex": false,
      "is_similarity": false,
      "pattern": "example.com"
    }
  ],
  "puts": [
    {
      "comments": "Trusted partner domain",
      "is_recent": true,
      "is_regex": false,
      "is_similarity": false,
      "pattern": "example.com",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security trusted-domains bulk-apply \
    --deletes <deletes> \
    --patches <patches> \
    --posts <posts> \
    --puts <puts>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/trusted_domains/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"deletes":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"patches":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"posts":[{"is_recent":true,"is_regex":false,"is_similarity":false,"pattern":"example.com"}],"puts":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","is_recent":true,"is_regex":false,"is_similarity":false,"pattern":"example.com"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.trustedDomains.batch({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  deletes: [{ id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415' }],
  patches: [{}],
  posts: [
    {
      is_recent: true,
      is_regex: false,
      is_similarity: false,
      pattern: 'example.com',
    },
  ],
  puts: [
    {
      is_recent: true,
      is_regex: false,
      is_similarity: false,
      pattern: 'example.com',
    },
  ],
});

console.log(response.deletes);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.email_security.settings.trusted_domains.batch(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    deletes=[{
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }],
    patches=[{}],
    posts=[{
        "is_recent": True,
        "is_regex": False,
        "is_similarity": False,
        "pattern": "example.com",
    }],
    puts=[{
        "is_recent": True,
        "is_regex": False,
        "is_similarity": False,
        "pattern": "example.com",
    }],
)
print(response.deletes)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.EmailSecurity.Settings.TrustedDomains.Batch(context.TODO(), email_security.SettingTrustedDomainBatchParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Deletes: cloudflare.F([]email_security.SettingTrustedDomainBatchParamsDelete{email_security.SettingTrustedDomainBatchParamsDelete{
      ID: cloudflare.F("f174e90a-fafe-4643-bbbc-4a0ed4fc8415"),
    }}),
    Patches: cloudflare.F([]email_security.SettingTrustedDomainBatchParamsPatch{email_security.SettingTrustedDomainBatchParamsPatch{

    }}),
    Posts: cloudflare.F([]email_security.SettingTrustedDomainBatchParamsPost{email_security.SettingTrustedDomainBatchParamsPost{
      IsRecent: cloudflare.F(true),
      IsRegex: cloudflare.F(false),
      IsSimilarity: cloudflare.F(false),
      Pattern: cloudflare.F("example.com"),
    }}),
    Puts: cloudflare.F([]email_security.SettingTrustedDomainBatchParamsPut{email_security.SettingTrustedDomainBatchParamsPut{
      IsRecent: cloudflare.F(true),
      IsRegex: cloudflare.F(false),
      IsSimilarity: cloudflare.F(false),
      Pattern: cloudflare.F("example.com"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Deletes)
}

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
        "comments": "Trusted partner domain",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_recent": true,
        "is_regex": false,
        "is_similarity": false,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "example.com"
      }
    ],
    "posts": [
      {
        "comments": "Trusted partner domain",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_recent": true,
        "is_regex": false,
        "is_similarity": false,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "example.com"
      }
    ],
    "puts": [
      {
        "comments": "Trusted partner domain",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_recent": true,
        "is_regex": false,
        "is_similarity": false,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "example.com"
      }
    ]
  }
}
```

- `errors` (`email_security_batch_trusted_domains.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_trusted_domains.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_trusted_domains.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_batch_trusted_domains.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_batch_trusted_domains.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_batch_trusted_domains.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_batch_trusted_domains.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_trusted_domains.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_trusted_domains.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_batch_trusted_domains.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_batch_trusted_domains.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_batch_trusted_domains.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_batch_trusted_domains.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_batch_trusted_domains.response.200.result`; object, optional)
  - `deletes` (`email_security_batch_trusted_domains.response.200.result.deletes`; array of object, optional)
    - `id` (`email_security_batch_trusted_domains.response.200.result.deletes.id`; string, required) — Trusted domain identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `patches` (`email_security_batch_trusted_domains.response.200.result.patches`; array of object, optional)
    - `comments` (`email_security_batch_trusted_domains.response.200.result.patches.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Trusted partner domain"`
    - `created_at` (`email_security_batch_trusted_domains.response.200.result.patches.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`email_security_batch_trusted_domains.response.200.result.patches.id`; string, optional) — Trusted domain identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `is_recent` (`email_security_batch_trusted_domains.response.200.result.patches.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
      - example: `true`
    - `is_regex` (`email_security_batch_trusted_domains.response.200.result.patches.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
      - example: `false`
    - `is_similarity` (`email_security_batch_trusted_domains.response.200.result.patches.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
      - example: `false`
    - `last_modified` (`email_security_batch_trusted_domains.response.200.result.patches.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `modified_at` (`email_security_batch_trusted_domains.response.200.result.patches.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_trusted_domains.response.200.result.patches.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
      - maxLength: `1024` · minLength: `1` · example: `"example.com"`
  - `posts` (`email_security_batch_trusted_domains.response.200.result.posts`; array of object, optional)
    - `comments` (`email_security_batch_trusted_domains.response.200.result.posts.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Trusted partner domain"`
    - `created_at` (`email_security_batch_trusted_domains.response.200.result.posts.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`email_security_batch_trusted_domains.response.200.result.posts.id`; string, optional) — Trusted domain identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `is_recent` (`email_security_batch_trusted_domains.response.200.result.posts.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
      - example: `true`
    - `is_regex` (`email_security_batch_trusted_domains.response.200.result.posts.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
      - example: `false`
    - `is_similarity` (`email_security_batch_trusted_domains.response.200.result.posts.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
      - example: `false`
    - `last_modified` (`email_security_batch_trusted_domains.response.200.result.posts.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `modified_at` (`email_security_batch_trusted_domains.response.200.result.posts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_trusted_domains.response.200.result.posts.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
      - maxLength: `1024` · minLength: `1` · example: `"example.com"`
  - `puts` (`email_security_batch_trusted_domains.response.200.result.puts`; array of object, optional)
    - `comments` (`email_security_batch_trusted_domains.response.200.result.puts.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Trusted partner domain"`
    - `created_at` (`email_security_batch_trusted_domains.response.200.result.puts.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`email_security_batch_trusted_domains.response.200.result.puts.id`; string, optional) — Trusted domain identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `is_recent` (`email_security_batch_trusted_domains.response.200.result.puts.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
      - example: `true`
    - `is_regex` (`email_security_batch_trusted_domains.response.200.result.puts.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
      - example: `false`
    - `is_similarity` (`email_security_batch_trusted_domains.response.200.result.puts.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
      - example: `false`
    - `last_modified` (`email_security_batch_trusted_domains.response.200.result.puts.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `modified_at` (`email_security_batch_trusted_domains.response.200.result.puts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_trusted_domains.response.200.result.puts.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
      - maxLength: `1024` · minLength: `1` · example: `"example.com"`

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

- `errors` (`email_security_batch_trusted_domains.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_batch_trusted_domains.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_batch_trusted_domains.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_batch_trusted_domains.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/trusted-domains/methods/bulk-apply/index.md
