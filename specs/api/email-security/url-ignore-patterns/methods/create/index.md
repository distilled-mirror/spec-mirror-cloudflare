---
title: "Create a URL ignore pattern"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a URL ignore pattern

Path: API Reference › Email Security › URL Ignore Patterns

`POST /accounts/{account_id}/email-security/settings/url_ignore_patterns`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/url_ignore_patterns`

Creates a new URL rewrite ignore pattern. URLs matching this pattern will not be rewritten.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_create_url_ignore_pattern.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `pattern` (`email_security_create_url_ignore_pattern.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
  - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
- `comments` (`email_security_create_url_ignore_pattern.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
  - maxLength: `1024` · example: `"Trusted internal redirect service"`

## Example request

```json
{
  "comments": "Trusted internal redirect service",
  "pattern": "https://example\\.com/.*"
}
```

## Code samples

### cf CLI

```cf
cf email-security url-ignore-patterns create \
    --pattern <pattern>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/url_ignore_patterns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"pattern":"https://example\\.com/.*"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const urlIgnorePattern = await client.emailSecurity.settings.urlIgnorePatterns.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  pattern: 'https://example\\.com/.*',
});

console.log(urlIgnorePattern.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
url_ignore_pattern = client.email_security.settings.url_ignore_patterns.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    pattern="https://example\\.com/.*",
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
  urlIgnorePattern, err := client.EmailSecurity.Settings.URLIgnorePatterns.New(context.TODO(), email_security.SettingURLIgnorePatternNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Pattern: cloudflare.F("https://example\\.com/.*"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", urlIgnorePattern.ID)
}

```

## Responses

### 201

Created URL ignore pattern.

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

- `errors` (`email_security_create_url_ignore_pattern.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_url_ignore_pattern.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_url_ignore_pattern.response.201.errors.message`; string, required)
  - `documentation_url` (`email_security_create_url_ignore_pattern.response.201.errors.documentation_url`; string, optional)
  - `source` (`email_security_create_url_ignore_pattern.response.201.errors.source`; object, optional)
    - `pointer` (`email_security_create_url_ignore_pattern.response.201.errors.source.pointer`; string, optional)
- `messages` (`email_security_create_url_ignore_pattern.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_url_ignore_pattern.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_url_ignore_pattern.response.201.messages.message`; string, required)
  - `documentation_url` (`email_security_create_url_ignore_pattern.response.201.messages.documentation_url`; string, optional)
  - `source` (`email_security_create_url_ignore_pattern.response.201.messages.source`; object, optional)
    - `pointer` (`email_security_create_url_ignore_pattern.response.201.messages.source.pointer`; string, optional)
- `success` (`email_security_create_url_ignore_pattern.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_create_url_ignore_pattern.response.201.result`; object, optional) — A URL ignore pattern that exempts matching URLs from Email Security's URL rewriting.
  - `created_at` (`email_security_create_url_ignore_pattern.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`email_security_create_url_ignore_pattern.response.201.result.id`; string, required) — URL ignore pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `pattern` (`email_security_create_url_ignore_pattern.response.201.result.pattern`; string, required) — Regular expression identifying URLs to exempt from rewriting.
    - maxLength: `1024` · minLength: `1` · example: `"https://example\\.com/.*"`
  - `comments` (`email_security_create_url_ignore_pattern.response.201.result.comments`; string, optional, nullable) — Optional note describing the reason for the ignore pattern.
    - maxLength: `1024` · example: `"Trusted internal redirect service"`
  - `last_modified` (`email_security_create_url_ignore_pattern.response.201.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time`
  - `modified_at` (`email_security_create_url_ignore_pattern.response.201.result.modified_at`; string, optional)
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

- `errors` (`email_security_create_url_ignore_pattern.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_create_url_ignore_pattern.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_create_url_ignore_pattern.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_create_url_ignore_pattern.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/url-ignore-patterns/methods/create/index.md
