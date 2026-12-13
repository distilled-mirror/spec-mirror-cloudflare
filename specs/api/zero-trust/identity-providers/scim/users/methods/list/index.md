---
title: "List SCIM User resources"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List SCIM User resources

Path: API Reference › Zero Trust › Identity Providers › SCIM › Users

`GET /accounts/{account_id}/access/identity_providers/{identity_provider_id}/scim/users`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/identity_providers/{identity_provider_id}/scim/users`

Lists SCIM User resources synced to Cloudflare via the System for Cross-domain Identity Management (SCIM).

Accepted token permissions (at least one required): `Access: Identity Providers Write`, `Access: Identity Providers Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`, `Access: Organizations, Identity Providers, and Groups Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `identity_provider_id` (`access-identity-providers-list-scim-user-resources.path.identity_provider_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`access-identity-providers-list-scim-user-resources.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `cf_resource_id` (`access-identity-providers-list-scim-user-resources.query.cf_resource_id`; array of string, optional) — The unique Cloudflare-generated Id of the SCIM User resource; also known as the "Id". Pass once for a single lookup (`?cf_resource_id=A`) or repeat the parameter (`?cf_resource_id=A&cf_resource_id=B`) to look up multiple users in one request, up to 50 values. Mutually exclusive with `idp_resource_id`, `username`, `email`, `name`, `search_contains`, and `search_starts_with`.
  - example: `["bd97ef8d-7986-43e3-9ee0-c25dda33e4b0"]`
- `idp_resource_id` (`access-identity-providers-list-scim-user-resources.query.idp_resource_id`; array of string, optional) — The IdP-generated Id of the SCIM User resource; also known as the "external Id". Pass once for a single lookup (`?idp_resource_id=A`) or repeat the parameter (`?idp_resource_id=A&idp_resource_id=B`) to look up multiple users in one request, up to 50 values. Mutually exclusive with `cf_resource_id`, `username`, `email`, `name`, `search_contains`, and `search_starts_with`.
  - example: `["john_smith_01"]`
- `username` (`access-identity-providers-list-scim-user-resources.query.username`; string, optional) — The username of the SCIM User resource.
  - example: `"John Smith"`
- `email` (`access-identity-providers-list-scim-user-resources.query.email`; string, optional) — The email address of the SCIM User resource.
  - example: `"john.smith@example.com"`
- `name` (`access-identity-providers-list-scim-user-resources.query.name`; string, optional) — The name of the SCIM User resource.
  - example: `"John Smith"`
- `page` (`access-identity-providers-list-scim-user-resources.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-identity-providers-list-scim-user-resources.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `100` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf zero-trust identity-providers scim users list \
    --identity-provider-id <identity-provider-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/identity_providers/$IDENTITY_PROVIDER_ID/scim/users \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const accessUser of client.zeroTrust.identityProviders.scim.users.list(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(accessUser.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.identity_providers.scim.users.list(
    identity_provider_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.IdentityProviders.SCIM.Users.List(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.IdentityProviderSCIMUserListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List SCIM User resources response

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
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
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
  ]
}
```

- `errors` (`access-identity-providers-list-scim-user-resources.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-list-scim-user-resources.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-list-scim-user-resources.response.200.errors.message`; string, required)
  - `documentation_url` (`access-identity-providers-list-scim-user-resources.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-identity-providers-list-scim-user-resources.response.200.errors.source`; object, optional)
    - `pointer` (`access-identity-providers-list-scim-user-resources.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-identity-providers-list-scim-user-resources.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-list-scim-user-resources.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-list-scim-user-resources.response.200.messages.message`; string, required)
  - `documentation_url` (`access-identity-providers-list-scim-user-resources.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-identity-providers-list-scim-user-resources.response.200.messages.source`; object, optional)
    - `pointer` (`access-identity-providers-list-scim-user-resources.response.200.messages.source.pointer`; string, optional)
- `success` (`access-identity-providers-list-scim-user-resources.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-identity-providers-list-scim-user-resources.response.200.result_info`; object, optional)
  - `count` (`access-identity-providers-list-scim-user-resources.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-identity-providers-list-scim-user-resources.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-identity-providers-list-scim-user-resources.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-identity-providers-list-scim-user-resources.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-identity-providers-list-scim-user-resources.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-identity-providers-list-scim-user-resources.response.200.result`; array of object, optional)
  - `active` (`access-identity-providers-list-scim-user-resources.response.200.result.active`; boolean, optional) — Determines the status of the SCIM User resource.
    - example: `true`
  - `displayName` (`access-identity-providers-list-scim-user-resources.response.200.result.displayName`; string, optional) — The name of the SCIM User resource.
    - example: `"John Smith"`
  - `emails` (`access-identity-providers-list-scim-user-resources.response.200.result.emails`; array of object, optional)
    - `primary` (`access-identity-providers-list-scim-user-resources.response.200.result.emails.primary`; boolean, optional) — Indicates if the email address is the primary email belonging to the SCIM User resource.
      - example: `true`
    - `type` (`access-identity-providers-list-scim-user-resources.response.200.result.emails.type`; string, optional) — Indicates the type of the email address.
      - example: `"work"`
    - `value` (`access-identity-providers-list-scim-user-resources.response.200.result.emails.value`; string, optional) — The email address of the SCIM User resource.
      - format: `email` · example: `"john.smith@example.com"`
  - `externalId` (`access-identity-providers-list-scim-user-resources.response.200.result.externalId`; string, optional) — The IdP-generated Id of the SCIM resource.
    - example: `"john_smith"`
  - `id` (`access-identity-providers-list-scim-user-resources.response.200.result.id`; string, optional) — The unique Cloudflare-generated Id of the SCIM resource.
    - example: `"bd97ef8d-7986-43e3-9ee0-c25dda33e4b0"`
  - `meta` (`access-identity-providers-list-scim-user-resources.response.200.result.meta`; object, optional) — The metadata of the SCIM resource.
    - `created` (`access-identity-providers-list-scim-user-resources.response.200.result.meta.created`; string, optional) — The timestamp of when the SCIM resource was created.
      - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
    - `lastModified` (`access-identity-providers-list-scim-user-resources.response.200.result.meta.lastModified`; string, optional) — The timestamp of when the SCIM resource was last modified.
      - format: `date-time` · example: `"2025-01-02T00:00:00Z"`
  - `schemas` (`access-identity-providers-list-scim-user-resources.response.200.result.schemas`; array of string, optional) — The list of URIs which indicate the attributes contained within a SCIM resource.
    - example: `["urn:ietf:params:scim:schemas:core:2.0:User"]`

### 4XX

List SCIM User resources response failure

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

- `errors` (`access-identity-providers-list-scim-user-resources.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-identity-providers-list-scim-user-resources.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-identity-providers-list-scim-user-resources.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-identity-providers-list-scim-user-resources.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/identity-providers/scim/users/methods/list/index.md
