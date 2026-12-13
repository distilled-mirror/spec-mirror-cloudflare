---
title: "Get a URL ignore pattern"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a URL ignore pattern

Path: API Reference › Email Security › URL Ignore Patterns

`GET /accounts/{account_id}/email-security/settings/url_ignore_patterns/{pattern_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/url_ignore_patterns/{pattern_id}`

Returns a single URL rewrite ignore pattern by its identifier.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_url_ignore_pattern.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `pattern_id` (`email_security_get_url_ignore_pattern.path.pattern_id`; string, required) — URL ignore pattern identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf email-security url-ignore-patterns get <pattern-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/url_ignore_patterns/$PATTERN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const urlIgnorePattern = await client.emailSecurity.settings.urlIgnorePatterns.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(urlIgnorePattern.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
url_ignore_pattern = client.email_security.settings.url_ignore_patterns.get(
    pattern_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(url_ignore_pattern.id)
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
  urlIgnorePattern, err := client.EmailSecurity.Settings.URLIgnorePatterns.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingURLIgnorePatternGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", urlIgnorePattern.ID)
}

```

## Responses

### 200

URL ignore pattern.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "comments": "Trusted internal redirect service",
    "created_at": "2019-08-24T14:15:22Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "last_modified": "2019-08-24T14:15:22Z",
    "modified_at": "2019-08-24T14:15:22Z",
    "pattern": "https://example\\.com/.*"
  }
}
```

- `errors` (`email_security_get_url_ignore_pattern.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_url_ignore_pattern.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_url_ignore_pattern.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_url_ignore_pattern.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_url_ignore_pattern.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_url_ignore_pattern.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_url_ignore_pattern.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_url_ignore_pattern.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_url_ignore_pattern.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_url_ignore_pattern.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_url_ignore_pattern.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_url_ignore_pattern.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_url_ignore_pattern.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_url_ignore_pattern.response.200.result`; object, optional) — A URL ignore pattern that exempts matching URLs from Email Security's URL rewriting.
  - `created_at` (`email_security_get_url_ignore_pattern.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`email_security_get_url_ignore_pattern.response.200.result.id`; string, required) — URL ignore pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `pattern` (`email_security_get_url_ignore_pattern.response.200.result.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
    - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
  - `comments` (`email_security_get_url_ignore_pattern.response.200.result.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
    - maxLength: `1024` · example: `"Trusted internal redirect service"`
  - `last_modified` (`email_security_get_url_ignore_pattern.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time`
  - `modified_at` (`email_security_get_url_ignore_pattern.response.200.result.modified_at`; string, optional)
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

- `errors` (`email_security_get_url_ignore_pattern.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_url_ignore_pattern.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_url_ignore_pattern.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_url_ignore_pattern.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/url-ignore-patterns/methods/get/index.md
