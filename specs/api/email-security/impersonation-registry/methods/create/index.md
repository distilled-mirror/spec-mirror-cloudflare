---
title: "Create impersonation registry entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create impersonation registry entry

Path: API Reference › Email Security › Impersonation Registry

`POST /accounts/{account_id}/email-security/settings/impersonation_registry`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/impersonation_registry`

Creates a new entry in the impersonation registry to protect against impersonation. Emails attempting to impersonate this identity will be flagged. Supports regex patterns for flexible email matching.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_create_impersonation_registry.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `email` (`email_security_create_impersonation_registry.email`; string, required) — Email address (or pattern) of the protected identity.
  - example: `"john.doe@example.com"`
- `is_email_regex` (`email_security_create_impersonation_registry.is_email_regex`; boolean, required) — Whether `email` is a regular expression instead of a literal address.
  - example: `false`
- `name` (`email_security_create_impersonation_registry.name`; string, required) — Display name of the protected identity.
  - maxLength: `1024` · example: `"John Doe"`
- `comments` (`email_security_create_impersonation_registry.comments`; string, optional, nullable) — Optional note describing the entry.
- `directory_id` (`email_security_create_impersonation_registry.directory_id`; integer, optional, nullable) — Identifier of the directory the entry was synced from, when directory-synced.
- `directory_node_id` (`email_security_create_impersonation_registry.directory_node_id`; integer, optional, nullable) — Identifier of the directory node the entry was synced from, when directory-synced.
- `external_directory_node_id` (`email_security_create_impersonation_registry.external_directory_node_id`; string, optional, nullable, deprecated) — Deprecated. External identifier of the directory node.
- `provenance` (`email_security_create_impersonation_registry.provenance`; string, optional, nullable) — Source the entry was created from.
  - one of `"A1S_INTERNAL"`, `"SNOOPY-CASB_OFFICE_365"`, `"SNOOPY-OFFICE_365"`, `"SNOOPY-GOOGLE_DIRECTORY"`

## Example request

```json
{
  "comments": "string",
  "directory_id": 0,
  "directory_node_id": 0,
  "email": "john.doe@example.com",
  "external_directory_node_id": "string",
  "is_email_regex": false,
  "name": "John Doe",
  "provenance": "A1S_INTERNAL"
}
```

## Code samples

### cf CLI

```cf
cf email-security impersonation-registry create \
    --email <email> \
    --is-email-regex \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/impersonation_registry \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"email":"john.doe@example.com","is_email_regex":false,"name":"John Doe"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const impersonationRegistry = await client.emailSecurity.settings.impersonationRegistry.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  email: 'john.doe@example.com',
  is_email_regex: false,
  name: 'John Doe',
});

console.log(impersonationRegistry.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
impersonation_registry = client.email_security.settings.impersonation_registry.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    email="john.doe@example.com",
    is_email_regex=False,
    name="John Doe",
)
print(impersonation_registry.id)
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
  impersonationRegistry, err := client.EmailSecurity.Settings.ImpersonationRegistry.New(context.TODO(), email_security.SettingImpersonationRegistryNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Email: cloudflare.F("john.doe@example.com"),
    IsEmailRegex: cloudflare.F(false),
    Name: cloudflare.F("John Doe"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", impersonationRegistry.ID)
}

```

### Terraform

```terraform
resource "cloudflare_email_security_impersonation_registry" "example_email_security_impersonation_registry" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  email = "john.doe@example.com"
  is_email_regex = false
  name = "John Doe"
  comments = "comments"
  directory_id = 0
  directory_node_id = 0
  external_directory_node_id = "external_directory_node_id"
  provenance = "A1S_INTERNAL"
}

# Import an existing cloudflare_email_security_impersonation_registry:
# terraform import cloudflare_email_security_impersonation_registry.example '<account_id>/<impersonation_registry_id>'
```

## Responses

### 201

Created impersonation registry entry.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`email_security_create_impersonation_registry.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_impersonation_registry.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_impersonation_registry.response.201.errors.message`; string, required)
  - `documentation_url` (`email_security_create_impersonation_registry.response.201.errors.documentation_url`; string, optional)
  - `source` (`email_security_create_impersonation_registry.response.201.errors.source`; object, optional)
    - `pointer` (`email_security_create_impersonation_registry.response.201.errors.source.pointer`; string, optional)
- `messages` (`email_security_create_impersonation_registry.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_impersonation_registry.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_impersonation_registry.response.201.messages.message`; string, required)
  - `documentation_url` (`email_security_create_impersonation_registry.response.201.messages.documentation_url`; string, optional)
  - `source` (`email_security_create_impersonation_registry.response.201.messages.source`; object, optional)
    - `pointer` (`email_security_create_impersonation_registry.response.201.messages.source.pointer`; string, optional)
- `success` (`email_security_create_impersonation_registry.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_create_impersonation_registry.response.201.result`; object, optional) — An impersonation registry entry.
  - `comments` (`email_security_create_impersonation_registry.response.201.result.comments`; string, optional, nullable) — Optional note describing the entry.
  - `created_at` (`email_security_create_impersonation_registry.response.201.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `directory_id` (`email_security_create_impersonation_registry.response.201.result.directory_id`; integer, optional, nullable) — Identifier of the directory the entry was synced from, when directory-synced.
  - `directory_node_id` (`email_security_create_impersonation_registry.response.201.result.directory_node_id`; integer, optional, nullable) — Identifier of the directory node the entry was synced from, when directory-synced.
  - `email` (`email_security_create_impersonation_registry.response.201.result.email`; string, optional) — Email address (or pattern) of the protected identity.
    - example: `"john.doe@example.com"`
  - `external_directory_node_id` (`email_security_create_impersonation_registry.response.201.result.external_directory_node_id`; string, optional, nullable, deprecated) — Deprecated. External identifier of the directory node.
  - `id` (`email_security_create_impersonation_registry.response.201.result.id`; string, optional) — Impersonation registry entry identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_email_regex` (`email_security_create_impersonation_registry.response.201.result.is_email_regex`; boolean, optional) — Whether `email` is a regular expression instead of a literal address.
    - example: `false`
  - `last_modified` (`email_security_create_impersonation_registry.response.201.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_create_impersonation_registry.response.201.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`email_security_create_impersonation_registry.response.201.result.name`; string, optional) — Display name of the protected identity.
    - maxLength: `1024` · example: `"John Doe"`
  - `provenance` (`email_security_create_impersonation_registry.response.201.result.provenance`; string, optional, nullable) — Source the entry was created from.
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

- `errors` (`email_security_create_impersonation_registry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_create_impersonation_registry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_create_impersonation_registry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_create_impersonation_registry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/impersonation-registry/methods/create/index.md
