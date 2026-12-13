---
title: "List applications"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List applications

Path: API Reference › Accounts › Applications

`GET /accounts/{account_id}/resource-library/applications`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/resource-library/applications`

List the applications available to an account, both the applications Cloudflare
curates and the custom applications the account has defined.

Results are paginated. Page with `cursor` so that applications added or removed
between requests do not make other results repeat or go missing; `offset` paging can
repeat or miss results when the list changes between requests. Use `filter` and
`search` to narrow the list, `order_by` to sort it, and `fields` to reduce each result
to only the properties you need.
Use `lookup` to find complete application names mentioned in a rule sentence,
ignoring case. Lookup does not correct misspellings. It ranks matches by
relevance and uses the same filters, fields, and pagination as listing.
`lookup` cannot be combined with `search`.

Invalid UTF-8 or a NUL character (U+0000) in any query parameter name or value
returns `400`, and so does a query string that does not parse, such as an
unencoded `;` or a `%` not followed by two hex digits.

The authenticated principal must have access to the account identified by
`account_id`.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`, `Resource Library Read`, `Resource Library Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getResourceLibraryApplications.path.account_id`; string, required) — Account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `filter` (`getResourceLibraryApplications.query.filter`; string, optional) — Filter applications using `key:value` format. Supported filter keys: - `name`: application name (for example, `name:HR`). - `id`: application ID (for example, `id:498`). - `human_id`: human-readable ID (for example, `human_id:HR`). - `hostname`: hostname or support domain (for example, `hostname:portal.example.com`). - `source`: application source name (for example, `source:cloudflare`). - `ip_subnet`: CIDR containment; returns applications where a stored subnet contains the search value (for example, `ip_subnet:10.0.1.5/32` matches `10.0.0.0/16`). - `category_id`: category ID (for example, `category_id:12`). - `category_name`: category name (for example, `category_name:HR`). - `supported`: supported Cloudflare product. Values: `GATEWAY`, `ACCESS`, `CASB`. - `review_status`: account-specific Gateway review status. Values: `approved`, `unapproved`, `in_review`, `unreviewed`. - `tag`: a tag the account set on the application. `tag:vc` matches the key-only tag `vc`, and `tag:env=prod` matches the key `env` with exactly the value `prod`. The key ends at the first `=`, and matching is case-sensitive. Repeat `tag` to require several tags: an application must carry all of them. At most 25 `tag` filters. Available only to accounts with application tags enabled; for other accounts `tag` is an unknown key. The API gateway refuses a request URL longer than about 25 KB with `431`, so many long `tag` filters may not fit in one request.
  - example: `"name:HR"`
- `limit` (`getResourceLibraryApplications.query.limit`; integer, optional) — Number of results to return. Defaults to 25; values are clamped to 1–250.
  - default: `25`
- `offset` (`getResourceLibraryApplications.query.offset`; integer, optional) — Number of results to skip. Defaults to 0; negative values are clamped to 0. Ignored when `cursor` is provided.
  - default: `0`
- `cursor` (`getResourceLibraryApplications.query.cursor`; string, optional) — Opaque value from `result_info.cursor` of the previous response. Returns the results that follow it. Send the same `filter`, `search`, `lookup`, and `order_by` values as the request that returned it; `limit` and `fields` may change. An empty value is the same as no cursor. A modified cursor, or one used with different values, returns `400`.
- `order_by` (`getResourceLibraryApplications.query.order_by`; string, optional) — Order results using field:direction format. Supported fields are name, id, human_id, category_id, application_type, application_confidence_score, and gen_ai_score. Supported directions are asc and desc. name and application_type ignore the case of the letters A to Z, and ties sort by id. Ignored when search is provided; results are ranked by relevance instead. Also ignored when lookup is provided.
  - example: `"name:asc"`
- `search` (`getResourceLibraryApplications.query.search`; string, optional) — Fuzzy search across application name and hostnames. Results are ranked by relevance. Must be between 2 and 200 characters. Can be combined with filter parameters.
  - maxLength: `200` · minLength: `2` · example: `"MyNewApp"`
- `lookup` (`getResourceLibraryApplications.query.lookup`; string, optional) — Find complete, case-insensitive application name mentions in a phrase or rule sentence. Misspelled names do not match. Returns matching applications ranked by relevance. Must be between 2 and 1000 characters, with no control characters other than tab and line breaks. Uses the same filters, fields, and pagination as listing. `search` cannot be combined with lookup. Results are ranked by relevance, so `order_by` is ignored. To keep the text out of URLs, send it to `POST .../applications/lookup` instead.
  - maxLength: `1000` · minLength: `2` · example: `"block access to Google Chat"`
