---
title: "List Pages custom domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Pages custom domains

Path: API Reference › Pages › Domains

`GET /accounts/{account_id}/pages/projects/{project_name}/domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pages/projects/{project_name}/domains`

List the custom domains associated with a Cloudflare Pages project.

Accepted token permissions (at least one required): `Pages Metadata Read`, `Pages Read`, `Pages Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `project_name` (`pages-domains-get-domains.path.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
  - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
- `account_id` (`pages-domains-get-domains.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`pages-domains-get-domains.query.page`; integer, optional) — Page number of custom domains, starting at 1.
  - minimum: `1` · default: `1`
- `per_page` (`pages-domains-get-domains.query.per_page`; integer, optional) — Number of custom domains per page.
  - maximum: `25` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf pages domains list \
    --project-name <project-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pages/projects/$PROJECT_NAME/domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const domainListResponse of client.pages.projects.domains.list('this-is-my-project-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(domainListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.pages.projects.domains.list(
    project_name="this-is-my-project-01",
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
  "github.com/cloudflare/cloudflare-go/pages"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Pages.Projects.Domains.List(
    context.TODO(),
    "this-is-my-project-01",
    pages.ProjectDomainListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_pages_domains" "example_pages_domains" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  project_name = "this-is-my-project-01"
}
```

## Responses

### 200

Get domains response.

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
  ]
}
```

- `errors` (`pages-domains-get-domains.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-domains-get-domains.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-domains-get-domains.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-domains-get-domains.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-domains-get-domains.response.200.errors.source`; object, optional)
    - `pointer` (`pages-domains-get-domains.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-domains-get-domains.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-domains-get-domains.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-domains-get-domains.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-domains-get-domains.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-domains-get-domains.response.200.messages.source`; object, optional)
    - `pointer` (`pages-domains-get-domains.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-domains-get-domains.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-domains-get-domains.response.200.result`; array of object, required)
  - `certificate_authority` (`pages-domains-get-domains.response.200.result.certificate_authority`; string, required)
    - one of `"google"`, `"lets_encrypt"` · example: `"lets_encrypt"`
  - `created_on` (`pages-domains-get-domains.response.200.result.created_on`; string, required)
  - `domain_id` (`pages-domains-get-domains.response.200.result.domain_id`; string, required)
  - `id` (`pages-domains-get-domains.response.200.result.id`; string, required)
  - `name` (`pages-domains-get-domains.response.200.result.name`; string, required) — Fully qualified domain name for the Pages project, such as `example.com`.
    - pattern: `^([a-zA-Z0-9][\-a-zA-Z0-9]*\.)+[\-a-zA-Z0-9]{2,20}$` · example: `"example.com"`
  - `status` (`pages-domains-get-domains.response.200.result.status`; string, required)
    - one of `"initializing"`, `"pending"`, `"active"`, `"deactivated"`, `"blocked"`, `"error"`
  - `validation_data` (`pages-domains-get-domains.response.200.result.validation_data`; object, required)
    - `method` (`pages-domains-get-domains.response.200.result.validation_data.method`; string, required)
      - one of `"http"`, `"txt"`
    - `status` (`pages-domains-get-domains.response.200.result.validation_data.status`; string, required)
      - one of `"initializing"`, `"pending"`, `"active"`, `"deactivated"`, `"error"`
    - `error_message` (`pages-domains-get-domains.response.200.result.validation_data.error_message`; string, optional)
    - `txt_name` (`pages-domains-get-domains.response.200.result.validation_data.txt_name`; string, optional)
    - `txt_value` (`pages-domains-get-domains.response.200.result.validation_data.txt_value`; string, optional)
  - `verification_data` (`pages-domains-get-domains.response.200.result.verification_data`; object, required)
    - `status` (`pages-domains-get-domains.response.200.result.verification_data.status`; string, required)
      - one of `"pending"`, `"active"`, `"deactivated"`, `"blocked"`, `"error"`
    - `error_message` (`pages-domains-get-domains.response.200.result.verification_data.error_message`; string, optional)
  - `zone_tag` (`pages-domains-get-domains.response.200.result.zone_tag`; string, required)
- `result_info` (`pages-domains-get-domains.response.200.result_info`; object, optional)
  - `count` (`pages-domains-get-domains.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`pages-domains-get-domains.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`pages-domains-get-domains.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`pages-domains-get-domains.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`pages-domains-get-domains.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Get domains response failure.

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

- `errors` (`pages-domains-get-domains.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-domains-get-domains.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-domains-get-domains.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-domains-get-domains.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/domains/methods/list/index.md
