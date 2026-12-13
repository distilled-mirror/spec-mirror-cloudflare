---
title: "Delete an Access identity provider"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an Access identity provider

Path: API Reference › Zero Trust › Identity Providers

`DELETE /{account_or_zone}/{account_or_zone_id}/access/identity_providers/{identity_provider_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/identity_providers/{identity_provider_id}`

Deletes an identity provider from Access.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-identity-providers-delete-an-access-identity-provider.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `identity_provider_id` (`access-identity-providers-delete-an-access-identity-provider.path.identity_provider_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_or_zone_id` (`access-identity-providers-delete-an-access-identity-provider.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust identity-providers delete <identity-provider-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/identity_providers/$IDENTITY_PROVIDER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const identityProvider = await client.zeroTrust.identityProviders.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: 'account_id' },
);

console.log(identityProvider.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
identity_provider = client.zero_trust.identity_providers.delete(
    identity_provider_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="account_id",
)
print(identity_provider.id)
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
  identityProvider, err := client.ZeroTrust.IdentityProviders.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.IdentityProviderDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", identityProvider.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_identity_provider" "example_zero_trust_access_identity_provider" {
  config = {
    claims = ["email_verified", "preferred_username", "custom_claim_name"]
    client_id = "<your client id>"
    client_secret = "<your client secret>"
    conditional_access_enabled = true
    directory_id = "<your azure directory uuid>"
    email_claim_name = "custom_claim_name"
    prompt = "login"
    support_groups = true
  }
  name = "Widget Corps IDP"
  type = "onetimepin"
  zone_id = "zone_id"
  saml_certificate_set_id = "c409ef44-e72c-41c8-8c0b-278c8a6f4fd8"
  scim_config = {
    enabled = true
    identity_update_behavior = "automatic"
    seat_deprovision = true
    user_deprovision = true
  }
}

# Import an existing cloudflare_zero_trust_access_identity_provider:
# terraform import cloudflare_zero_trust_access_identity_provider.example '<{accounts|zones}/{account_id|zone_id}>/<identity_provider_id>'
```

## Responses

### 202

Delete an Access identity provider response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-identity-providers-delete-an-access-identity-provider.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-delete-an-access-identity-provider.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-delete-an-access-identity-provider.response.202.errors.message`; string, required)
  - `documentation_url` (`access-identity-providers-delete-an-access-identity-provider.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-identity-providers-delete-an-access-identity-provider.response.202.errors.source`; object, optional)
    - `pointer` (`access-identity-providers-delete-an-access-identity-provider.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-identity-providers-delete-an-access-identity-provider.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-delete-an-access-identity-provider.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-delete-an-access-identity-provider.response.202.messages.message`; string, required)
  - `documentation_url` (`access-identity-providers-delete-an-access-identity-provider.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-identity-providers-delete-an-access-identity-provider.response.202.messages.source`; object, optional)
    - `pointer` (`access-identity-providers-delete-an-access-identity-provider.response.202.messages.source.pointer`; string, optional)
- `success` (`access-identity-providers-delete-an-access-identity-provider.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-identity-providers-delete-an-access-identity-provider.response.202.result`; object, optional)
  - `id` (`access-identity-providers-delete-an-access-identity-provider.response.202.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete an Access identity provider response failure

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

- `errors` (`access-identity-providers-delete-an-access-identity-provider.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-identity-providers-delete-an-access-identity-provider.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-identity-providers-delete-an-access-identity-provider.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-identity-providers-delete-an-access-identity-provider.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/identity-providers/methods/delete/index.md
