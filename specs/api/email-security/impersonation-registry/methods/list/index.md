---
title: "List impersonation registry entries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List impersonation registry entries

Path: API Reference › Email Security › Impersonation Registry

`GET /accounts/{account_id}/email-security/settings/impersonation_registry`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/impersonation_registry`

Returns a paginated list of protected identities in the impersonation registry. These entries define identities and email addresses to protect from impersonation attacks. Can be manually added or automatically synced from directory integrations.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_list_impersonation_registry.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`email_security_list_impersonation_registry.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_list_impersonation_registry.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`
- `search` (`email_security_list_impersonation_registry.query.search`; string, optional) — Search term for filtering records. Behavior may change.
- `order` (`email_security_list_impersonation_registry.query.order`; string, optional) — Field to sort by.
  - one of `"name"`, `"email"`, `"created_at"`
- `direction` (`email_security_list_impersonation_registry.query.direction`; string, optional) — The sorting direction.
  - one of `"asc"`, `"desc"`
- `provenance` (`email_security_list_impersonation_registry.query.provenance`; string, optional)
  - one of `"A1S_INTERNAL"`, `"SNOOPY-CASB_OFFICE_365"`, `"SNOOPY-OFFICE_365"`, `"SNOOPY-GOOGLE_DIRECTORY"`

## Code samples

### cf CLI

```cf
cf email-security impersonation-registry list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/impersonation_registry \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const impersonationRegistryListResponse of client.emailSecurity.settings.impersonationRegistry.list(
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(impersonationRegistryListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.settings.impersonation_registry.list(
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
  page, err := client.EmailSecurity.Settings.ImpersonationRegistry.List(context.TODO(), email_security.SettingImpersonationRegistryListParams{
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
data "cloudflare_email_security_impersonation_registry" "example_email_security_impersonation_registry" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  impersonation_registry_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_email_security_impersonation_registries" "example_email_security_impersonation_registries" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
  order = "name"
  provenance = "A1S_INTERNAL"
  search = "search"
}
```

## Responses

### 200

List of impersonation registry entries.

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
      "comments": "string",
      "created_at": "2014-01-01T05:20:00.12345Z",
      "directory_id": 0,
      "directory_node_id": 0,
      "email": "john.doe@example.com",
      "external_directory_node_id": "string",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "is_email_regex": false,
      "last_modified": "2014-01-01T05:20:00.12345Z",
      "modified_at": "2014-01-01T05:20:00.12345Z",
      "name": "John Doe",
      "provenance": "A1S_INTERNAL"
    }
  ]
}
```

- `errors` (`email_security_list_impersonation_registry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_impersonation_registry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_impersonation_registry.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_list_impersonation_registry.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_list_impersonation_registry.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_list_impersonation_registry.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_list_impersonation_registry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_impersonation_registry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_impersonation_registry.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_list_impersonation_registry.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_list_impersonation_registry.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_list_impersonation_registry.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_list_impersonation_registry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email_security_list_impersonation_registry.response.200.result_info`; object, optional)
  - `count` (`email_security_list_impersonation_registry.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_list_impersonation_registry.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_list_impersonation_registry.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_list_impersonation_registry.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`email_security_list_impersonation_registry.response.200.result`; array of object, optional)
  - `comments` (`email_security_list_impersonation_registry.response.200.result.comments`; string, optional, nullable) — Optional note describing the entry.
  - `created_at` (`email_security_list_impersonation_registry.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `directory_id` (`email_security_list_impersonation_registry.response.200.result.directory_id`; integer, optional, nullable) — Identifier of the directory the entry was synced from, when directory-synced.
  - `directory_node_id` (`email_security_list_impersonation_registry.response.200.result.directory_node_id`; integer, optional, nullable) — Identifier of the directory node the entry was synced from, when directory-synced.
  - `email` (`email_security_list_impersonation_registry.response.200.result.email`; string, optional) — Email address (or pattern) of the protected identity.
    - example: `"john.doe@example.com"`
  - `external_directory_node_id` (`email_security_list_impersonation_registry.response.200.result.external_directory_node_id`; string, optional, nullable, deprecated) — Deprecated. External identifier of the directory node.
  - `id` (`email_security_list_impersonation_registry.response.200.result.id`; string, optional) — Impersonation registry entry identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_email_regex` (`email_security_list_impersonation_registry.response.200.result.is_email_regex`; boolean, optional) — Whether `email` is a regular expression instead of a literal address.
    - example: `false`
  - `last_modified` (`email_security_list_impersonation_registry.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_list_impersonation_registry.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`email_security_list_impersonation_registry.response.200.result.name`; string, optional) — Display name of the protected identity.
    - maxLength: `1024` · example: `"John Doe"`
  - `provenance` (`email_security_list_impersonation_registry.response.200.result.provenance`; string, optional, nullable) — Source the entry was created from.
    - one of `"A1S_INTERNAL"`, `"SNOOPY-CASB_OFFICE_365"`, `"SNOOPY-OFFICE_365"`, `"SNOOPY-GOOGLE_DIRECTORY"`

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

- `errors` (`email_security_list_impersonation_registry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_list_impersonation_registry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_list_impersonation_registry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_list_impersonation_registry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/impersonation-registry/methods/list/index.md
