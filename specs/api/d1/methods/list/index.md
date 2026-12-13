---
title: "List D1 Databases"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List D1 Databases

Path: API Reference › D1

`GET /accounts/{account_id}/d1/database`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database`

List D1 databases in your account.

Accepted token permissions (at least one required): `D1 Metadata Read`, `AI Search Index Engine`, `D1 Read`, `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-list-databases.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `name` (`d1-list-databases.query.name`; string, optional) — a database name to search for.
- `page` (`d1-list-databases.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`d1-list-databases.query.per_page`; number, optional) — Number of items per page.
  - maximum: `10000` · minimum: `10` · default: `1000`
- `fields` (`d1-list-databases.query.fields`; array of string, optional) — Comma-separated list of fields to include for each database. When omitted, every field except `recommendation_count` is returned.
  - example: `["uuid","name","recommendation_count"]`

## Code samples

### cf CLI

```cf
cf d1 list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const databaseListResponse of client.d1.database.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(databaseListResponse.uuid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.d1.database.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.uuid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/d1"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.D1.Database.List(context.TODO(), d1.DatabaseListParams{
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
data "cloudflare_d1_database" "example_d1_database" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  fields = ["uuid"]
}

data "cloudflare_d1_databases" "example_d1_databases" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "name"
}
```

## Responses

### 200

List D1 databases response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created_at": "2022-11-15T18:25:44.442097Z",
      "file_size": 12,
      "jurisdiction": "eu",
      "name": "my-database",
      "num_tables": 12,
      "recommendation_count": 2,
      "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "version": "production"
    }
  ],
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`d1-list-databases.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-list-databases.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-list-databases.response.200.errors.message`; string, required)
- `messages` (`d1-list-databases.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-list-databases.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-list-databases.response.200.messages.message`; string, required)
- `success` (`d1-list-databases.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-list-databases.response.200.result`; array of object, required)
  - `created_at` (`d1-list-databases.response.200.result.created_at`; string, optional) — Specifies the timestamp the resource was created as an ISO8601 string.
    - format: `date-time` · example: `"2022-11-15T18:25:44.442097Z"`
  - `file_size` (`d1-list-databases.response.200.result.file_size`; number, optional) — The D1 database's size, in bytes.
    - example: `12`
  - `jurisdiction` (`d1-list-databases.response.200.result.jurisdiction`; string, optional, nullable) — Specify the location to restrict the D1 database to run and store data. If this option is present, the location hint is ignored.
    - one of `"eu"`, `"fedramp"`, `"us"` · example: `"eu"`
  - `name` (`d1-list-databases.response.200.result.name`; string, optional) — D1 database name.
    - pattern: `^[a-zA-Z0-9][a-zA-Z0-9_-]*$` · example: `"my-database"`
  - `num_tables` (`d1-list-databases.response.200.result.num_tables`; number, optional, deprecated) — The number of tables in the D1 database. This count is no longer accurate and should not be relied upon.
    - example: `12`
  - `recommendation_count` (`d1-list-databases.response.200.result.recommendation_count`; integer, optional) — Number of current index recommendations for the database. To list them, use `GET /accounts/{account_id}/d1/insights/recommendations?database_id={database_id}`. Only returned when requested with `fields`. Left out of every database when D1 Insights is turned off for the account, or when the count is unavailable, so a missing value means unknown, not `0`.
    - minimum: `0` · example: `2`
  - `uuid` (`d1-list-databases.response.200.result.uuid`; string, optional) — D1 database identifier (UUID).
    - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
  - `version` (`d1-list-databases.response.200.result.version`; string, optional)
    - pattern: `^(alpha|beta|production)$` · example: `"production"`
- `result_info` (`d1-list-databases.response.200.result_info`; object, optional)
  - `count` (`d1-list-databases.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`d1-list-databases.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`d1-list-databases.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`d1-list-databases.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List D1 databases response failure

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

- `errors` (`d1-list-databases.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-list-databases.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-list-databases.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-list-databases.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/methods/list/index.md
