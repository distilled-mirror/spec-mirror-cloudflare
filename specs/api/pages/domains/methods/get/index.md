---
title: "Get a Pages custom domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a Pages custom domain

Path: API Reference › Pages › Domains

`GET /accounts/{account_id}/pages/projects/{project_name}/domains/{domain_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pages/projects/{project_name}/domains/{domain_name}`

Retrieve the configuration and validation status of a custom domain attached to a Cloudflare Pages project.

Accepted token permissions (at least one required): `Pages Metadata Read`, `Pages Read`, `Pages Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `domain_name` (`pages-domains-get-domain.path.domain_name`; string, required) — Fully qualified domain name for the Pages project, such as `example.com`.
  - pattern: `^([a-zA-Z0-9][\-a-zA-Z0-9]*\.)+[\-a-zA-Z0-9]{2,20}$` · example: `"example.com"`
- `project_name` (`pages-domains-get-domain.path.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
  - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
- `account_id` (`pages-domains-get-domain.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf pages domains get <domain-name> \
    --project-name <project-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pages/projects/$PROJECT_NAME/domains/$DOMAIN_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const domain = await client.pages.projects.domains.get('example.com', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  project_name: 'this-is-my-project-01',
});

console.log(domain.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
domain = client.pages.projects.domains.get(
    domain_name="example.com",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    project_name="this-is-my-project-01",
)
print(domain.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/pages"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  domain, err := client.Pages.Projects.Domains.Get(
    context.TODO(),
    "this-is-my-project-01",
    "example.com",
    pages.ProjectDomainGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", domain.ID)
}

```

### Terraform

```terraform
resource "cloudflare_pages_domain" "example_pages_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  project_name = "this-is-my-project-01"
  name = "example.com"
}

# Import an existing cloudflare_pages_domain:
# terraform import cloudflare_pages_domain.example '<account_id>/<project_name>/<domain_name>'

data "cloudflare_pages_domain" "example_pages_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  project_name = "this-is-my-project-01"
  domain_name = "example.com"
}
```

## Responses

### 200

Get domain response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "certificate_authority": "lets_encrypt",
    "created_on": "string",
    "domain_id": "string",
    "id": "string",
    "name": "example.com",
    "status": "initializing",
    "validation_data": {
      "error_message": "string",
      "method": "http",
      "status": "initializing",
      "txt_name": "string",
      "txt_value": "string"
    },
    "verification_data": {
      "error_message": "string",
      "status": "pending"
    },
    "zone_tag": "string"
  }
}
```

- `errors` (`pages-domains-get-domain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-domains-get-domain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-domains-get-domain.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-domains-get-domain.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-domains-get-domain.response.200.errors.source`; object, optional)
    - `pointer` (`pages-domains-get-domain.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-domains-get-domain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-domains-get-domain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-domains-get-domain.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-domains-get-domain.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-domains-get-domain.response.200.messages.source`; object, optional)
    - `pointer` (`pages-domains-get-domain.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-domains-get-domain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-domains-get-domain.response.200.result`; object, required)
  - `certificate_authority` (`pages-domains-get-domain.response.200.result.certificate_authority`; string, required)
    - one of `"google"`, `"lets_encrypt"` · example: `"lets_encrypt"`
  - `created_on` (`pages-domains-get-domain.response.200.result.created_on`; string, required)
  - `domain_id` (`pages-domains-get-domain.response.200.result.domain_id`; string, required)
  - `id` (`pages-domains-get-domain.response.200.result.id`; string, required)
  - `name` (`pages-domains-get-domain.response.200.result.name`; string, required) — Fully qualified domain name for the Pages project, such as `example.com`.
    - pattern: `^([a-zA-Z0-9][\-a-zA-Z0-9]*\.)+[\-a-zA-Z0-9]{2,20}$` · example: `"example.com"`
  - `status` (`pages-domains-get-domain.response.200.result.status`; string, required)
    - one of `"initializing"`, `"pending"`, `"active"`, `"deactivated"`, `"blocked"`, `"error"`
  - `validation_data` (`pages-domains-get-domain.response.200.result.validation_data`; object, required)
    - `method` (`pages-domains-get-domain.response.200.result.validation_data.method`; string, required)
      - one of `"http"`, `"txt"`
    - `status` (`pages-domains-get-domain.response.200.result.validation_data.status`; string, required)
      - one of `"initializing"`, `"pending"`, `"active"`, `"deactivated"`, `"error"`
    - `error_message` (`pages-domains-get-domain.response.200.result.validation_data.error_message`; string, optional)
    - `txt_name` (`pages-domains-get-domain.response.200.result.validation_data.txt_name`; string, optional)
    - `txt_value` (`pages-domains-get-domain.response.200.result.validation_data.txt_value`; string, optional)
  - `verification_data` (`pages-domains-get-domain.response.200.result.verification_data`; object, required)
    - `status` (`pages-domains-get-domain.response.200.result.verification_data.status`; string, required)
      - one of `"pending"`, `"active"`, `"deactivated"`, `"blocked"`, `"error"`
    - `error_message` (`pages-domains-get-domain.response.200.result.verification_data.error_message`; string, optional)
  - `zone_tag` (`pages-domains-get-domain.response.200.result.zone_tag`; string, required)

### 4XX

Get domain response failure.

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

- `errors` (`pages-domains-get-domain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-domains-get-domain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-domains-get-domain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-domains-get-domain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/domains/methods/get/index.md
