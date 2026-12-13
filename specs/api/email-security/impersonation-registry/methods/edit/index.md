---
title: "Update an impersonation registry entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an impersonation registry entry

Path: API Reference › Email Security › Impersonation Registry

`PATCH /accounts/{account_id}/email-security/settings/impersonation_registry/{impersonation_registry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/impersonation_registry/{impersonation_registry_id}`

Updates an existing impersonation registry entry. Only provided fields will be modified. Directory-synced entries can't be updated.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_update_impersonation_registry.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `impersonation_registry_id` (`email_security_update_impersonation_registry.path.impersonation_registry_id`; string, required) — Impersonation registry entry identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `comments` (`email_security_update_impersonation_registry.comments`; string, optional, nullable) — Optional note describing the entry.
- `directory_id` (`email_security_update_impersonation_registry.directory_id`; integer, optional, nullable) — Identifier of the directory the entry was synced from, when directory-synced.
- `directory_node_id` (`email_security_update_impersonation_registry.directory_node_id`; integer, optional, nullable) — Identifier of the directory node the entry was synced from, when directory-synced.
- `email` (`email_security_update_impersonation_registry.email`; string, optional) — Email address (or pattern) of the protected identity.
  - example: `"john.doe@example.com"`
- `external_directory_node_id` (`email_security_update_impersonation_registry.external_directory_node_id`; string, optional, nullable, deprecated) — Deprecated. External identifier of the directory node.
- `is_email_regex` (`email_security_update_impersonation_registry.is_email_regex`; boolean, optional) — Whether `email` is a regular expression instead of a literal address.
  - example: `false`
- `name` (`email_security_update_impersonation_registry.name`; string, optional) — Display name of the protected identity.
  - maxLength: `1024` · example: `"John Doe"`
- `provenance` (`email_security_update_impersonation_registry.provenance`; string, optional, nullable) — Source the entry was created from.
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
cf email-security impersonation-registry edit <impersonation-registry-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/impersonation_registry/$IMPERSONATION_REGISTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"created_at":"2014-01-01T05:20:00.12345Z","email":"john.doe@example.com","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","is_email_regex":false,"last_modified":"2014-01-01T05:20:00.12345Z","modified_at":"2014-01-01T05:20:00.12345Z","name":"John Doe"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.impersonationRegistry.edit(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.email_security.settings.impersonation_registry.edit(
    impersonation_registry_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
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
  response, err := client.EmailSecurity.Settings.ImpersonationRegistry.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingImpersonationRegistryEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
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

### 200

Updated impersonation registry entry.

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

- `errors` (`email_security_update_impersonation_registry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_impersonation_registry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_impersonation_registry.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_update_impersonation_registry.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_update_impersonation_registry.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_update_impersonation_registry.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_update_impersonation_registry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_impersonation_registry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_impersonation_registry.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_update_impersonation_registry.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_update_impersonation_registry.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_update_impersonation_registry.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_update_impersonation_registry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_update_impersonation_registry.response.200.result`; object, optional) — An impersonation registry entry.
  - `comments` (`email_security_update_impersonation_registry.response.200.result.comments`; string, optional, nullable) — Optional note describing the entry.
  - `created_at` (`email_security_update_impersonation_registry.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `directory_id` (`email_security_update_impersonation_registry.response.200.result.directory_id`; integer, optional, nullable) — Identifier of the directory the entry was synced from, when directory-synced.
  - `directory_node_id` (`email_security_update_impersonation_registry.response.200.result.directory_node_id`; integer, optional, nullable) — Identifier of the directory node the entry was synced from, when directory-synced.
  - `email` (`email_security_update_impersonation_registry.response.200.result.email`; string, optional) — Email address (or pattern) of the protected identity.
    - example: `"john.doe@example.com"`
  - `external_directory_node_id` (`email_security_update_impersonation_registry.response.200.result.external_directory_node_id`; string, optional, nullable, deprecated) — Deprecated. External identifier of the directory node.
  - `id` (`email_security_update_impersonation_registry.response.200.result.id`; string, optional) — Impersonation registry entry identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_email_regex` (`email_security_update_impersonation_registry.response.200.result.is_email_regex`; boolean, optional) — Whether `email` is a regular expression instead of a literal address.
    - example: `false`
  - `last_modified` (`email_security_update_impersonation_registry.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_update_impersonation_registry.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`email_security_update_impersonation_registry.response.200.result.name`; string, optional) — Display name of the protected identity.
    - maxLength: `1024` · example: `"John Doe"`
  - `provenance` (`email_security_update_impersonation_registry.response.200.result.provenance`; string, optional, nullable) — Source the entry was created from.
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

- `errors` (`email_security_update_impersonation_registry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_update_impersonation_registry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_update_impersonation_registry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_update_impersonation_registry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/impersonation-registry/methods/edit/index.md
