---
title: "List content policies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List content policies

Path: API Reference › Email Security › Content Policies

`GET /accounts/{account_id}/email-security/settings/content_policies`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/content_policies`

Returns a paginated list of content policies. These policies match against the subject or body of emails using a pattern. Supports filtering by name or enabled status, and searching across name and pattern fields.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_list_content_policies.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`email_security_list_content_policies.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_list_content_policies.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`
- `search` (`email_security_list_content_policies.query.search`; string, optional) — Search term for filtering records. Behavior may change.
- `order` (`email_security_list_content_policies.query.order`; string, optional) — Field to sort by.
  - one of `"name"`, `"created_at"`
- `direction` (`email_security_list_content_policies.query.direction`; string, optional) — The sorting direction.
  - one of `"asc"`, `"desc"`
- `enabled` (`email_security_list_content_policies.query.enabled`; boolean, optional) — Filter by enabled status.
- `name` (`email_security_list_content_policies.query.name`; string, optional) — Filter by exact policy name.
- `expired` (`email_security_list_content_policies.query.expired`; boolean, optional) — Filter to return only expired policies (`true`) or only policies that still apply (`false`). Omit to return both.

## Code samples

### cf CLI

```cf
cf email-security content-policies list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/content_policies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const contentPolicyListResponse of client.emailSecurity.settings.contentPolicies.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(contentPolicyListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.settings.content_policies.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.EmailSecurity.Settings.ContentPolicies.List(context.TODO(), email_security.SettingContentPolicyListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of content policies.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "result": [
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
```

- `errors` (`email_security_list_content_policies.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_content_policies.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_content_policies.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_list_content_policies.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_list_content_policies.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_list_content_policies.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_list_content_policies.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_content_policies.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_content_policies.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_list_content_policies.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_list_content_policies.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_list_content_policies.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_list_content_policies.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email_security_list_content_policies.response.200.result_info`; object, optional)
  - `count` (`email_security_list_content_policies.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_list_content_policies.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_list_content_policies.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_list_content_policies.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`email_security_list_content_policies.response.200.result`; array of object, optional)
  - `created_at` (`email_security_list_content_policies.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `enabled` (`email_security_list_content_policies.response.200.result.enabled`; boolean, optional) — Whether the policy is active.
    - example: `true`
  - `expires_at` (`email_security_list_content_policies.response.200.result.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `id` (`email_security_list_content_policies.response.200.result.id`; string, optional) — Content policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `modified_at` (`email_security_list_content_policies.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`email_security_list_content_policies.response.200.result.name`; string, optional) — Human-readable name of the policy.
    - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
  - `notes` (`email_security_list_content_policies.response.200.result.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
    - maxLength: `4096` · example: `"Blocks common phishing subject lines"`
  - `pattern` (`email_security_list_content_policies.response.200.result.pattern`; string, optional) — Regular expression the policy matches against.
    - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
  - `targets` (`email_security_list_content_policies.response.200.result.targets`; array of string, optional) — Parts of the email the pattern is matched against.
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

- `errors` (`email_security_list_content_policies.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_list_content_policies.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_list_content_policies.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_list_content_policies.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/content-policies/methods/list/index.md
