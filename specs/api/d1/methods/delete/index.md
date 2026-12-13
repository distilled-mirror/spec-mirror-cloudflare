---
title: "Delete D1 Database"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete D1 Database

Path: API Reference › D1

`DELETE /accounts/{account_id}/d1/database/{database_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database/{database_id}`

Delete a D1 database.

Accepted token permissions (at least one required): `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-delete-database.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `database_id` (`d1-delete-database.path.database_id`; string, required) — D1 database identifier (UUID).
  - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`

## Code samples

### cf CLI

```cf
cf d1 delete <database-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database/$DATABASE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const database = await client.d1.database.delete('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(database);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
database = client.d1.database.delete(
    database_id="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(database)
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
  database, err := client.D1.Database.Delete(
    context.TODO(),
    "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    d1.DatabaseDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", database)
}

```

### Terraform

```terraform
resource "cloudflare_d1_database" "example_d1_database" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "my-database"
  jurisdiction = "eu"
  primary_location_hint = "wnam"
  read_replication = {
    mode = "auto"
  }
}

# Import an existing cloudflare_d1_database:
# terraform import cloudflare_d1_database.example '<account_id>/<database_id>'
```

## Responses

### 200

Delete D1 database response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": null
}
```

- `errors` (`d1-delete-database.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-delete-database.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-delete-database.response.200.errors.message`; string, required)
- `messages` (`d1-delete-database.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-delete-database.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-delete-database.response.200.messages.message`; string, required)
- `success` (`d1-delete-database.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-delete-database.response.200.result`; object, required, nullable)
  - one of `null`

### 4XX

Delete D1 database response failure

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

- `errors` (`d1-delete-database.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-delete-database.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-delete-database.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-delete-database.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/methods/delete/index.md
