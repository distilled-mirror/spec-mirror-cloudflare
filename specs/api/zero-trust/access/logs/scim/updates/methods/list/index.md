---
title: "List Access SCIM update logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Access SCIM update logs

Path: API Reference › Zero Trust › Access › Logs › SCIM › Updates

`GET /accounts/{account_id}/access/logs/scim/updates`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/logs/scim/updates`

Lists Access SCIM update logs that maintain a record of updates made to User and Group resources synced to Cloudflare via the System for Cross-domain Identity Management (SCIM).

Accepted token permissions (at least one required): `Access: SCIM Logs Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-scim-update-logs-list-access-scim-update-logs.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `idp_id` (`access-scim-update-logs-list-access-scim-update-logs.query.idp_id`; array of string, required) — The unique Id of the IdP that has SCIM enabled.
  - example: `["df7e2w5f-02b7-4d9d-af26-8d1988fca630","0194ae2c-efcf-7cfb-8884-055f1a161fa5"]`
- `limit` (`access-scim-update-logs-list-access-scim-update-logs.query.limit`; integer, optional) — The maximum number of update logs to retrieve.
  - default: `20` · example: `10`
- `direction` (`access-scim-update-logs-list-access-scim-update-logs.query.direction`; string, optional) — The chronological order used to sort the logs.
  - one of `"desc"`, `"asc"` · default: `"desc"` · example: `"desc"`
- `since` (`access-scim-update-logs-list-access-scim-update-logs.query.since`; string, optional) — the timestamp of the earliest update log.
  - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
- `until` (`access-scim-update-logs-list-access-scim-update-logs.query.until`; string, optional) — the timestamp of the most-recent update log.
  - format: `date-time` · example: `"2025-01-02T00:00:00Z"`
- `status` (`access-scim-update-logs-list-access-scim-update-logs.query.status`; array of string, optional) — The status of the SCIM request.
  - example: `["FAILURE","SUCCESS"]`
- `resource_type` (`access-scim-update-logs-list-access-scim-update-logs.query.resource_type`; array of string, optional) — The resource type of the SCIM request.
  - example: `["USER","GROUP"]`
- `request_method` (`access-scim-update-logs-list-access-scim-update-logs.query.request_method`; array of string, optional) — The request method of the SCIM request.
  - example: `["DELETE","PATCH"]`
- `resource_user_email` (`access-scim-update-logs-list-access-scim-update-logs.query.resource_user_email`; array of string, optional) — The email address of the SCIM User resource. Pass once for a single lookup (`?resource_user_email=A`) or repeat the parameter (`?resource_user_email=A&resource_user_email=B`) to filter by multiple emails in one request.
  - example: `["john.smith@example.com"]`
- `resource_group_name` (`access-scim-update-logs-list-access-scim-update-logs.query.resource_group_name`; array of string, optional) — The display name of the SCIM Group resource. Pass once for a single lookup (`?resource_group_name=A`) or repeat the parameter (`?resource_group_name=A&resource_group_name=B`) to filter by multiple group names in one request.
  - example: `["ALL_EMPLOYEES"]`
- `cf_resource_id` (`access-scim-update-logs-list-access-scim-update-logs.query.cf_resource_id`; array of string, optional) — The unique Cloudflare-generated Id of the SCIM resource. Pass once for a single lookup (`?cf_resource_id=A`) or repeat the parameter (`?cf_resource_id=A&cf_resource_id=B`) to filter by multiple resources in one request.
  - example: `["bd97ef8d-7986-43e3-9ee0-c25dda33e4b0"]`
- `idp_resource_id` (`access-scim-update-logs-list-access-scim-update-logs.query.idp_resource_id`; array of string, optional) — The IdP-generated Id of the SCIM resource. Pass once for a single lookup (`?idp_resource_id=A`) or repeat the parameter (`?idp_resource_id=A&idp_resource_id=B`) to filter by multiple resources in one request.
  - example: `["all_employees"]`
