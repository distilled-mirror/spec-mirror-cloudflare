---
title: "Batch content policy operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch content policy operations

Path: API Reference › Email Security › Content Policies

`POST /accounts/{account_id}/email-security/settings/content_policies/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/content_policies/batch`

Executes multiple content policy operations atomically: delete, partially update,
replace, and create content policies in a single request. All four operation arrays
(deletes, patches, puts, posts) are required and executed in order.
Send empty arrays for unused operations.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_batch_content_policies.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `deletes` (`email_security_batch_content_policies.deletes`; array of object, required) — IDs of the content policies to delete.
  - `id` (`email_security_batch_content_policies.deletes.id`; string, required) — Content policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `patches` (`email_security_batch_content_policies.patches`; array of unknown, required) — Partial updates to apply — each entry carries the policy's ID and only the fields to change.
  - `id` (`email_security_batch_content_policies.patches.id`; string, required) — Content policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `enabled` (`email_security_batch_content_policies.patches.enabled`; boolean, optional) — Whether the policy is active.
    - example: `true`
  - `expires_at` (`email_security_batch_content_policies.patches.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `name` (`email_security_batch_content_policies.patches.name`; string, optional) — Human-readable name of the policy.
    - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
  - `notes` (`email_security_batch_content_policies.patches.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
    - maxLength: `4096` · example: `"Blocks common phishing subject lines"`
  - `pattern` (`email_security_batch_content_policies.patches.pattern`; string, optional) — Regular expression the policy matches against.
    - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
  - `targets` (`email_security_batch_content_policies.patches.targets`; array of string, optional) — Parts of the email the pattern is matched against.
    - one of `"SUBJECT"`, `"BODY"` · example: `["SUBJECT"]`
- `posts` (`email_security_batch_content_policies.posts`; array of unknown, required) — Content policies to create.
  - `enabled` (`email_security_batch_content_policies.posts.enabled`; boolean, required) — Whether the policy is active.
    - example: `true`
  - `name` (`email_security_batch_content_policies.posts.name`; string, required) — Human-readable name of the policy.
    - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
  - `pattern` (`email_security_batch_content_policies.posts.pattern`; string, required) — Regular expression the policy matches against.
    - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
  - `targets` (`email_security_batch_content_policies.posts.targets`; array of string, required) — Parts of the email the pattern is matched against.
    - one of `"SUBJECT"`, `"BODY"` · example: `["SUBJECT"]`
  - `expires_at` (`email_security_batch_content_policies.posts.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `notes` (`email_security_batch_content_policies.posts.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
    - maxLength: `4096` · example: `"Blocks common phishing subject lines"`
- `puts` (`email_security_batch_content_policies.puts`; array of unknown, required) — Full replacements to apply — each entry carries the policy's ID and every field of its new value.
  - `enabled` (`email_security_batch_content_policies.puts.enabled`; boolean, required) — Whether the policy is active.
    - example: `true`
  - `id` (`email_security_batch_content_policies.puts.id`; string, required) — Content policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `name` (`email_security_batch_content_policies.puts.name`; string, required) — Human-readable name of the policy.
    - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
  - `pattern` (`email_security_batch_content_policies.puts.pattern`; string, required) — Regular expression the policy matches against.
    - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
  - `targets` (`email_security_batch_content_policies.puts.targets`; array of string, required) — Parts of the email the pattern is matched against.
    - one of `"SUBJECT"`, `"BODY"` · example: `["SUBJECT"]`
  - `expires_at` (`email_security_batch_content_policies.puts.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `notes` (`email_security_batch_content_policies.puts.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
    - maxLength: `4096` · example: `"Blocks common phishing subject lines"`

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
      "enabled": true,
      "expires_at": "2027-01-01T00:00:00Z",
      "name": "Block phishing keywords",
      "notes": "Blocks common phishing subject lines",
      "pattern": "urgent.*verify.*account",
      "targets": [
        "SUBJECT"
      ],
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "posts": [
    {
      "enabled": true,
      "expires_at": "2027-01-01T00:00:00Z",
      "name": "Block phishing keywords",
      "notes": "Blocks common phishing subject lines",
      "pattern": "urgent.*verify.*account",
      "targets": [
        "SUBJECT"
      ]
    }
  ],
  "puts": [
    {
      "enabled": true,
      "expires_at": "2027-01-01T00:00:00Z",
      "name": "Block phishing keywords",
      "notes": "Blocks common phishing subject lines",
      "pattern": "urgent.*verify.*account",
      "targets": [
        "SUBJECT"
      ],
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security content-policies bulk-apply \
    --deletes <deletes> \
    --patches <patches> \
    --posts <posts> \
    --puts <puts>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/content_policies/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"deletes":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"patches":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"posts":[{"enabled":true,"name":"Block phishing keywords","pattern":"urgent.*verify.*account","targets":["SUBJECT"]}],"puts":[{"enabled":true,"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","name":"Block phishing keywords","pattern":"urgent.*verify.*account","targets":["SUBJECT"]}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.contentPolicies.batch({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  deletes: [{ id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415' }],
  patches: [{}],
  posts: [
    {
      enabled: true,
      name: 'Block phishing keywords',
      pattern: 'urgent.*verify.*account',
      targets: ['SUBJECT'],
    },
  ],
  puts: [
    {
      enabled: true,
      name: 'Block phishing keywords',
      pattern: 'urgent.*verify.*account',
      targets: ['SUBJECT'],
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
response = client.email_security.settings.content_policies.batch(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    deletes=[{
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }],
    patches=[{}],
    posts=[{
        "enabled": True,
        "name": "Block phishing keywords",
        "pattern": "urgent.*verify.*account",
        "targets": ["SUBJECT"],
    }],
    puts=[{
        "enabled": True,
        "name": "Block phishing keywords",
        "pattern": "urgent.*verify.*account",
        "targets": ["SUBJECT"],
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
  response, err := client.EmailSecurity.Settings.ContentPolicies.Batch(context.TODO(), email_security.SettingContentPolicyBatchParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Deletes: cloudflare.F([]email_security.SettingContentPolicyBatchParamsDelete{email_security.SettingContentPolicyBatchParamsDelete{
      ID: cloudflare.F("f174e90a-fafe-4643-bbbc-4a0ed4fc8415"),
    }}),
    Patches: cloudflare.F([]email_security.SettingContentPolicyBatchParamsPatch{email_security.SettingContentPolicyBatchParamsPatch{

    }}),
    Posts: cloudflare.F([]email_security.SettingContentPolicyBatchParamsPost{email_security.SettingContentPolicyBatchParamsPost{
      Enabled: cloudflare.F(true),
      Name: cloudflare.F("Block phishing keywords"),
      Pattern: cloudflare.F("urgent.*verify.*account"),
      Targets: cloudflare.F([]email_security.SettingContentPolicyBatchParamsPostsTarget{email_security.SettingContentPolicyBatchParamsPostsTargetSubject}),
    }}),
    Puts: cloudflare.F([]email_security.SettingContentPolicyBatchParamsPut{email_security.SettingContentPolicyBatchParamsPut{
      Enabled: cloudflare.F(true),
      Name: cloudflare.F("Block phishing keywords"),
      Pattern: cloudflare.F("urgent.*verify.*account"),
      Targets: cloudflare.F([]email_security.SettingContentPolicyBatchParamsPutsTarget{email_security.SettingContentPolicyBatchParamsPutsTargetSubject}),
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
        "created_at": "2014-01-01T05:20:00.12345Z",
        "enabled": true,
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "name": "Block phishing keywords",
        "notes": "Blocks common phishing subject lines",
        "pattern": "urgent.*verify.*account",
        "targets": [
          "SUBJECT"
        ]
      }
    ],
    "posts": [
      {
        "created_at": "2014-01-01T05:20:00.12345Z",
        "enabled": true,
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "name": "Block phishing keywords",
        "notes": "Blocks common phishing subject lines",
        "pattern": "urgent.*verify.*account",
        "targets": [
          "SUBJECT"
        ]
      }
    ],
    "puts": [
      {
        "created_at": "2014-01-01T05:20:00.12345Z",
        "enabled": true,
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "name": "Block phishing keywords",
        "notes": "Blocks common phishing subject lines",
        "pattern": "urgent.*verify.*account",
        "targets": [
          "SUBJECT"
        ]
      }
    ]
  }
}
```

- `errors` (`email_security_batch_content_policies.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_content_policies.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_content_policies.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_batch_content_policies.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_batch_content_policies.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_batch_content_policies.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_batch_content_policies.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_content_policies.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_content_policies.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_batch_content_policies.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_batch_content_policies.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_batch_content_policies.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_batch_content_policies.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_batch_content_policies.response.200.result`; object, optional)
  - `deletes` (`email_security_batch_content_policies.response.200.result.deletes`; array of object, optional)
    - `id` (`email_security_batch_content_policies.response.200.result.deletes.id`; string, required) — Content policy identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `patches` (`email_security_batch_content_policies.response.200.result.patches`; array of object, optional)
    - `created_at` (`email_security_batch_content_policies.response.200.result.patches.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `enabled` (`email_security_batch_content_policies.response.200.result.patches.enabled`; boolean, optional) — Whether the policy is active.
      - example: `true`
    - `expires_at` (`email_security_batch_content_policies.response.200.result.patches.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `id` (`email_security_batch_content_policies.response.200.result.patches.id`; string, optional) — Content policy identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `modified_at` (`email_security_batch_content_policies.response.200.result.patches.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `name` (`email_security_batch_content_policies.response.200.result.patches.name`; string, optional) — Human-readable name of the policy.
      - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
    - `notes` (`email_security_batch_content_policies.response.200.result.patches.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
      - maxLength: `4096` · example: `"Blocks common phishing subject lines"`
    - `pattern` (`email_security_batch_content_policies.response.200.result.patches.pattern`; string, optional) — Regular expression the policy matches against.
      - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
    - `targets` (`email_security_batch_content_policies.response.200.result.patches.targets`; array of string, optional) — Parts of the email the pattern is matched against.
      - one of `"SUBJECT"`, `"BODY"` · example: `["SUBJECT"]`
  - `posts` (`email_security_batch_content_policies.response.200.result.posts`; array of object, optional)
    - `created_at` (`email_security_batch_content_policies.response.200.result.posts.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `enabled` (`email_security_batch_content_policies.response.200.result.posts.enabled`; boolean, optional) — Whether the policy is active.
      - example: `true`
    - `expires_at` (`email_security_batch_content_policies.response.200.result.posts.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `id` (`email_security_batch_content_policies.response.200.result.posts.id`; string, optional) — Content policy identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `modified_at` (`email_security_batch_content_policies.response.200.result.posts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `name` (`email_security_batch_content_policies.response.200.result.posts.name`; string, optional) — Human-readable name of the policy.
      - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
    - `notes` (`email_security_batch_content_policies.response.200.result.posts.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
      - maxLength: `4096` · example: `"Blocks common phishing subject lines"`
    - `pattern` (`email_security_batch_content_policies.response.200.result.posts.pattern`; string, optional) — Regular expression the policy matches against.
      - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
    - `targets` (`email_security_batch_content_policies.response.200.result.posts.targets`; array of string, optional) — Parts of the email the pattern is matched against.
      - one of `"SUBJECT"`, `"BODY"` · example: `["SUBJECT"]`
  - `puts` (`email_security_batch_content_policies.response.200.result.puts`; array of object, optional)
    - `created_at` (`email_security_batch_content_policies.response.200.result.puts.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `enabled` (`email_security_batch_content_policies.response.200.result.puts.enabled`; boolean, optional) — Whether the policy is active.
      - example: `true`
    - `expires_at` (`email_security_batch_content_policies.response.200.result.puts.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `id` (`email_security_batch_content_policies.response.200.result.puts.id`; string, optional) — Content policy identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `modified_at` (`email_security_batch_content_policies.response.200.result.puts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `name` (`email_security_batch_content_policies.response.200.result.puts.name`; string, optional) — Human-readable name of the policy.
      - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
    - `notes` (`email_security_batch_content_policies.response.200.result.puts.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
      - maxLength: `4096` · example: `"Blocks common phishing subject lines"`
    - `pattern` (`email_security_batch_content_policies.response.200.result.puts.pattern`; string, optional) — Regular expression the policy matches against.
      - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
    - `targets` (`email_security_batch_content_policies.response.200.result.puts.targets`; array of string, optional) — Parts of the email the pattern is matched against.
      - one of `"SUBJECT"`, `"BODY"` · example: `["SUBJECT"]`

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

- `errors` (`email_security_batch_content_policies.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_batch_content_policies.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_batch_content_policies.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_batch_content_policies.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/content-policies/methods/bulk-apply/index.md
