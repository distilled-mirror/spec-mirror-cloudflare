---
title: "Create an IdP federation grant"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an IdP federation grant

Path: API Reference › Zero Trust › Identity Providers › Federation Grants

`POST /accounts/{account_id}/access/idp_federation_grants`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/idp_federation_grants`

Creates an IdP federation grant for the specified identity provider, making it
available for federation to other accounts in the same Cloudflare organization.

The account must belong to a Cloudflare organization. One-time pin and
Cloudflare-managed identity providers cannot be federated. An account
can federate at most five identity providers at a time.

Accepted token permissions (at least one required): `Access: Identity Providers Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-idp-federation-grants-create.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `idp_id` (`access-idp-federation-grants-create.idp_id`; string, required) — UID of the identity provider to federate. Must be an existing identity provider in this account. One-time pin and Cloudflare-managed identity providers cannot be federated.
  - format: `uuid` · example: `"a79de439-0e7f-4ebb-8a02-222222222222"`

## Example request

```json
{
  "idp_id": "a79de439-0e7f-4ebb-8a02-222222222222"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust identity-providers federation-grants create \
    --idp-id <idp-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/idp_federation_grants \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"idp_id":"a79de439-0e7f-4ebb-8a02-222222222222"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const IdPFederationGrant = await client.zeroTrust.access.IdPFederationGrants.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  idp_id: 'a79de439-0e7f-4ebb-8a02-222222222222',
});

console.log(IdPFederationGrant.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
idp_federation_grant = client.zero_trust.access.idp_federation_grants.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    idp_id="a79de439-0e7f-4ebb-8a02-222222222222",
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
  IdPFederationGrant, err := client.ZeroTrust.Access.IdPFederationGrants.New(context.TODO(), zero_trust.AccessIdPFederationGrantNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    IdPID: cloudflare.F("a79de439-0e7f-4ebb-8a02-222222222222"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", IdPFederationGrant.ID)
}

```

## Responses

### 201

Create IdP federation grant response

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

- `errors` (`access-idp-federation-grants-create.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-idp-federation-grants-create.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-idp-federation-grants-create.response.201.errors.message`; string, required)
  - `documentation_url` (`access-idp-federation-grants-create.response.201.errors.documentation_url`; string, optional)
  - `source` (`access-idp-federation-grants-create.response.201.errors.source`; object, optional)
    - `pointer` (`access-idp-federation-grants-create.response.201.errors.source.pointer`; string, optional)
- `messages` (`access-idp-federation-grants-create.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-idp-federation-grants-create.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-idp-federation-grants-create.response.201.messages.message`; string, required)
  - `documentation_url` (`access-idp-federation-grants-create.response.201.messages.documentation_url`; string, optional)
  - `source` (`access-idp-federation-grants-create.response.201.messages.source`; object, optional)
    - `pointer` (`access-idp-federation-grants-create.response.201.messages.source.pointer`; string, optional)
- `success` (`access-idp-federation-grants-create.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-idp-federation-grants-create.response.201.result`; object, optional)
  - `created_at` (`access-idp-federation-grants-create.response.201.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`access-idp-federation-grants-create.response.201.result.id`; string, required) — UID of the IdP federation grant.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `idp_id` (`access-idp-federation-grants-create.response.201.result.idp_id`; string, required) — UID of the identity provider being federated.
    - format: `uuid` · example: `"a79de439-0e7f-4ebb-8a02-222222222222"`

### 4XX

Create IdP federation grant response failure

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

- `errors` (`access-idp-federation-grants-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-idp-federation-grants-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-idp-federation-grants-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-idp-federation-grants-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/identity-providers/federation-grants/methods/create/index.md
