---
title: "Delete an IdP federation grant"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an IdP federation grant

Path: API Reference › Zero Trust › Identity Providers › Federation Grants

`DELETE /accounts/{account_id}/access/idp_federation_grants/{grant_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/idp_federation_grants/{grant_id}`

Deletes an IdP federation grant. The identity provider remains in the account,
but it is no longer available for federation to other accounts.

Accepted token permissions (at least one required): `Access: Identity Providers Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-idp-federation-grants-delete.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `grant_id` (`access-idp-federation-grants-delete.path.grant_id`; string, required) — UID of the IdP federation grant.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust identity-providers federation-grants delete <grant-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/idp_federation_grants/$GRANT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const IdPFederationGrant = await client.zeroTrust.access.IdPFederationGrants.delete(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(IdPFederationGrant.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
idp_federation_grant = client.zero_trust.access.idp_federation_grants.delete(
    grant_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(idp_federation_grant.id)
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
  IdPFederationGrant, err := client.ZeroTrust.Access.IdPFederationGrants.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    zero_trust.AccessIdPFederationGrantDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", IdPFederationGrant.ID)
}

```

## Responses

### 202

Delete IdP federation grant response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`access-idp-federation-grants-delete.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-idp-federation-grants-delete.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-idp-federation-grants-delete.response.202.errors.message`; string, required)
  - `documentation_url` (`access-idp-federation-grants-delete.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-idp-federation-grants-delete.response.202.errors.source`; object, optional)
    - `pointer` (`access-idp-federation-grants-delete.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-idp-federation-grants-delete.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-idp-federation-grants-delete.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-idp-federation-grants-delete.response.202.messages.message`; string, required)
  - `documentation_url` (`access-idp-federation-grants-delete.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-idp-federation-grants-delete.response.202.messages.source`; object, optional)
    - `pointer` (`access-idp-federation-grants-delete.response.202.messages.source.pointer`; string, optional)
- `success` (`access-idp-federation-grants-delete.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-idp-federation-grants-delete.response.202.result`; object, optional)
  - `id` (`access-idp-federation-grants-delete.response.202.result.id`; string, optional) — UID of the deleted IdP federation grant.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 404

IdP federation grant does not exist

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

- `errors` (`access-idp-federation-grants-delete.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-idp-federation-grants-delete.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`access-idp-federation-grants-delete.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`access-idp-federation-grants-delete.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Delete IdP federation grant response failure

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

- `errors` (`access-idp-federation-grants-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-idp-federation-grants-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-idp-federation-grants-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-idp-federation-grants-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/identity-providers/federation-grants/methods/delete/index.md
