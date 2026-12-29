---
title: "Create Hyperdrive"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Hyperdrive

Path: API Reference › Hyperdrive

`POST /accounts/{account_id}/hyperdrive/configs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/hyperdrive/configs`

Creates and returns a new Hyperdrive configuration. For a PlanetScale integration, the Cloudflare account must already be linked to PlanetScale in the Hyperdrive dashboard.

Accepted token permissions (at least one required): `Hyperdrive Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`create-hyperdrive.path.account_id`; string, required) — The Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Every option has:

- `name` (`<option>.name`; string, required) — The name of the Hyperdrive configuration. Used to identify the configuration in the Cloudflare dashboard and API.
  - maxLength: `2048` · example: `"example-hyperdrive"`
- `caching` (`<option>.caching`; hyperdrive\_hyperdrive-caching-create, optional)
  - any of the following: `hyperdrive_hyperdrive-caching-create-disabled`, `hyperdrive_hyperdrive-caching-create-enabled`
- `mtls` (`<option>.mtls`; object, optional) — mTLS configuration for the origin connection. Cannot be used with VPC Service origins; TLS must be managed on the VPC Service.
  - `ca_certificate_id` (`<option>.mtls.ca_certificate_id`; string, optional) — Define CA certificate ID obtained after uploading CA cert.
    - example: `"00000000-0000-0000-0000-0000000000"`
  - `mtls_certificate_id` (`<option>.mtls.mtls_certificate_id`; string, optional) — Define mTLS certificate ID obtained after uploading client cert.
    - example: `"00000000-0000-0000-0000-0000000000"`
  - `sslmode` (`<option>.mtls.sslmode`; string, optional) — PostgreSQL accepts `require`, `verify-ca`, and `verify-full`. MySQL accepts `REQUIRED`, `VERIFY_CA`, and `VERIFY_IDENTITY`. The verify modes require a CA certificate; the require modes cannot be used with a CA certificate.
    - example: `"verify-full"`
- `origin_connection_limit` (`<option>.origin_connection_limit`; integer, optional) — The (soft) maximum number of connections the Hyperdrive is allowed to make to the origin database. Maximum allowed: 20 for free tier accounts, 100 for paid tier accounts. If not specified, defaults to 20 for free tier and 60 for paid tier. Certain Cloudflare-managed origins may be permitted a higher limit. Contact Cloudflare if you need a higher limit.
  - minimum: `5` · example: `60`
- `startup_options` (`<option>.startup_options`; map of string, optional) — Session variables for connections to the origin database. PostgreSQL interprets values according to the setting's type, so string values do not need SQL quotes. For MySQL, wrap string literals in single quotes within the JSON string (for example, `"time_zone": "'+00:00'"`). Double an embedded single quote in a MySQL string literal; a backslash is treated as literal data. Keys must not be empty. The combined size of all keys and values must not exceed 4 KiB, measured in UTF-8 bytes after JSON decoding. Omit to start with no options on create or to preserve existing options on replace or edit. A supplied object replaces the entire map; use `{}` to clear it. Null is not accepted for the map or its entries. Empty maps are omitted from responses. Do not include credentials or secrets in this field. Successful requests that supply startup options can include advisory messages in the top-level `messages` array.

One of the following, each adding:

- `hyperdrive_hyperdrive-config-create-with-origin`
  - `origin` (`hyperdrive_hyperdrive-config-create-with-origin.origin`; hyperdrive\_hyperdrive-origin-full, required) — Combines database connection fields with exactly one supported network location.
    - every option has:
      - `database` (`<option>.database`; string, required) — Set the name of your origin database.
        - maxLength: `2048` · example: `"postgres"`
      - `password` (`<option>.password`; string, required) — Set the password needed to access your origin database. The API never returns this write-only value.
        - maxLength: `2048`
      - `scheme` (`<option>.scheme`; string, required) — Specifies the URL scheme used to connect to your origin database.
        - one of `"postgres"`, `"postgresql"`, `"mysql"`
      - `user` (`<option>.user`; string, required) — Set the user of your origin database.
        - maxLength: `2048` · example: `"postgres"`
    - one of the following, each adding:
      - `Public Database` (`hyperdrive_hyperdrive-config-create-with-origin.origin.1`)
        - `host` (`hyperdrive_hyperdrive-config-create-with-origin.origin.1.host`; string, required) — Defines the publicly reachable hostname or IP of your origin database. Private, loopback, and link-local IP addresses are not allowed.
          - example: `"database.example.com"`
        - `port` (`hyperdrive_hyperdrive-config-create-with-origin.origin.1.port`; integer, required) — Defines the port of your origin database. Defaults to 5432 for PostgreSQL or 3306 for MySQL if not specified.
          - maximum: `65535` · minimum: `1` · example: `5432`
      - `Access-protected Database behind Cloudflare Tunnel` (`hyperdrive_hyperdrive-config-create-with-origin.origin.2`)
        - `access_client_id` (`hyperdrive_hyperdrive-config-create-with-origin.origin.2.access_client_id`; string, required) — Defines the Client ID of the Access token to use when connecting to the origin database.
          - example: `"0123456789abcdef0123456789abcdef.access"`
        - `access_client_secret` (`hyperdrive_hyperdrive-config-create-with-origin.origin.2.access_client_secret`; string, required) — Defines the Client Secret of the Access Token to use when connecting to the origin database. The API never returns this write-only value.
          - example: `"0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"`
        - `host` (`hyperdrive_hyperdrive-config-create-with-origin.origin.2.host`; string, required) — Defines the host (hostname or IP) of your origin database.
          - example: `"database.example.com"`
      - `Database reachable through a Workers VPC` (`hyperdrive_hyperdrive-config-create-with-origin.origin.3`)
        - `service_id` (`hyperdrive_hyperdrive-config-create-with-origin.origin.3.service_id`; string, required) — The identifier of the Workers VPC Service to connect through. Hyperdrive will egress through the specified VPC Service to reach the origin database.
          - example: `"0123456789abcdef0123456789abcdef"`
  - `integration` (`hyperdrive_hyperdrive-config-create-with-origin.integration`; object, optional, nullable)
- `hyperdrive_hyperdrive-config-create-with-integration`
  - `integration` (`hyperdrive_hyperdrive-config-create-with-integration.integration`; object, required) — Selects a PlanetScale database and provisions credentials managed by Cloudflare when creating a Hyperdrive configuration. The Cloudflare account must already be linked to PlanetScale in the Hyperdrive dashboard. The selection is returned as read-only metadata and cannot be changed with replace or update operations.
    - `database_branch_name` (`hyperdrive_hyperdrive-config-create-with-integration.integration.database_branch_name`; string, required) — The name of the PlanetScale database branch.
      - maxLength: `2048` · minLength: `1`
    - `database_name` (`hyperdrive_hyperdrive-config-create-with-integration.integration.database_name`; string, required) — The name of the PlanetScale database.
      - maxLength: `2048` · minLength: `1`
    - `organization_name` (`hyperdrive_hyperdrive-config-create-with-integration.integration.organization_name`; string, required) — The name of the PlanetScale organization.
      - maxLength: `2048` · minLength: `1`
    - `provider` (`hyperdrive_hyperdrive-config-create-with-integration.integration.provider`; string, required) — The database integration provider used by this operation.
      - one of `"planetscale"` · example: `"planetscale"`
    - `scheme` (`hyperdrive_hyperdrive-config-create-with-integration.integration.scheme`; string, required) — Specifies the URL scheme used to connect to your origin database.
      - one of `"postgres"`, `"postgresql"`, `"mysql"`
    - `custom_database_name` (`hyperdrive_hyperdrive-config-create-with-integration.integration.custom_database_name`; string, optional) — The database name to use when connecting. Defaults to `postgres` for PostgreSQL and `mysql` for MySQL.
      - maxLength: `2048`
  - `origin` (`hyperdrive_hyperdrive-config-create-with-integration.origin`; object, optional, nullable)

## Example request

```json
{
  "caching": {
    "disabled": true,
    "max_age": 0,
    "stale_while_revalidate": 0
  },
  "mtls": {
    "ca_certificate_id": "00000000-0000-0000-0000-0000000000",
    "mtls_certificate_id": "00000000-0000-0000-0000-0000000000",
    "sslmode": "verify-full"
  },
  "name": "example-hyperdrive",
  "origin_connection_limit": 60,
  "startup_options": {
    "property1": "string",
    "property2": "string"
  },
  "integration": {},
  "origin": {
    "database": "postgres",
    "password": "string",
    "scheme": "postgres",
    "user": "postgres",
    "host": "database.example.com",
    "port": 5432
  }
}
```

## Code samples

### cf CLI

```cf
cf hyperdrive create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/hyperdrive/configs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"example-hyperdrive","origin":{"database":"postgres","password":"<password>","scheme":"postgres","user":"postgres","host":"database.example.com","port":5432}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const config = await client.hyperdrive.configs.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'example-hyperdrive',
  origin: {
    database: 'postgres',
    host: 'database.example.com',
    password: 'password',
    port: 5432,
    scheme: 'postgres',
    user: 'postgres',
  },
});

