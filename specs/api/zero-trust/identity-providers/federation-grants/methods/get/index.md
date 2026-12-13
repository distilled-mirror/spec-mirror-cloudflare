---
title: "Get an IdP federation grant"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an IdP federation grant

Path: API Reference › Zero Trust › Identity Providers › Federation Grants

`GET /accounts/{account_id}/access/idp_federation_grants/{grant_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/idp_federation_grants/{grant_id}`

Retrieves a single IdP federation grant by its UID.

Accepted token permissions (at least one required): `Access: Identity Providers Write`, `Access: Identity Providers Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`, `Access: Organizations, Identity Providers, and Groups Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-idp-federation-grants-get.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `grant_id` (`access-idp-federation-grants-get.path.grant_id`; string, required) — UID of the IdP federation grant.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust identity-providers federation-grants get <grant-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/idp_federation_grants/$GRANT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const IdPFederationGrant = await client.zeroTrust.access.IdPFederationGrants.get(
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
idp_federation_grant = client.zero_trust.access.idp_federation_grants.get(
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
  IdPFederationGrant, err := client.ZeroTrust.Access.IdPFederationGrants.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    zero_trust.AccessIdPFederationGrantGetParams{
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

### 200

Get IdP federation grant response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2014-01-01T05:20:00.12345Z",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "idp_id": "a79de439-0e7f-4ebb-8a02-222222222222"
  }
}
```

- `errors` (`access-idp-federation-grants-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-idp-federation-grants-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-idp-federation-grants-get.response.200.errors.message`; string, required)
  - `documentation_url` (`access-idp-federation-grants-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-idp-federation-grants-get.response.200.errors.source`; object, optional)
    - `pointer` (`access-idp-federation-grants-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-idp-federation-grants-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-idp-federation-grants-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-idp-federation-grants-get.response.200.messages.message`; string, required)
  - `documentation_url` (`access-idp-federation-grants-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-idp-federation-grants-get.response.200.messages.source`; object, optional)
    - `pointer` (`access-idp-federation-grants-get.response.200.messages.source.pointer`; string, optional)
- `success` (`access-idp-federation-grants-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-idp-federation-grants-get.response.200.result`; object, optional)
  - `created_at` (`access-idp-federation-grants-get.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`access-idp-federation-grants-get.response.200.result.id`; string, required) — UID of the IdP federation grant.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `idp_id` (`access-idp-federation-grants-get.response.200.result.idp_id`; string, required) — UID of the identity provider being federated.
    - format: `uuid` · example: `"a79de439-0e7f-4ebb-8a02-222222222222"`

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

- `errors` (`access-idp-federation-grants-get.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-idp-federation-grants-get.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`access-idp-federation-grants-get.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`access-idp-federation-grants-get.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Get IdP federation grant response failure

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

- `errors` (`access-idp-federation-grants-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-idp-federation-grants-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-idp-federation-grants-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-idp-federation-grants-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/identity-providers/federation-grants/methods/get/index.md
