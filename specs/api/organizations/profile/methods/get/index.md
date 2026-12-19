---
title: "Get organization profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get organization profile

Path: API Reference › Organizations › Profile

`GET /organizations/{organization_id}/profile`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/profile`

Retrieves the business profile (name, email, phone, address, and external metadata)
associated with this organization's customer record. Profiles can be shared across
accounts and organizations. Only available to members of the organization.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Organizations_getProfile.path.organization_id`; string, required) — The ID of the organization to retrieve a profile for.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Code samples

### cf CLI

```cf
cf organizations profile get <organization-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/profile \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const organizationProfile = await client.organizations.organizationProfile.get(
  'a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8',
);

console.log(organizationProfile.business_address);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
organization_profile = client.organizations.organization_profile.get(
    "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
)
print(organization_profile.business_address)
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
  accountProfile, err := client.Organizations.OrganizationProfile.Get(context.TODO(), "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", accountProfile.BusinessAddress)
}

```

### Terraform

```terraform
resource "cloudflare_organization_profile" "example_organization_profile" {
  organization_id = "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"
  business_address = "business_address"
  business_email = "business_email"
  business_name = "business_name"
  business_phone = "business_phone"
  external_metadata = "external_metadata"
}

data "cloudflare_organization_profile" "example_organization_profile" {
  organization_id = "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"
}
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
    "business_address": "string",
    "business_email": "string",
    "business_name": "string",
    "business_phone": "string",
    "external_metadata": "string"
  }
}
```

- `errors` (`Organizations_getProfile.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Organizations_getProfile.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_getProfile.response.200.messages.code`; integer, required)
  - `message` (`Organizations_getProfile.response.200.messages.message`; string, required)
- `success` (`Organizations_getProfile.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Organizations_getProfile.response.200.result`; object, required) — Business profile associated with the organization.
  - `business_address` (`Organizations_getProfile.response.200.result.business_address`; string, required)
  - `business_email` (`Organizations_getProfile.response.200.result.business_email`; string, required)
  - `business_name` (`Organizations_getProfile.response.200.result.business_name`; string, required)
  - `business_phone` (`Organizations_getProfile.response.200.result.business_phone`; string, required)
  - `external_metadata` (`Organizations_getProfile.response.200.result.external_metadata`; string, required)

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

- `errors` (`Organizations_getProfile.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_getProfile.response.4XX.errors.code`; integer, required)
  - `message` (`Organizations_getProfile.response.4XX.errors.message`; string, required)
- `messages` (`Organizations_getProfile.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_getProfile.response.4XX.messages.code`; integer, required)
  - `message` (`Organizations_getProfile.response.4XX.messages.message`; string, required)
- `success` (`Organizations_getProfile.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_getProfile.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Organizations_getProfile.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_getProfile.response.5XX.errors.code`; integer, required)
  - `message` (`Organizations_getProfile.response.5XX.errors.message`; string, required)
- `messages` (`Organizations_getProfile.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_getProfile.response.5XX.messages.code`; integer, required)
  - `message` (`Organizations_getProfile.response.5XX.messages.message`; string, required)
- `success` (`Organizations_getProfile.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_getProfile.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/profile/methods/get/index.md
