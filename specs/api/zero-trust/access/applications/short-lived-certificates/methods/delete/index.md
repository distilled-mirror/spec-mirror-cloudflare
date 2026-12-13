---
title: "Delete a short-lived certificate CA"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a short-lived certificate CA

Path: API Reference › Zero Trust › Access › Applications › Short Lived Certificates

`DELETE /{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/ca`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/ca`

Deletes a short-lived certificate CA.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `app_id` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.path.app_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_or_zone_id` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access applications short-lived-certificates delete <app-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/apps/$APP_ID/ca \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ca = await client.zeroTrust.access.applications.cas.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: 'account_id' },
);

console.log(ca.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ca = client.zero_trust.access.applications.cas.delete(
    app_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="account_id",
)
print(ca.id)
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
  ca, err := client.ZeroTrust.Access.Applications.CAs.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessApplicationCADeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ca.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_short_lived_certificate" "example_zero_trust_access_short_lived_certificate" {
  app_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  zone_id = "zone_id"
}

# Import an existing cloudflare_zero_trust_access_short_lived_certificate:
# terraform import cloudflare_zero_trust_access_short_lived_certificate.example '<{accounts|zones}/{account_id|zone_id}>/<app_id>'
```

## Responses

### 202

Delete a short-lived certificate CA response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "7eddae4619b50ab1361ba8ae9bd72269a432fea041529ed9"
  }
}
```

- `errors` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.errors.message`; string, required)
  - `documentation_url` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.errors.source`; object, optional)
    - `pointer` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.messages.message`; string, required)
  - `documentation_url` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.messages.source`; object, optional)
    - `pointer` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.messages.source.pointer`; string, optional)
- `success` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.result`; object, optional)
  - `id` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.202.result.id`; string, optional) — The ID of the CA.
    - maxLength: `48` · example: `"7eddae4619b50ab1361ba8ae9bd72269a432fea041529ed9"`

### 4XX

Delete a short-lived certificate CA response failure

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

- `errors` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-short-lived-certificate-c-as-delete-a-short-lived-certificate-ca.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/short-lived-certificates/methods/delete/index.md
