---
title: "Create D1 Database"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create D1 Database

Path: API Reference › D1

`POST /accounts/{account_id}/d1/database`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database`

Create a new D1 database in your account.

Accepted token permissions (at least one required): `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-create-database.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`d1-create-database.name`; string, required) — D1 database name.
  - pattern: `^[a-zA-Z0-9][a-zA-Z0-9_-]*$` · example: `"my-database"`
- `jurisdiction` (`d1-create-database.jurisdiction`; string, optional) — Specify the location to restrict the D1 database to run and store data. If this option is present, the location hint is ignored.
  - one of `"eu"`, `"fedramp"`, `"us"` · example: `"eu"`
- `primary_location_hint` (`d1-create-database.primary_location_hint`; string, optional) — Specify the region to create the D1 primary, if available. If this option is omitted, the D1 will be created as close as possible to the current user.
  - one of `"wnam"`, `"enam"`, `"weur"`, `"eeur"`, `"apac"`, `"oc"` · example: `"wnam"`
- `read_replication` (`d1-create-database.read_replication`; object, optional) — Configuration for D1 read replication.
  - `mode` (`d1-create-database.read_replication.mode`; string, required) — The read replication mode for the database. Use 'auto' to create replicas and allow D1 automatically place them around the world, or 'disabled' to not use any database replicas (it can take a few hours for all replicas to be deleted).
    - one of `"auto"`, `"disabled"` · example: `"auto"`

## Example request

```json
{
  "jurisdiction": "eu",
  "name": "my-database",
  "primary_location_hint": "wnam",
  "read_replication": {
    "mode": "auto"
  }
}
```

## Code samples

### cf CLI

```cf
cf d1 create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"my-database"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const d1 = await client.d1.database.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'my-database',
});

console.log(d1.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
d1 = client.d1.database.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="my-database",
)
print(d1.uuid)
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
  d1, err := client.D1.Database.New(context.TODO(), d1.DatabaseNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("my-database"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", d1.UUID)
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

Returns the created D1 database's metadata

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2022-11-15T18:25:44.442097Z",
    "file_size": 12,
    "jurisdiction": "eu",
    "name": "my-database",
    "num_tables": 12,
    "read_replication": {
      "mode": "auto"
    },
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "version": "production"
  }
}
```

- `errors` (`d1-create-database.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-create-database.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-create-database.response.200.errors.message`; string, required)
- `messages` (`d1-create-database.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-create-database.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-create-database.response.200.messages.message`; string, required)
- `success` (`d1-create-database.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-create-database.response.200.result`; object, required) — The details of the D1 database.
  - `created_at` (`d1-create-database.response.200.result.created_at`; string, optional) — Specifies the timestamp the resource was created as an ISO8601 string.
    - format: `date-time` · example: `"2022-11-15T18:25:44.442097Z"`
  - `file_size` (`d1-create-database.response.200.result.file_size`; number, optional) — The D1 database's size, in bytes.
    - example: `12`
  - `jurisdiction` (`d1-create-database.response.200.result.jurisdiction`; string, optional, nullable) — Specify the location to restrict the D1 database to run and store data. If this option is present, the location hint is ignored.
    - one of `"eu"`, `"fedramp"`, `"us"` · example: `"eu"`
  - `name` (`d1-create-database.response.200.result.name`; string, optional) — D1 database name.
    - pattern: `^[a-zA-Z0-9][a-zA-Z0-9_-]*$` · example: `"my-database"`
  - `num_tables` (`d1-create-database.response.200.result.num_tables`; number, optional, deprecated) — The number of tables in the D1 database. This count is no longer accurate and should not be relied upon.
    - example: `12`
  - `read_replication` (`d1-create-database.response.200.result.read_replication`; object, optional) — Configuration for D1 read replication.
    - `mode` (`d1-create-database.response.200.result.read_replication.mode`; string, required) — The read replication mode for the database. Mode 'auto' denotes that D1 creates replicas and automatically places them around the world. Mode 'disabled' denotes that no database replicas are used.
      - one of `"auto"`, `"disabled"` · example: `"auto"`
  - `uuid` (`d1-create-database.response.200.result.uuid`; string, optional) — D1 database identifier (UUID).
    - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`
  - `version` (`d1-create-database.response.200.result.version`; string, optional)
    - pattern: `^(alpha|beta|production)$` · example: `"production"`

### 4XX

Database details response failure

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

- `errors` (`d1-create-database.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-create-database.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-create-database.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-create-database.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/methods/create/index.md