- `fields` (`getResourceLibraryApplications.query.fields`; string, optional) — Return only the listed properties on each application, as a comma-separated list. Use this to keep responses small when you only need part of each application, for example populating a picker with `fields=id,name` instead of downloading every hostname and IP subnet. Omit this parameter to receive the full application object, including when lookup is used. `id` is always returned. Selectable properties: `id`, `name`, `human_id`, `version`, `hostnames`, `support_domains`, `ip_subnets`, `port_protocols`, `supported`, `gen_ai_score`, `application_confidence_score`, `created_at`, `updated_at`, `review_status`. Unknown or empty property names return `400`.
  - example: `"id,name"`

## Code samples

### cf CLI

```cf
cf accounts applications list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/resource-library/applications \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const applicationListResponse of client.zeroTrust.resourceLibrary.applications.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(applicationListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.resource_library.applications.list(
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
  page, err := client.ZeroTrust.ResourceLibrary.Applications.List(context.TODO(), zero_trust.ResourceLibraryApplicationListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_resource_library_application" "example_zero_trust_resource_library_application" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = 498
}

data "cloudflare_zero_trust_resource_library_applications" "example_zero_trust_resource_library_applications" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  fields = "fields"
  filter = "filter"
  lookup = "xx"
  order_by = "order_by"
  search = "xx"
}
```

## Responses

### 200

Get the application response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 10,
    "cursor": "string",
    "page": 0,
    "per_page": 25,
    "total_count": 2000,
    "total_pages": 80
  },
  "result": [
    {
      "application_confidence_score": 0.92,
      "application_score_composition": {
        "categories": [
          {
            "confidence": 0.95,
            "name": "Security"
          }
        ],
        "plan": "free"
      },
      "application_source": "cloudflare",
      "application_type": "Human Resources",
      "application_type_description": "Applications used to manage employees and workforce tools.",
      "category_id": 12,
      "created_at": "2025-01-01T00:00:00Z",
      "gen_ai_score": 1.5,
      "hostnames": [
        "example.com",
        "foo.com"
      ],
      "human_id": "HR",
      "id": 498,
      "ip_subnets": [
        "192.168.1.0/24",
        "2001:db8::/48"
      ],
      "name": "HR",
      "port_protocols": [
        "tcp/443",
        "udp/10000-20000"
      ],
      "review_status": "approved",
      "support_domains": [
        "example.com",
        "foo.com"
      ],
      "supported": [
        "GATEWAY",
        "ACCESS"
      ],
      "updated_at": "2025-01-01T00:00:00Z",
      "version": "2025-01-01T00:00:00Z"
    }
  ]
}
```

- `errors` (`getResourceLibraryApplications.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getResourceLibraryApplications.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getResourceLibraryApplications.response.200.errors.message`; string, required)
  - `documentation_url` (`getResourceLibraryApplications.response.200.errors.documentation_url`; string, optional)
  - `source` (`getResourceLibraryApplications.response.200.errors.source`; object, optional)
    - `pointer` (`getResourceLibraryApplications.response.200.errors.source.pointer`; string, optional)
- `messages` (`getResourceLibraryApplications.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getResourceLibraryApplications.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getResourceLibraryApplications.response.200.messages.message`; string, required)
  - `documentation_url` (`getResourceLibraryApplications.response.200.messages.documentation_url`; string, optional)
  - `source` (`getResourceLibraryApplications.response.200.messages.source`; object, optional)
    - `pointer` (`getResourceLibraryApplications.response.200.messages.source.pointer`; string, optional)
- `success` (`getResourceLibraryApplications.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`getResourceLibraryApplications.response.200.result_info`; object, optional)
  - `count` (`getResourceLibraryApplications.response.200.result_info.count`; number, optional) — Returns the number of results in this response.
    - example: `10`
  - `cursor` (`getResourceLibraryApplications.response.200.result_info.cursor`; string, optional) — Returns an opaque cursor for the next page when more results follow. Send it as the `cursor` query parameter. Omitted on the last page.
  - `page` (`getResourceLibraryApplications.response.200.result_info.page`; number, optional) — Returns the zero-based result offset, not a page number. Returns 0 when the request used a cursor.
    - example: `0`
  - `per_page` (`getResourceLibraryApplications.response.200.result_info.per_page`; number, optional) — Returns the effective `limit` for this response.
    - example: `25`
  - `total_count` (`getResourceLibraryApplications.response.200.result_info.total_count`; number, optional) — Returns the number of results matching the request before pagination.
    - example: `2000`
  - `total_pages` (`getResourceLibraryApplications.response.200.result_info.total_pages`; number, optional) — Returns the number of pages at the effective `limit`, including 0 when there are no matches.
    - example: `80`
