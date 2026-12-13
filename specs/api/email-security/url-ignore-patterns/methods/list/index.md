---
title: "List URL ignore patterns"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List URL ignore patterns

Path: API Reference › Email Security › URL Ignore Patterns

`GET /accounts/{account_id}/email-security/settings/url_ignore_patterns`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/url_ignore_patterns`

Returns a paginated list of URL rewrite ignore patterns for the account. URLs matching these patterns will not be rewritten.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_list_url_ignore_patterns.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`email_security_list_url_ignore_patterns.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_list_url_ignore_patterns.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf email-security url-ignore-patterns list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/url_ignore_patterns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const urlIgnorePatternListResponse of client.emailSecurity.settings.urlIgnorePatterns.list(
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(urlIgnorePatternListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.settings.url_ignore_patterns.list(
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
  page, err := client.EmailSecurity.Settings.URLIgnorePatterns.List(context.TODO(), email_security.SettingURLIgnorePatternListParams{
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

List of URL ignore patterns for the provided account.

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
      "comments": "Trusted internal redirect service",
      "created_at": "2019-08-24T14:15:22Z",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "last_modified": "2019-08-24T14:15:22Z",
      "modified_at": "2019-08-24T14:15:22Z",
      "pattern": "https://example\\.com/.*"
    }
  ]
}
```

- `errors` (`email_security_list_url_ignore_patterns.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_url_ignore_patterns.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_url_ignore_patterns.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_list_url_ignore_patterns.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_list_url_ignore_patterns.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_list_url_ignore_patterns.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_list_url_ignore_patterns.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_url_ignore_patterns.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_url_ignore_patterns.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_list_url_ignore_patterns.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_list_url_ignore_patterns.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_list_url_ignore_patterns.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_list_url_ignore_patterns.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email_security_list_url_ignore_patterns.response.200.result_info`; object, optional)
  - `count` (`email_security_list_url_ignore_patterns.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_list_url_ignore_patterns.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_list_url_ignore_patterns.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_list_url_ignore_patterns.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`email_security_list_url_ignore_patterns.response.200.result`; array of object, optional)
  - `created_at` (`email_security_list_url_ignore_patterns.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`email_security_list_url_ignore_patterns.response.200.result.id`; string, required) — URL ignore pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `pattern` (`email_security_list_url_ignore_patterns.response.200.result.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
    - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
  - `comments` (`email_security_list_url_ignore_patterns.response.200.result.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
    - maxLength: `1024` · example: `"Trusted internal redirect service"`
  - `last_modified` (`email_security_list_url_ignore_patterns.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time`
  - `modified_at` (`email_security_list_url_ignore_patterns.response.200.result.modified_at`; string, optional)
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

- `errors` (`email_security_list_url_ignore_patterns.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_list_url_ignore_patterns.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_list_url_ignore_patterns.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_list_url_ignore_patterns.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/url-ignore-patterns/methods/list/index.md
