---
title: "Batch blocked sender operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch blocked sender operations

Path: API Reference › Email Security › Block Senders

`POST /accounts/{account_id}/email-security/settings/block_senders/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/block_senders/batch`

Executes multiple blocked sender operations atomically: delete, partially update,
replace, and create blocked sender patterns in a single request. All four operation
arrays (deletes, patches, puts, posts) are required and executed in order.
Send empty arrays for unused operations.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_batch_blocked_senders.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `deletes` (`email_security_batch_blocked_senders.deletes`; array of object, required) — IDs of the blocked sender patterns to delete.
  - `id` (`email_security_batch_blocked_senders.deletes.id`; string, required) — Blocked sender pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `patches` (`email_security_batch_blocked_senders.patches`; array of unknown, required) — Partial updates to apply — each entry carries the pattern's ID and only the fields to change.
  - `id` (`email_security_batch_blocked_senders.patches.id`; string, required) — Blocked sender pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `comments` (`email_security_batch_blocked_senders.patches.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Block sender with email test@example.com"`
  - `expires_at` (`email_security_batch_blocked_senders.patches.expires_at`; string, optional, nullable) — Timestamp at which the pattern expires. After this time, Email Security ignores the pattern. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `is_regex` (`email_security_batch_blocked_senders.patches.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal value.
    - example: `false`
  - `pattern` (`email_security_batch_blocked_senders.patches.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_batch_blocked_senders.patches.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
- `posts` (`email_security_batch_blocked_senders.posts`; array of unknown, required) — Blocked sender patterns to create.
  - `is_regex` (`email_security_batch_blocked_senders.posts.is_regex`; boolean, required) — Whether `pattern` is a regular expression instead of a literal value.
    - example: `false`
  - `pattern` (`email_security_batch_blocked_senders.posts.pattern`; string, required) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_batch_blocked_senders.posts.pattern_type`; string, required) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `comments` (`email_security_batch_blocked_senders.posts.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Block sender with email test@example.com"`
  - `expires_at` (`email_security_batch_blocked_senders.posts.expires_at`; string, optional, nullable) — Timestamp at which the pattern expires. After this time, Email Security ignores the pattern. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
- `puts` (`email_security_batch_blocked_senders.puts`; array of unknown, required) — Full replacements to apply — each entry carries the pattern's ID and every field of its new value.
  - `id` (`email_security_batch_blocked_senders.puts.id`; string, required) — Blocked sender pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_regex` (`email_security_batch_blocked_senders.puts.is_regex`; boolean, required) — Whether `pattern` is a regular expression instead of a literal value.
    - example: `false`
  - `pattern` (`email_security_batch_blocked_senders.puts.pattern`; string, required) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_batch_blocked_senders.puts.pattern_type`; string, required) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `comments` (`email_security_batch_blocked_senders.puts.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Block sender with email test@example.com"`
  - `expires_at` (`email_security_batch_blocked_senders.puts.expires_at`; string, optional, nullable) — Timestamp at which the pattern expires. After this time, Email Security ignores the pattern. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`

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
      "comments": "Block sender with email test@example.com",
      "expires_at": "2027-01-01T00:00:00Z",
      "is_regex": false,
      "pattern": "test@example.com",
      "pattern_type": "EMAIL",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "posts": [
    {
      "comments": "Block sender with email test@example.com",
      "expires_at": "2027-01-01T00:00:00Z",
      "is_regex": false,
      "pattern": "test@example.com",
      "pattern_type": "EMAIL"
    }
  ],
  "puts": [
    {
      "comments": "Block sender with email test@example.com",
      "expires_at": "2027-01-01T00:00:00Z",
      "is_regex": false,
      "pattern": "test@example.com",
      "pattern_type": "EMAIL",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security block-senders bulk-apply \
    --deletes <deletes> \
    --patches <patches> \
    --posts <posts> \
    --puts <puts>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/block_senders/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"deletes":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"patches":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"posts":[{"is_regex":false,"pattern":"test@example.com","pattern_type":"EMAIL"}],"puts":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","is_regex":false,"pattern":"test@example.com","pattern_type":"EMAIL"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.blockSenders.batch({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  deletes: [{ id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415' }],
  patches: [{}],
  posts: [
    {
      is_regex: false,
      pattern: 'test@example.com',
      pattern_type: 'EMAIL',
    },
  ],
  puts: [
    {
      is_regex: false,
      pattern: 'test@example.com',
      pattern_type: 'EMAIL',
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
response = client.email_security.settings.block_senders.batch(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    deletes=[{
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }],
    patches=[{}],
    posts=[{
        "is_regex": False,
        "pattern": "test@example.com",
        "pattern_type": "EMAIL",
    }],
    puts=[{
        "is_regex": False,
        "pattern": "test@example.com",
        "pattern_type": "EMAIL",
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
  response, err := client.EmailSecurity.Settings.BlockSenders.Batch(context.TODO(), email_security.SettingBlockSenderBatchParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Deletes: cloudflare.F([]email_security.SettingBlockSenderBatchParamsDelete{email_security.SettingBlockSenderBatchParamsDelete{
      ID: cloudflare.F("f174e90a-fafe-4643-bbbc-4a0ed4fc8415"),
    }}),
    Patches: cloudflare.F([]email_security.SettingBlockSenderBatchParamsPatch{email_security.SettingBlockSenderBatchParamsPatch{

    }}),
    Posts: cloudflare.F([]email_security.SettingBlockSenderBatchParamsPost{email_security.SettingBlockSenderBatchParamsPost{
      IsRegex: cloudflare.F(false),
      Pattern: cloudflare.F("test@example.com"),
      PatternType: cloudflare.F(email_security.SettingBlockSenderBatchParamsPostsPatternTypeEmail),
    }}),
    Puts: cloudflare.F([]email_security.SettingBlockSenderBatchParamsPut{email_security.SettingBlockSenderBatchParamsPut{
      IsRegex: cloudflare.F(false),
      Pattern: cloudflare.F("test@example.com"),
      PatternType: cloudflare.F(email_security.SettingBlockSenderBatchParamsPutsPatternTypeEmail),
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
        "comments": "Block sender with email test@example.com",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_regex": false,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "test@example.com",
        "pattern_type": "EMAIL"
      }
    ],
    "posts": [
      {
        "comments": "Block sender with email test@example.com",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_regex": false,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "test@example.com",
        "pattern_type": "EMAIL"
      }
    ],
    "puts": [
      {
        "comments": "Block sender with email test@example.com",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_regex": false,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "test@example.com",
        "pattern_type": "EMAIL"
      }
    ]
  }
}
```

- `errors` (`email_security_batch_blocked_senders.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_blocked_senders.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_blocked_senders.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_batch_blocked_senders.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_batch_blocked_senders.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_batch_blocked_senders.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_batch_blocked_senders.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_blocked_senders.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_blocked_senders.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_batch_blocked_senders.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_batch_blocked_senders.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_batch_blocked_senders.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_batch_blocked_senders.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_batch_blocked_senders.response.200.result`; object, optional)
  - `deletes` (`email_security_batch_blocked_senders.response.200.result.deletes`; array of object, optional)
    - `id` (`email_security_batch_blocked_senders.response.200.result.deletes.id`; string, required) — Blocked sender pattern identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `patches` (`email_security_batch_blocked_senders.response.200.result.patches`; array of object, optional)
    - `comments` (`email_security_batch_blocked_senders.response.200.result.patches.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Block sender with email test@example.com"`
    - `created_at` (`email_security_batch_blocked_senders.response.200.result.patches.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `expires_at` (`email_security_batch_blocked_senders.response.200.result.patches.expires_at`; string, optional, nullable) — Timestamp at which the pattern expires. After this time, Email Security ignores the pattern. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `id` (`email_security_batch_blocked_senders.response.200.result.patches.id`; string, optional) — Blocked sender pattern identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `is_regex` (`email_security_batch_blocked_senders.response.200.result.patches.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal value.
      - example: `false`
    - `last_modified` (`email_security_batch_blocked_senders.response.200.result.patches.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `modified_at` (`email_security_batch_blocked_senders.response.200.result.patches.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_blocked_senders.response.200.result.patches.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents.
      - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
    - `pattern_type` (`email_security_batch_blocked_senders.response.200.result.patches.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
      - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `posts` (`email_security_batch_blocked_senders.response.200.result.posts`; array of object, optional)
    - `comments` (`email_security_batch_blocked_senders.response.200.result.posts.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Block sender with email test@example.com"`
    - `created_at` (`email_security_batch_blocked_senders.response.200.result.posts.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `expires_at` (`email_security_batch_blocked_senders.response.200.result.posts.expires_at`; string, optional, nullable) — Timestamp at which the pattern expires. After this time, Email Security ignores the pattern. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `id` (`email_security_batch_blocked_senders.response.200.result.posts.id`; string, optional) — Blocked sender pattern identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `is_regex` (`email_security_batch_blocked_senders.response.200.result.posts.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal value.
      - example: `false`
    - `last_modified` (`email_security_batch_blocked_senders.response.200.result.posts.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `modified_at` (`email_security_batch_blocked_senders.response.200.result.posts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_blocked_senders.response.200.result.posts.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents.
      - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
    - `pattern_type` (`email_security_batch_blocked_senders.response.200.result.posts.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
      - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `puts` (`email_security_batch_blocked_senders.response.200.result.puts`; array of object, optional)
    - `comments` (`email_security_batch_blocked_senders.response.200.result.puts.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Block sender with email test@example.com"`
    - `created_at` (`email_security_batch_blocked_senders.response.200.result.puts.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `expires_at` (`email_security_batch_blocked_senders.response.200.result.puts.expires_at`; string, optional, nullable) — Timestamp at which the pattern expires. After this time, Email Security ignores the pattern. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `id` (`email_security_batch_blocked_senders.response.200.result.puts.id`; string, optional) — Blocked sender pattern identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `is_regex` (`email_security_batch_blocked_senders.response.200.result.puts.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal value.
      - example: `false`
    - `last_modified` (`email_security_batch_blocked_senders.response.200.result.puts.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `modified_at` (`email_security_batch_blocked_senders.response.200.result.puts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_blocked_senders.response.200.result.puts.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents.
      - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
    - `pattern_type` (`email_security_batch_blocked_senders.response.200.result.puts.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
      - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`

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

- `errors` (`email_security_batch_blocked_senders.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_batch_blocked_senders.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_batch_blocked_senders.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_batch_blocked_senders.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/block-senders/methods/bulk-apply/index.md
