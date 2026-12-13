---
title: "Delete an Access application"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an Access application

Path: API Reference › Zero Trust › Access › Applications

`DELETE /{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}`

Deletes an application from Access.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-applications-delete-an-access-application.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `app_id` (`access-applications-delete-an-access-application.path.app_id`; any of, required)
  - any of the following: `access_identifier`, `access_uuid`
- `account_or_zone_id` (`access-applications-delete-an-access-application.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access applications delete <app-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/apps/$APP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const application = await client.zeroTrust.access.applications.delete(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: 'account_id' },
);

console.log(application.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
application = client.zero_trust.access.applications.delete(
    app_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="account_id",
)
print(application.id)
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
  application, err := client.ZeroTrust.Access.Applications.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    zero_trust.AccessApplicationDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", application.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_application" "example_zero_trust_access_application" {
  domain = "test.example.com/admin"
  type = "self_hosted"
  zone_id = "zone_id"
  allow_authenticate_via_warp = true
  allow_iframe = true
  allowed_idps = ["699d98642c564d2e855e9661899b7252"]
  app_launcher_visible = true
  auto_redirect_to_identity = true
  cors_headers = {
    allow_all_headers = true
    allow_all_methods = true
    allow_all_origins = true
    allow_credentials = true
    allowed_headers = ["string"]
    allowed_methods = ["GET"]
    allowed_origins = ["https://example.com"]
    max_age = -1
  }
  custom_deny_message = "custom_deny_message"
  custom_deny_url = "custom_deny_url"
  custom_non_identity_deny_url = "custom_non_identity_deny_url"
  custom_pages = ["699d98642c564d2e855e9661899b7252"]
  destinations = [{
    type = "public"
    uri = "test.example.com/admin"
  }, {
    type = "public"
    uri = "test.anotherexample.com/staff"
  }, {
    cidr = "10.5.0.0/24"
    hostname = "hostname"
    l4_protocol = "tcp"
    port_range = "80-90"
    type = "private"
    vnet_id = "vnet_id"
  }, {
    cidr = "10.5.0.3/32"
    hostname = "hostname"
    l4_protocol = "tcp"
    port_range = "80"
    type = "private"
    vnet_id = "vnet_id"
  }, {
    cidr = "cidr"
    hostname = "hostname"
    l4_protocol = "tcp"
    port_range = "port_range"
    type = "private"
    vnet_id = "vnet_id"
  }]
  enable_binding_cookie = true
  http_only_cookie_attribute = true
  logo_url = "https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"
  name = "Admin Site"
  options_preflight_bypass = true
  path_cookie_attribute = true
  policies = [{
    id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    precedence = 0
  }]
  read_service_tokens_from_header = "Authorization"
  same_site_cookie_attribute = "strict"
  scim_config = {
    idp_uid = "idp_uid"
    remote_uri = "remote_uri"
    authentication = {
      password = "password"
      scheme = "httpbasic"
      user = "user"
    }
    deactivate_on_delete = true
    enabled = true
    mappings = [{
      schema = "urn:ietf:params:scim:schemas:core:2.0:User"
      enabled = true
      filter = "title pr or userType eq \"Intern\""
      operations = {
        create = true
        delete = true
        update = true
      }
      strictness = "strict"
      transform_jsonata = "$merge([$, {\'userName\': $substringBefore($.userName, \'@\') & \'+test@\' & $substringAfter($.userName, \'@\')}])"
    }]
  }
  self_hosted_domains = ["test.example.com/admin", "test.anotherexample.com/staff"]
  service_auth_401_redirect = true
  session_duration = "24h"
  skip_interstitial = true
  tags = ["engineers"]
}

resource "cloudflare_zero_trust_access_application" "infrastructure_application_with_tags" {
  account_id = "account_id"
  name       = "Production SSH"
  type       = "infrastructure"

  target_criteria = [{
    port     = 22
    protocol = "SSH"
    include = {
      target_attributes = {
        hostname = ["web-*"]
      }
      tags = {
        environment = ["production", "staging"]
      }
    }
    require = {
      tags = {
        team = ["engineering"]
      }
    }
    exclude = {
      tags = {
        environment = ["development"]
      }
    }
  }]
}

# Import an existing cloudflare_zero_trust_access_application:
# terraform import cloudflare_zero_trust_access_application.example '<{accounts|zones}/{account_id|zone_id}>/<app_id>'
```

## Responses

### 202

Delete an Access application response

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

- `errors` (`access-applications-delete-an-access-application.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-applications-delete-an-access-application.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-applications-delete-an-access-application.response.202.errors.message`; string, required)
  - `documentation_url` (`access-applications-delete-an-access-application.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-applications-delete-an-access-application.response.202.errors.source`; object, optional)
    - `pointer` (`access-applications-delete-an-access-application.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-applications-delete-an-access-application.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-applications-delete-an-access-application.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-applications-delete-an-access-application.response.202.messages.message`; string, required)
  - `documentation_url` (`access-applications-delete-an-access-application.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-applications-delete-an-access-application.response.202.messages.source`; object, optional)
    - `pointer` (`access-applications-delete-an-access-application.response.202.messages.source.pointer`; string, optional)
- `success` (`access-applications-delete-an-access-application.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-applications-delete-an-access-application.response.202.result`; object, optional)
  - `id` (`access-applications-delete-an-access-application.response.202.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete an Access application response failure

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

- `errors` (`access-applications-delete-an-access-application.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-applications-delete-an-access-application.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-applications-delete-an-access-application.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-applications-delete-an-access-application.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/methods/delete/index.md
