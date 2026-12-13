---
title: "Unprotect multiple email domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Unprotect multiple email domains

> **Deprecated.**

Path: API Reference › Email Security › Domains

`DELETE /accounts/{account_id}/email-security/settings/domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/domains`

Removes protection from multiple email domains. Deprecated; use the batch endpoint instead.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_delete_domains.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `id` (`email_security_delete_domains.id`; string, required) — Domain identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Example request

```json
[
  {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
]
```

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const domainBulkDeleteResponse of client.emailSecurity.settings.domains.bulkDelete({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(domainBulkDeleteResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.settings.domains.bulk_delete(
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
  page, err := client.EmailSecurity.Settings.Domains.BulkDelete(context.TODO(), email_security.SettingDomainBulkDeleteParams{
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

Deleted domains.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

- `errors` (`email_security_delete_domains.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_domains.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_domains.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_delete_domains.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_delete_domains.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_delete_domains.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_delete_domains.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_domains.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_domains.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_delete_domains.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_delete_domains.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_delete_domains.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_delete_domains.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_delete_domains.response.200.result`; array of object, optional)
  - `id` (`email_security_delete_domains.response.200.result.id`; string, required) — Domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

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

- `errors` (`email_security_delete_domains.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_delete_domains.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_delete_domains.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_delete_domains.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/domains/methods/bulk-delete/index.md