console.log(config.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
config = client.hyperdrive.configs.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="example-hyperdrive",
    origin={
        "database": "postgres",
        "host": "database.example.com",
        "password": "password",
        "port": 5432,
        "scheme": "postgres",
        "user": "postgres",
    },
)
print(config.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/hyperdrive"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  config, err := client.Hyperdrive.Configs.New(context.TODO(), hyperdrive.ConfigNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: hyperdrive.ConfigNewParamsBodyHyperdriveHyperdriveConfigCreateWithOrigin{
      Name: cloudflare.F("example-hyperdrive"),
      Origin: cloudflare.F[hyperdrive.ConfigNewParamsBodyHyperdriveHyperdriveConfigCreateWithOriginOriginUnion](hyperdrive.ConfigNewParamsBodyHyperdriveHyperdriveConfigCreateWithOriginOriginPublicDatabase{
        Database: cloudflare.F("postgres"),
        Host: cloudflare.F("database.example.com"),
        Password: cloudflare.F("password"),
        Port: cloudflare.F(int64(5432)),
        Scheme: cloudflare.F(hyperdrive.ConfigNewParamsBodyHyperdriveHyperdriveConfigCreateWithOriginOriginPublicDatabaseSchemePostgres),
        User: cloudflare.F("postgres"),
      }),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", config.ID)
}