- `result` (`getResourceLibraryApplications.response.200.result`; array of object, optional) — Returns the list of applications.
  - `id` (`getResourceLibraryApplications.response.200.result.id`; integer, required) — Numeric identifier for the application.
    - format: `int64` · maximum: `4294967295` · minimum: `0` · example: `498`
  - `application_confidence_score` (`getResourceLibraryApplications.response.200.result.application_confidence_score`; number, optional) — Confidence score for the application. Returns -1 when no score is available.
    - format: `float` · example: `0.92`
  - `application_score_composition` (`getResourceLibraryApplications.response.200.result.application_score_composition`; object, optional, nullable) — Returns the score composition breakdown for the application.
    - example: `{"categories":[{"confidence":0.95,"name":"Security"}],"plan":"free"}`
  - `application_source` (`getResourceLibraryApplications.response.200.result.application_source`; string, optional) — Returns the application source.
    - example: `"cloudflare"`
  - `application_type` (`getResourceLibraryApplications.response.200.result.application_type`; string, optional) — Returns the application type.
    - example: `"Human Resources"`
  - `application_type_description` (`getResourceLibraryApplications.response.200.result.application_type_description`; string, optional) — Returns the application type description.
    - example: `"Applications used to manage employees and workforce tools."`
  - `category_id` (`getResourceLibraryApplications.response.200.result.category_id`; integer, optional) — Numeric identifier for an application category.
    - format: `int64` · maximum: `4294967295` · minimum: `1` · example: `12`
  - `created_at` (`getResourceLibraryApplications.response.200.result.created_at`; string, optional) — Returns the application creation time.
    - example: `"2025-01-01T00:00:00Z"`
  - `gen_ai_score` (`getResourceLibraryApplications.response.200.result.gen_ai_score`; number, optional) — GenAI score for the application. Returns -1 when no score is available.
    - format: `float` · example: `1.5`
  - `hostnames` (`getResourceLibraryApplications.response.200.result.hostnames`; array of string, optional) — Hostnames matched by the application.
    - example: `["example.com","foo.com"]`
  - `human_id` (`getResourceLibraryApplications.response.200.result.human_id`; string, optional) — Human-readable identifier for the application.
    - example: `"HR"`
  - `ip_subnets` (`getResourceLibraryApplications.response.200.result.ip_subnets`; array of string, optional) — IP subnets for this application. Custom application create and update requests accept IPv4 prefix lengths /8 through /32 and IPv6 prefix lengths /32 through /128.
    - example: `["192.168.1.0/24","2001:db8::/48"]`
  - `name` (`getResourceLibraryApplications.response.200.result.name`; string, optional) — Application name.
    - example: `"HR"`
  - `port_protocols` (`getResourceLibraryApplications.response.200.result.port_protocols`; array of string, optional) — Ports matched by the application, in `protocol/port` or inclusive `protocol/start-end` format (for example, `tcp/443` or `udp/10000-20000`). TCP and UDP ports must be between 0 and 65535.
    - example: `["tcp/443","udp/10000-20000"]`
  - `review_status` (`getResourceLibraryApplications.response.200.result.review_status`; string, optional) — The account-specific Gateway review status. Applications with no assigned review status are returned as `unreviewed`.
    - one of `"approved"`, `"unapproved"`, `"in_review"`, `"unreviewed"`
  - `support_domains` (`getResourceLibraryApplications.response.200.result.support_domains`; array of string, optional) — Support domains matched by the application.
    - example: `["example.com","foo.com"]`
  - `supported` (`getResourceLibraryApplications.response.200.result.supported`; array of string, optional) — Cloudflare products that support this application.
    - one of `"GATEWAY"`, `"ACCESS"`, `"CASB"` · example: `["GATEWAY","ACCESS"]`
  - `updated_at` (`getResourceLibraryApplications.response.200.result.updated_at`; string, optional) — Returns the application update time.
    - example: `"2025-01-01T00:00:00Z"`
  - `version` (`getResourceLibraryApplications.response.200.result.version`; string, optional) — Returns the application version.
    - example: `"2025-01-01T00:00:00Z"`

### 403

The authenticated principal does not have access to the requested account.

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

- `errors` (`getResourceLibraryApplications.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryApplications.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryApplications.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryApplications.response.403.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 502

Application review statuses could not be retrieved.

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

- `errors` (`getResourceLibraryApplications.response.502.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryApplications.response.502.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryApplications.response.502.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryApplications.response.502.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 503

Application review statuses were requested but are not available, or a cursor was sent while cursor pagination is not available.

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

- `errors` (`getResourceLibraryApplications.response.503.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryApplications.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryApplications.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryApplications.response.503.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Get application response failure.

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

- `errors` (`getResourceLibraryApplications.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryApplications.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryApplications.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryApplications.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/applications/methods/list/index.md
