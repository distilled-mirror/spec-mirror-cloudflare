---
title: "List trusted email domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List trusted email domains

Path: API Reference › Email Security › Trusted Domains

`GET /accounts/{account_id}/email-security/settings/trusted_domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/trusted_domains`

Returns a paginated list of trusted domain patterns. Trusted domains prevent false positives for recently registered domains and lookalike domain detections. Patterns can use regular expressions for flexible matching.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_list_trusted_domains.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`email_security_list_trusted_domains.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_list_trusted_domains.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`
- `search` (`email_security_list_trusted_domains.query.search`; string, optional) — Search term for filtering records. Behavior may change.
- `order` (`email_security_list_trusted_domains.query.order`; string, optional) — Field to sort by.
  - one of `"pattern"`, `"created_at"`
- `direction` (`email_security_list_trusted_domains.query.direction`; string, optional) — The sorting direction.
  - one of `"asc"`, `"desc"`
- `is_recent` (`email_security_list_trusted_domains.query.is_recent`; boolean, optional) — Filter to show only recently registered domains that are trusted to prevent triggering Suspicious or Malicious dispositions.
- `is_similarity` (`email_security_list_trusted_domains.query.is_similarity`; boolean, optional) — Filter to show only proximity domains (partner or approved domains with similar spelling to connected domains) that prevent Spoof dispositions.
- `pattern` (`email_security_list_trusted_domains.query.pattern`; string, optional)

## Code samples

### cf CLI

```cf
cf email-security trusted-domains list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/trusted_domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const trustedDomainListResponse of client.emailSecurity.settings.trustedDomains.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(trustedDomainListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.settings.trusted_domains.list(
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
  page, err := client.EmailSecurity.Settings.TrustedDomains.List(context.TODO(), email_security.SettingTrustedDomainListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_email_security_trusted_domains" "example_email_security_trusted_domains" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  trusted_domain_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_email_security_trusted_domains_list" "example_email_security_trusted_domains_list" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
  is_recent = true
  is_similarity = true
  order = "pattern"
  pattern = "pattern"
  search = "search"
}
```

## Responses

### 200

List of trusted domains.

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
```

- `errors` (`email_security_list_trusted_domains.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_trusted_domains.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_trusted_domains.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_list_trusted_domains.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_list_trusted_domains.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_list_trusted_domains.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_list_trusted_domains.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_trusted_domains.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_trusted_domains.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_list_trusted_domains.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_list_trusted_domains.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_list_trusted_domains.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_list_trusted_domains.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email_security_list_trusted_domains.response.200.result_info`; object, optional)
  - `count` (`email_security_list_trusted_domains.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_list_trusted_domains.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_list_trusted_domains.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_list_trusted_domains.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`email_security_list_trusted_domains.response.200.result`; array of object, optional)
  - `comments` (`email_security_list_trusted_domains.response.200.result.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trusted partner domain"`
  - `created_at` (`email_security_list_trusted_domains.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`email_security_list_trusted_domains.response.200.result.id`; string, optional) — Trusted domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_recent` (`email_security_list_trusted_domains.response.200.result.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
    - example: `true`
  - `is_regex` (`email_security_list_trusted_domains.response.200.result.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
    - example: `false`
  - `is_similarity` (`email_security_list_trusted_domains.response.200.result.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
    - example: `false`
  - `last_modified` (`email_security_list_trusted_domains.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_list_trusted_domains.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `pattern` (`email_security_list_trusted_domains.response.200.result.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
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

- `errors` (`email_security_list_trusted_domains.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_list_trusted_domains.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_list_trusted_domains.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_list_trusted_domains.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/trusted-domains/methods/list/index.md