```

### Terraform

```terraform
resource "cloudflare_hyperdrive_config" "example_hyperdrive_config" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "example-hyperdrive"
  origin = {
    database = "postgres"
    host = "database.example.com"
    password = "password"
    port = 5432
    scheme = "postgres"
    user = "postgres"
  }
  caching = {
    disabled = true
    max_age = 0
    stale_while_revalidate = 0
  }
  integration = jsonencode({})
  mtls = {
    ca_certificate_id = "00000000-0000-0000-0000-0000000000"
    mtls_certificate_id = "00000000-0000-0000-0000-0000000000"
    sslmode = "verify-full"
  }
  origin_connection_limit = 60
}

# Import an existing cloudflare_hyperdrive_config:
# terraform import cloudflare_hyperdrive_config.example '<account_id>/<hyperdrive_id>'
```

## Responses

### 200

Create Hyperdrive Response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "caching": {
      "disabled": true,
      "max_age": 1,
      "stale_while_revalidate": 0
    },
    "created_on": "2017-01-01T00:00:00Z",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "integration": {
      "custom_database_name": "string",
      "database_branch_name": "string",
      "database_name": "string",
      "organization_name": "string",
      "provider": "planetscale",
      "scheme": "postgres"
    },
    "modified_on": "2017-01-01T00:00:00Z",
    "mtls": {
      "ca_certificate_id": "00000000-0000-0000-0000-0000000000",
      "mtls_certificate_id": "00000000-0000-0000-0000-0000000000",
      "sslmode": "verify-full"
    },
    "name": "example-hyperdrive",
    "origin": {
      "database": "postgres",
      "scheme": "postgres",
      "user": "postgres",
      "host": "database.example.com",
      "port": 5432
    },
    "origin_connection_limit": 60,
    "restarted_on": "2017-01-01T00:00:00Z",
    "startup_options": {
      "property1": "string",
      "property2": "string"
    }
  }
}
```

