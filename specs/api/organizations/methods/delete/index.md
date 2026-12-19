---
title: "Delete organization"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete organization

Path: API Reference › Organizations

`DELETE /organizations/{organization_id}`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}`

Delete an organization. It must not contain active sub-organizations or accounts. A root
organization must also have no active managed users. Sub-organization deletion availability
depends on the organization's capabilities.

**Access Control:** Root deletion is restricted to enterprise organizations.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Organizations_delete.path.organization_id`; string, required) — The ID of the organization to delete.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Code samples

### cf CLI

```cf
cf organizations delete <organization-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const organization = await client.organizations.delete('a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8');

console.log(organization.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
organization = client.organizations.delete(
    "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
)
print(organization.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  organization, err := client.Organizations.Delete(context.TODO(), "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", organization.ID)
}

```

### Terraform

```terraform
resource "cloudflare_organization" "example_organization" {
  name = "x"
  parent = {
    id = "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"
  }
  profile = {
    business_address = "business_address"
    business_email = "business_email"
    business_name = "business_name"
    business_phone = "business_phone"
    external_metadata = "external_metadata"
  }
}

# Import an existing cloudflare_organization:
# terraform import cloudflare_organization.example '<organization_id>'
```

## Responses

### 200

The request has succeeded.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "id": "string"
  }
}
```

- `errors` (`Organizations_delete.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Organizations_delete.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_delete.response.200.messages.code`; integer, required)
  - `message` (`Organizations_delete.response.200.messages.message`; string, required)
- `success` (`Organizations_delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Organizations_delete.response.200.result`; object, required) — Result containing the deleted organization ID.
  - `id` (`Organizations_delete.response.200.result.id`; string, required)

### 4XX

The request failed due to a client error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Organizations_delete.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_delete.response.4XX.errors.code`; integer, required)
  - `message` (`Organizations_delete.response.4XX.errors.message`; string, required)
- `messages` (`Organizations_delete.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_delete.response.4XX.messages.code`; integer, required)
  - `message` (`Organizations_delete.response.4XX.messages.message`; string, required)
- `success` (`Organizations_delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_delete.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

### 5XX

The request failed due to a server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Organizations_delete.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_delete.response.5XX.errors.code`; integer, required)
  - `message` (`Organizations_delete.response.5XX.errors.message`; string, required)
- `messages` (`Organizations_delete.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_delete.response.5XX.messages.code`; integer, required)
  - `message` (`Organizations_delete.response.5XX.messages.message`; string, required)
- `success` (`Organizations_delete.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_delete.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/methods/delete/index.md