- `page` (`access-scim-update-logs-list-access-scim-update-logs.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-scim-update-logs-list-access-scim-update-logs.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf zero-trust access logs scim updates list \
    --idp-id <idp-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/logs/scim/updates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "idp_id=$IDP_ID"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const updateListResponse of client.zeroTrust.access.logs.scim.updates.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  idp_id: ['df7e2w5f-02b7-4d9d-af26-8d1988fca630', '0194ae2c-efcf-7cfb-8884-055f1a161fa5'],
})) {
  console.log(updateListResponse.cf_resource_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.logs.scim.updates.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    idp_id=["df7e2w5f-02b7-4d9d-af26-8d1988fca630", "0194ae2c-efcf-7cfb-8884-055f1a161fa5"],
)
page = page.result[0]
print(page.cf_resource_id)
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
  page, err := client.ZeroTrust.Access.Logs.SCIM.Updates.List(context.TODO(), zero_trust.AccessLogSCIMUpdateListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    IdPID: cloudflare.F([]string{"df7e2w5f-02b7-4d9d-af26-8d1988fca630", "0194ae2c-efcf-7cfb-8884-055f1a161fa5"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get Access SCIM update logs response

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
      "cf_resource_id": "bd97ef8d-7986-43e3-9ee0-c25dda33e4b0",
      "error_description": "Invalid JSON body",
      "idp_id": "df7e2w5f-02b7-4d9d-af26-8d1988fca630",
      "idp_resource_id": "all_employees",
      "logged_at": "2014-01-01T05:20:00.12345Z",
      "request_body": "{}}",
      "request_method": "DELETE",
      "resource_group_name": "ALL_EMPLOYEES",
      "resource_type": "GROUP",
      "resource_user_email": "john.smith@example.com",
      "status": "FAILURE"
    }
  ]
}
```

- `errors` (`access-scim-update-logs-list-access-scim-update-logs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-scim-update-logs-list-access-scim-update-logs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-scim-update-logs-list-access-scim-update-logs.response.200.errors.message`; string, required)
  - `documentation_url` (`access-scim-update-logs-list-access-scim-update-logs.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-scim-update-logs-list-access-scim-update-logs.response.200.errors.source`; object, optional)
    - `pointer` (`access-scim-update-logs-list-access-scim-update-logs.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-scim-update-logs-list-access-scim-update-logs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-scim-update-logs-list-access-scim-update-logs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-scim-update-logs-list-access-scim-update-logs.response.200.messages.message`; string, required)
  - `documentation_url` (`access-scim-update-logs-list-access-scim-update-logs.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-scim-update-logs-list-access-scim-update-logs.response.200.messages.source`; object, optional)
    - `pointer` (`access-scim-update-logs-list-access-scim-update-logs.response.200.messages.source.pointer`; string, optional)
- `success` (`access-scim-update-logs-list-access-scim-update-logs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result_info`; object, optional)
  - `count` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result`; array of object, optional)
  - `cf_resource_id` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.cf_resource_id`; string, optional) — The unique Cloudflare-generated Id of the SCIM resource.
    - example: `"bd97ef8d-7986-43e3-9ee0-c25dda33e4b0"`
  - `error_description` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.error_description`; string, optional) — The error message which is generated when the status of the SCIM request is 'FAILURE'.
    - example: `"Invalid JSON body"`
  - `idp_id` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.idp_id`; string, optional) — The unique Id of the IdP that has SCIM enabled.
    - example: `"df7e2w5f-02b7-4d9d-af26-8d1988fca630"`
  - `idp_resource_id` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.idp_resource_id`; string, optional) — The IdP-generated Id of the SCIM resource.
    - example: `"all_employees"`
  - `logged_at` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.logged_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `request_body` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.request_body`; string, optional) — The JSON-encoded string body of the SCIM request.
    - example: `"{}}"`
  - `request_method` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.request_method`; string, optional) — The request method of the SCIM request.
    - example: `"DELETE"`
  - `resource_group_name` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.resource_group_name`; string, optional) — The display name of the SCIM Group resource if it exists.
    - example: `"ALL_EMPLOYEES"`
  - `resource_type` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.resource_type`; string, optional) — The resource type of the SCIM request.
    - example: `"GROUP"`
  - `resource_user_email` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.resource_user_email`; string, optional) — The email address of the SCIM User resource if it exists.
    - format: `email` · example: `"john.smith@example.com"`
  - `status` (`access-scim-update-logs-list-access-scim-update-logs.response.200.result.status`; string, optional) — The status of the SCIM request.
    - example: `"FAILURE"`

### 4XX

Get Access SCIM update logs response failure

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

- `errors` (`access-scim-update-logs-list-access-scim-update-logs.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-scim-update-logs-list-access-scim-update-logs.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-scim-update-logs-list-access-scim-update-logs.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-scim-update-logs-list-access-scim-update-logs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/logs/scim/updates/methods/list/index.md