- `errors` (`create-hyperdrive.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`create-hyperdrive.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`create-hyperdrive.response.200.errors.message`; string, required)
- `messages` (`create-hyperdrive.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`create-hyperdrive.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`create-hyperdrive.response.200.messages.message`; string, required)
- `success` (`create-hyperdrive.response.200.success`; boolean, required) — Return the status of the API call success.
  - one of `true` · example: `true`
- `result` (`create-hyperdrive.response.200.result`; object, required)
  - `caching` (`create-hyperdrive.response.200.result.caching`; object, required)
    - `disabled` (`create-hyperdrive.response.200.result.caching.disabled`; boolean, required) — Defines whether caching is disabled.
    - `max_age` (`create-hyperdrive.response.200.result.caching.max_age`; integer, optional) — Defines the maximum duration (in seconds) items persist in the cache.
      - maximum: `3600` · minimum: `1`
    - `stale_while_revalidate` (`create-hyperdrive.response.200.result.caching.stale_while_revalidate`; integer, optional) — Defines the number of seconds the cache may serve a stale response.
      - minimum: `0`
  - `id` (`create-hyperdrive.response.200.result.id`; string, required) — Define configurations using a unique string identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`create-hyperdrive.response.200.result.name`; string, required) — The name of the Hyperdrive configuration. Used to identify the configuration in the Cloudflare dashboard and API.
    - maxLength: `2048` · example: `"example-hyperdrive"`
  - `origin` (`create-hyperdrive.response.200.result.origin`; hyperdrive\_hyperdrive-origin-full, required) — Combines database connection fields with exactly one supported network location.
    - every option has:
      - `database` (`<option>.database`; string, required) — Set the name of your origin database.
        - maxLength: `2048` · example: `"postgres"`
      - `scheme` (`<option>.scheme`; string, required) — Specifies the URL scheme used to connect to your origin database.
        - one of `"postgres"`, `"postgresql"`, `"mysql"`
      - `user` (`<option>.user`; string, required) — Set the user of your origin database.
        - maxLength: `2048` · example: `"postgres"`
    - one of the following, each adding:
      - `Public Database` (`create-hyperdrive.response.200.result.origin.1`)
        - `host` (`create-hyperdrive.response.200.result.origin.1.host`; string, required) — Defines the publicly reachable hostname or IP of your origin database. Private, loopback, and link-local IP addresses are not allowed.
          - example: `"database.example.com"`
        - `port` (`create-hyperdrive.response.200.result.origin.1.port`; integer, required) — Defines the port of your origin database. Defaults to 5432 for PostgreSQL or 3306 for MySQL if not specified.
          - maximum: `65535` · minimum: `1` · example: `5432`
      - `Access-protected Database behind Cloudflare Tunnel` (`create-hyperdrive.response.200.result.origin.2`)
        - `access_client_id` (`create-hyperdrive.response.200.result.origin.2.access_client_id`; string, required) — Defines the Client ID of the Access token to use when connecting to the origin database.
          - example: `"0123456789abcdef0123456789abcdef.access"`
        - `host` (`create-hyperdrive.response.200.result.origin.2.host`; string, required) — Defines the host (hostname or IP) of your origin database.
          - example: `"database.example.com"`
      - `Database reachable through a Workers VPC` (`create-hyperdrive.response.200.result.origin.3`)
        - `service_id` (`create-hyperdrive.response.200.result.origin.3.service_id`; string, required) — The identifier of the Workers VPC Service to connect through. Hyperdrive will egress through the specified VPC Service to reach the origin database.
          - example: `"0123456789abcdef0123456789abcdef"`
  - `created_on` (`create-hyperdrive.response.200.result.created_on`; string, optional) — Defines the creation time of the Hyperdrive configuration.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `integration` (`create-hyperdrive.response.200.result.integration`; object, optional) — Selects a PlanetScale database and provisions credentials managed by Cloudflare when creating a Hyperdrive configuration. The Cloudflare account must already be linked to PlanetScale in the Hyperdrive dashboard. The selection is returned as read-only metadata and cannot be changed with replace or update operations.
    - `database_branch_name` (`create-hyperdrive.response.200.result.integration.database_branch_name`; string, required) — The name of the PlanetScale database branch.
      - maxLength: `2048` · minLength: `1`
    - `database_name` (`create-hyperdrive.response.200.result.integration.database_name`; string, required) — The name of the PlanetScale database.
      - maxLength: `2048` · minLength: `1`
    - `organization_name` (`create-hyperdrive.response.200.result.integration.organization_name`; string, required) — The name of the PlanetScale organization.
      - maxLength: `2048` · minLength: `1`
    - `provider` (`create-hyperdrive.response.200.result.integration.provider`; string, required) — The database integration provider used by this operation.
      - one of `"planetscale"` · example: `"planetscale"`
    - `scheme` (`create-hyperdrive.response.200.result.integration.scheme`; string, required) — Specifies the URL scheme used to connect to your origin database.
      - one of `"postgres"`, `"postgresql"`, `"mysql"`
    - `custom_database_name` (`create-hyperdrive.response.200.result.integration.custom_database_name`; string, optional) — The database name to use when connecting. Defaults to `postgres` for PostgreSQL and `mysql` for MySQL.
      - maxLength: `2048`
  - `modified_on` (`create-hyperdrive.response.200.result.modified_on`; string, optional) — Defines the last modified time of the Hyperdrive configuration.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `mtls` (`create-hyperdrive.response.200.result.mtls`; object, optional) — mTLS configuration for the origin connection. Cannot be used with VPC Service origins; TLS must be managed on the VPC Service.
    - `ca_certificate_id` (`create-hyperdrive.response.200.result.mtls.ca_certificate_id`; string, optional) — Define CA certificate ID obtained after uploading CA cert.
      - example: `"00000000-0000-0000-0000-0000000000"`
    - `mtls_certificate_id` (`create-hyperdrive.response.200.result.mtls.mtls_certificate_id`; string, optional) — Define mTLS certificate ID obtained after uploading client cert.
      - example: `"00000000-0000-0000-0000-0000000000"`
    - `sslmode` (`create-hyperdrive.response.200.result.mtls.sslmode`; string, optional) — PostgreSQL accepts `require`, `verify-ca`, and `verify-full`. MySQL accepts `REQUIRED`, `VERIFY_CA`, and `VERIFY_IDENTITY`. The verify modes require a CA certificate; the require modes cannot be used with a CA certificate.
      - example: `"verify-full"`
  - `origin_connection_limit` (`create-hyperdrive.response.200.result.origin_connection_limit`; integer, optional) — The (soft) maximum number of connections the Hyperdrive is allowed to make to the origin database. Maximum allowed: 20 for free tier accounts, 100 for paid tier accounts. If not specified, defaults to 20 for free tier and 60 for paid tier. Certain Cloudflare-managed origins may be permitted a higher limit. Contact Cloudflare if you need a higher limit.
    - minimum: `5` · example: `60`
  - `restarted_on` (`create-hyperdrive.response.200.result.restarted_on`; string, optional, nullable) — Defines the last time the Hyperdrive connection pool was explicitly restarted via the restart endpoint. Omitted if the pool has never been explicitly restarted.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `startup_options` (`create-hyperdrive.response.200.result.startup_options`; map of string, optional) — Session variables for connections to the origin database. PostgreSQL interprets values according to the setting's type, so string values do not need SQL quotes. For MySQL, wrap string literals in single quotes within the JSON string (for example, `"time_zone": "'+00:00'"`). Double an embedded single quote in a MySQL string literal; a backslash is treated as literal data. Keys must not be empty. The combined size of all keys and values must not exceed 4 KiB, measured in UTF-8 bytes after JSON decoding. Omit to start with no options on create or to preserve existing options on replace or edit. A supplied object replaces the entire map; use `{}` to clear it. Null is not accepted for the map or its entries. Empty maps are omitted from responses. Do not include credentials or secrets in this field. Successful requests that supply startup options can include advisory messages in the top-level `messages` array.

### 4XX

Create Hyperdrive Failure Response.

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

- `errors` (`create-hyperdrive.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`create-hyperdrive.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`create-hyperdrive.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`create-hyperdrive.response.4XX.success`; boolean, required) — Return the status of the API call success.
  - one of `false` · example: `false`


Source: https://developers.cloudflare.com/api/hyperdrive/methods/create/index.md
