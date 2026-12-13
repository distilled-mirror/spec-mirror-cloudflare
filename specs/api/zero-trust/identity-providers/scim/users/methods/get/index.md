---
title: "Get a SCIM User resource"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a SCIM User resource

Path: API Reference › Zero Trust › Identity Providers › SCIM › Users

`GET /accounts/{account_id}/access/identity_providers/{identity_provider_id}/scim/users/{user_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/identity_providers/{identity_provider_id}/scim/users/{user_id}`

Returns a SCIM User resource synced to Cloudflare via the System for Cross-domain Identity Management (SCIM).

Accepted token permissions (at least one required): `Access: Identity Providers Write`, `Access: Identity Providers Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`, `Access: Organizations, Identity Providers, and Groups Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `identity_provider_id` (`access-identity-providers-get-scim-user-resource.path.identity_provider_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`access-identity-providers-get-scim-user-resource.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `user_id` (`access-identity-providers-get-scim-user-resource.path.user_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust identity-providers scim users get <user-id> \
    --identity-provider-id <identity-provider-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/identity_providers/$IDENTITY_PROVIDER_ID/scim/users/$USER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const accessUser = await client.zeroTrust.identityProviders.scim.users.get(
  '023e105f4ecef8ad9ca31a8372d0c353',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    identity_provider_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  },
);

console.log(accessUser.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
access_user = client.zero_trust.identity_providers.scim.users.get(
    user_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    identity_provider_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
)
print(access_user.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  accessUser, err := client.ZeroTrust.IdentityProviders.SCIM.Users.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "023e105f4ecef8ad9ca31a8372d0c353",
    zero_trust.IdentityProviderSCIMUserGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", accessUser.ID)
}

```

## Responses

### 200

Returns a SCIM User resource.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "active": true,
    "displayName": "John Smith",
    "emails": [
      {
        "primary": true,
        "type": "work",
        "value": "john.smith@example.com"
      }
    ],
    "externalId": "john_smith",
    "id": "bd97ef8d-7986-43e3-9ee0-c25dda33e4b0",
    "meta": {
      "created": "2025-01-01T00:00:00Z",
      "lastModified": "2025-01-02T00:00:00Z"
    },
    "schemas": [
      "urn:ietf:params:scim:schemas:core:2.0:User"
    ]
  }
}
```

- `errors` (`access-identity-providers-get-scim-user-resource.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-get-scim-user-resource.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-get-scim-user-resource.response.200.errors.message`; string, required)
  - `documentation_url` (`access-identity-providers-get-scim-user-resource.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-identity-providers-get-scim-user-resource.response.200.errors.source`; object, optional)
    - `pointer` (`access-identity-providers-get-scim-user-resource.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-identity-providers-get-scim-user-resource.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-get-scim-user-resource.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-get-scim-user-resource.response.200.messages.message`; string, required)
  - `documentation_url` (`access-identity-providers-get-scim-user-resource.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-identity-providers-get-scim-user-resource.response.200.messages.source`; object, optional)
    - `pointer` (`access-identity-providers-get-scim-user-resource.response.200.messages.source.pointer`; string, optional)
- `success` (`access-identity-providers-get-scim-user-resource.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-identity-providers-get-scim-user-resource.response.200.result`; object, optional)
  - `active` (`access-identity-providers-get-scim-user-resource.response.200.result.active`; boolean, optional) — Determines the status of the SCIM User resource.
    - example: `true`
  - `displayName` (`access-identity-providers-get-scim-user-resource.response.200.result.displayName`; string, optional) — The name of the SCIM User resource.
    - example: `"John Smith"`
  - `emails` (`access-identity-providers-get-scim-user-resource.response.200.result.emails`; array of object, optional)
    - `primary` (`access-identity-providers-get-scim-user-resource.response.200.result.emails.primary`; boolean, optional) — Indicates if the email address is the primary email belonging to the SCIM User resource.
      - example: `true`
    - `type` (`access-identity-providers-get-scim-user-resource.response.200.result.emails.type`; string, optional) — Indicates the type of the email address.
      - example: `"work"`
    - `value` (`access-identity-providers-get-scim-user-resource.response.200.result.emails.value`; string, optional) — The email address of the SCIM User resource.
      - format: `email` · example: `"john.smith@example.com"`
  - `externalId` (`access-identity-providers-get-scim-user-resource.response.200.result.externalId`; string, optional) — The IdP-generated Id of the SCIM resource.
    - example: `"john_smith"`
  - `id` (`access-identity-providers-get-scim-user-resource.response.200.result.id`; string, optional) — The unique Cloudflare-generated Id of the SCIM resource.
    - example: `"bd97ef8d-7986-43e3-9ee0-c25dda33e4b0"`
  - `meta` (`access-identity-providers-get-scim-user-resource.response.200.result.meta`; object, optional) — The metadata of the SCIM resource.
    - `created` (`access-identity-providers-get-scim-user-resource.response.200.result.meta.created`; string, optional) — The timestamp of when the SCIM resource was created.
      - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
    - `lastModified` (`access-identity-providers-get-scim-user-resource.response.200.result.meta.lastModified`; string, optional) — The timestamp of when the SCIM resource was last modified.
      - format: `date-time` · example: `"2025-01-02T00:00:00Z"`
  - `schemas` (`access-identity-providers-get-scim-user-resource.response.200.result.schemas`; array of string, optional) — The list of URIs which indicate the attributes contained within a SCIM resource.
    - example: `["urn:ietf:params:scim:schemas:core:2.0:User"]`

### 4XX

Indicates a failure to get a SCIM User resource.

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

- `errors` (`access-identity-providers-get-scim-user-resource.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-identity-providers-get-scim-user-resource.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-identity-providers-get-scim-user-resource.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-identity-providers-get-scim-user-resource.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/identity-providers/scim/users/methods/get/index.md
