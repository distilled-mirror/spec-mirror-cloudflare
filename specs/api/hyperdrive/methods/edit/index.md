---
title: "Update Hyperdrive"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Hyperdrive

Path: API Reference › Hyperdrive

`PATCH /accounts/{account_id}/hyperdrive/configs/{hyperdrive_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/hyperdrive/configs/{hyperdrive_id}`

Updates and returns the specified fields of the Hyperdrive configuration. Custom caching settings are not kept if caching is disabled. For an integration-backed configuration, the integration association is preserved but cannot be changed; omit the integration field.

Accepted token permissions (at least one required): `Hyperdrive Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`patch-hyperdrive.path.account_id`; string, required) — The Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `hyperdrive_id` (`patch-hyperdrive.path.hyperdrive_id`; string, required) — The unique identifier of the Hyperdrive configuration.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `caching` (`patch-hyperdrive.caching`; hyperdrive\_hyperdrive-caching, optional)
  - every option has:
    - `disabled` (`<option>.disabled`; boolean, optional) — Set to true to disable caching of SQL responses. Default is false.
  - one of the following, each adding:
    - `hyperdrive_hyperdrive-caching-disabled`
    - `hyperdrive_hyperdrive-caching-enabled`
      - `max_age` (`hyperdrive_hyperdrive-caching-enabled.max_age`; integer, optional) — Specify the maximum duration (in seconds) items should persist in the cache. Defaults to 60 seconds if not specified.
        - example: `60`
      - `stale_while_revalidate` (`hyperdrive_hyperdrive-caching-enabled.stale_while_revalidate`; integer, optional) — Specify the number of seconds the cache may serve a stale response. Defaults to 15 seconds if not specified.
        - example: `15`
- `mtls` (`patch-hyperdrive.mtls`; object, optional) — mTLS configuration for the origin connection. Cannot be used with VPC Service origins; TLS must be managed on the VPC Service.
  - `ca_certificate_id` (`patch-hyperdrive.mtls.ca_certificate_id`; string, optional) — Define CA certificate ID obtained after uploading CA cert.
    - example: `"00000000-0000-0000-0000-0000000000"`
  - `mtls_certificate_id` (`patch-hyperdrive.mtls.mtls_certificate_id`; string, optional) — Define mTLS certificate ID obtained after uploading client cert.
    - example: `"00000000-0000-0000-0000-0000000000"`
  - `sslmode` (`patch-hyperdrive.mtls.sslmode`; string, optional) — PostgreSQL accepts `require`, `verify-ca`, and `verify-full`. MySQL accepts `REQUIRED`, `VERIFY_CA`, and `VERIFY_IDENTITY`. The verify modes require a CA certificate; the require modes cannot be used with a CA certificate.
    - example: `"verify-full"`
- `name` (`patch-hyperdrive.name`; string, optional) — The name of the Hyperdrive configuration. Used to identify the configuration in the Cloudflare dashboard and API. An empty value leaves the name unchanged.
  - maxLength: `2048`
- `origin` (`patch-hyperdrive.origin`; any of, optional)
  - any of the following:
    - `hyperdrive_hyperdrive-database`
      - `database` (`hyperdrive_hyperdrive-database.database`; string, optional) — Set the name of your origin database.
        - maxLength: `2048` · example: `"postgres"`
      - `password` (`hyperdrive_hyperdrive-database.password`; string, optional) — Set the password needed to access your origin database. The API never returns this write-only value.
        - maxLength: `2048`
      - `scheme` (`hyperdrive_hyperdrive-database.scheme`; string, optional) — Specifies the URL scheme used to connect to your origin database.
        - one of `"postgres"`, `"postgresql"`, `"mysql"`
      - `user` (`hyperdrive_hyperdrive-database.user`; string, optional) — Set the user of your origin database.
        - maxLength: `2048` · example: `"postgres"`
    - `Origin Database`
      - one of the following:
        - `hyperdrive_internet-origin`
          - `host` (`hyperdrive_internet-origin.host`; string, required) — Defines the publicly reachable hostname or IP of your origin database. Private, loopback, and link-local IP addresses are not allowed.
            - example: `"database.example.com"`
          - `port` (`hyperdrive_internet-origin.port`; integer, required) — Defines the port of your origin database. Defaults to 5432 for PostgreSQL or 3306 for MySQL if not specified.
            - maximum: `65535` · minimum: `1` · example: `5432`
        - `hyperdrive_over-access-origin`
          - `access_client_id` (`hyperdrive_over-access-origin.access_client_id`; string, required) — Defines the Client ID of the Access token to use when connecting to the origin database.
            - example: `"0123456789abcdef0123456789abcdef.access"`
          - `access_client_secret` (`hyperdrive_over-access-origin.access_client_secret`; string, required) — Defines the Client Secret of the Access Token to use when connecting to the origin database. The API never returns this write-only value.
            - example: `"0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"`
          - `host` (`hyperdrive_over-access-origin.host`; string, required) — Defines the host (hostname or IP) of your origin database.
            - example: `"database.example.com"`
        - `hyperdrive_vpc-service-origin`
          - `service_id` (`hyperdrive_vpc-service-origin.service_id`; string, required) — The identifier of the Workers VPC Service to connect through. Hyperdrive will egress through the specified VPC Service to reach the origin database.
            - example: `"0123456789abcdef0123456789abcdef"`
- `origin_connection_limit` (`patch-hyperdrive.origin_connection_limit`; integer, optional) — The (soft) maximum number of connections the Hyperdrive is allowed to make to the origin database. Maximum allowed: 20 for free tier accounts, 100 for paid tier accounts. If not specified, defaults to 20 for free tier and 60 for paid tier. Certain Cloudflare-managed origins may be permitted a higher limit. Contact Cloudflare if you need a higher limit.
  - minimum: `5` · example: `60`
- `startup_options` (`patch-hyperdrive.startup_options`; map of string, optional) — Session variables for connections to the origin database. PostgreSQL interprets values according to the setting's type, so string values do not need SQL quotes. For MySQL, wrap string literals in single quotes within the JSON string (for example, `"time_zone": "'+00:00'"`). Double an embedded single quote in a MySQL string literal; a backslash is treated as literal data. Keys must not be empty. The combined size of all keys and values must not exceed 4 KiB, measured in UTF-8 bytes after JSON decoding. Omit to start with no options on create or to preserve existing options on replace or edit. A supplied object replaces the entire map; use `{}` to clear it. Null is not accepted for the map or its entries. Empty maps are omitted from responses. Do not include credentials or secrets in this field. Successful requests that supply startup options can include advisory messages in the top-level `messages` array.

## Example request

```json
{
  "caching": {
    "disabled": true
  },
  "mtls": {
    "ca_certificate_id": "00000000-0000-0000-0000-0000000000",
    "mtls_certificate_id": "00000000-0000-0000-0000-0000000000",
    "sslmode": "verify-full"
  },
  "name": "string",
  "origin": {
    "database": "postgres",
    "password": "string",
    "scheme": "postgres",
    "user": "postgres"
  },
  "origin_connection_limit": 60,
  "startup_options": {
    "property1": "string",
    "property2": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf hyperdrive edit <hyperdrive-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/hyperdrive/configs/$HYPERDRIVE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"origin_connection_limit":60}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.hyperdrive.configs.edit('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.hyperdrive.configs.edit(
    hyperdrive_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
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
  response, err := client.Hyperdrive.Configs.Edit(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    hyperdrive.ConfigEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Update Hyperdrive Response.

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

- `errors` (`patch-hyperdrive.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`patch-hyperdrive.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`patch-hyperdrive.response.200.errors.message`; string, required)
- `messages` (`patch-hyperdrive.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`patch-hyperdrive.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`patch-hyperdrive.response.200.messages.message`; string, required)
- `success` (`patch-hyperdrive.response.200.success`; boolean, required) — Return the status of the API call success.
  - one of `true` · example: `true`
- `result` (`patch-hyperdrive.response.200.result`; object, required)
  - `caching` (`patch-hyperdrive.response.200.result.caching`; object, required)
    - `disabled` (`patch-hyperdrive.response.200.result.caching.disabled`; boolean, required) — Defines whether caching is disabled.
    - `max_age` (`patch-hyperdrive.response.200.result.caching.max_age`; integer, optional) — Defines the maximum duration (in seconds) items persist in the cache.
      - maximum: `3600` · minimum: `1`
    - `stale_while_revalidate` (`patch-hyperdrive.response.200.result.caching.stale_while_revalidate`; integer, optional) — Defines the number of seconds the cache may serve a stale response.
      - minimum: `0`
  - `id` (`patch-hyperdrive.response.200.result.id`; string, required) — Define configurations using a unique string identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`patch-hyperdrive.response.200.result.name`; string, required) — The name of the Hyperdrive configuration. Used to identify the configuration in the Cloudflare dashboard and API.
    - maxLength: `2048` · example: `"example-hyperdrive"`
  - `origin` (`patch-hyperdrive.response.200.result.origin`; hyperdrive\_hyperdrive-origin-full, required) — Combines database connection fields with exactly one supported network location.
    - every option has:
      - `database` (`<option>.database`; string, required) — Set the name of your origin database.
        - maxLength: `2048` · example: `"postgres"`
      - `scheme` (`<option>.scheme`; string, required) — Specifies the URL scheme used to connect to your origin database.
        - one of `"postgres"`, `"postgresql"`, `"mysql"`
      - `user` (`<option>.user`; string, required) — Set the user of your origin database.
        - maxLength: `2048` · example: `"postgres"`
    - one of the following, each adding:
      - `Public Database` (`patch-hyperdrive.response.200.result.origin.1`)
        - `host` (`patch-hyperdrive.response.200.result.origin.1.host`; string, required) — Defines the publicly reachable hostname or IP of your origin database. Private, loopback, and link-local IP addresses are not allowed.
          - example: `"database.example.com"`
        - `port` (`patch-hyperdrive.response.200.result.origin.1.port`; integer, required) — Defines the port of your origin database. Defaults to 5432 for PostgreSQL or 3306 for MySQL if not specified.
          - maximum: `65535` · minimum: `1` · example: `5432`
      - `Access-protected Database behind Cloudflare Tunnel` (`patch-hyperdrive.response.200.result.origin.2`)
        - `access_client_id` (`patch-hyperdrive.response.200.result.origin.2.access_client_id`; string, required) — Defines the Client ID of the Access token to use when connecting to the origin database.
          - example: `"0123456789abcdef0123456789abcdef.access"`
        - `host` (`patch-hyperdrive.response.200.result.origin.2.host`; string, required) — Defines the host (hostname or IP) of your origin database.
          - example: `"database.example.com"`
      - `Database reachable through a Workers VPC` (`patch-hyperdrive.response.200.result.origin.3`)
        - `service_id` (`patch-hyperdrive.response.200.result.origin.3.service_id`; string, required) — The identifier of the Workers VPC Service to connect through. Hyperdrive will egress through the specified VPC Service to reach the origin database.
          - example: `"0123456789abcdef0123456789abcdef"`
  - `created_on` (`patch-hyperdrive.response.200.result.created_on`; string, optional) — Defines the creation time of the Hyperdrive configuration.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `integration` (`patch-hyperdrive.response.200.result.integration`; object, optional) — Selects a PlanetScale database and provisions credentials managed by Cloudflare when creating a Hyperdrive configuration. The Cloudflare account must already be linked to PlanetScale in the Hyperdrive dashboard. The selection is returned as read-only metadata and cannot be changed with replace or update operations.
    - `database_branch_name` (`patch-hyperdrive.response.200.result.integration.database_branch_name`; string, required) — The name of the PlanetScale database branch.
      - maxLength: `2048` · minLength: `1`
    - `database_name` (`patch-hyperdrive.response.200.result.integration.database_name`; string, required) — The name of the PlanetScale database.
      - maxLength: `2048` · minLength: `1`
    - `organization_name` (`patch-hyperdrive.response.200.result.integration.organization_name`; string, required) — The name of the PlanetScale organization.
      - maxLength: `2048` · minLength: `1`
    - `provider` (`patch-hyperdrive.response.200.result.integration.provider`; string, required) — The database integration provider used by this operation.
      - one of `"planetscale"` · example: `"planetscale"`
    - `scheme` (`patch-hyperdrive.response.200.result.integration.scheme`; string, required) — Specifies the URL scheme used to connect to your origin database.
      - one of `"postgres"`, `"postgresql"`, `"mysql"`
    - `custom_database_name` (`patch-hyperdrive.response.200.result.integration.custom_database_name`; string, optional) — The database name to use when connecting. Defaults to `postgres` for PostgreSQL and `mysql` for MySQL.
      - maxLength: `2048`
  - `modified_on` (`patch-hyperdrive.response.200.result.modified_on`; string, optional) — Defines the last modified time of the Hyperdrive configuration.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `mtls` (`patch-hyperdrive.response.200.result.mtls`; object, optional) — mTLS configuration for the origin connection. Cannot be used with VPC Service origins; TLS must be managed on the VPC Service.
    - `ca_certificate_id` (`patch-hyperdrive.response.200.result.mtls.ca_certificate_id`; string, optional) — Define CA certificate ID obtained after uploading CA cert.
      - example: `"00000000-0000-0000-0000-0000000000"`
    - `mtls_certificate_id` (`patch-hyperdrive.response.200.result.mtls.mtls_certificate_id`; string, optional) — Define mTLS certificate ID obtained after uploading client cert.
      - example: `"00000000-0000-0000-0000-0000000000"`
    - `sslmode` (`patch-hyperdrive.response.200.result.mtls.sslmode`; string, optional) — PostgreSQL accepts `require`, `verify-ca`, and `verify-full`. MySQL accepts `REQUIRED`, `VERIFY_CA`, and `VERIFY_IDENTITY`. The verify modes require a CA certificate; the require modes cannot be used with a CA certificate.
      - example: `"verify-full"`
  - `origin_connection_limit` (`patch-hyperdrive.response.200.result.origin_connection_limit`; integer, optional) — The (soft) maximum number of connections the Hyperdrive is allowed to make to the origin database. Maximum allowed: 20 for free tier accounts, 100 for paid tier accounts. If not specified, defaults to 20 for free tier and 60 for paid tier. Certain Cloudflare-managed origins may be permitted a higher limit. Contact Cloudflare if you need a higher limit.
    - minimum: `5` · example: `60`
  - `restarted_on` (`patch-hyperdrive.response.200.result.restarted_on`; string, optional, nullable) — Defines the last time the Hyperdrive connection pool was explicitly restarted via the restart endpoint. Omitted if the pool has never been explicitly restarted.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `startup_options` (`patch-hyperdrive.response.200.result.startup_options`; map of string, optional) — Session variables for connections to the origin database. PostgreSQL interprets values according to the setting's type, so string values do not need SQL quotes. For MySQL, wrap string literals in single quotes within the JSON string (for example, `"time_zone": "'+00:00'"`). Double an embedded single quote in a MySQL string literal; a backslash is treated as literal data. Keys must not be empty. The combined size of all keys and values must not exceed 4 KiB, measured in UTF-8 bytes after JSON decoding. Omit to start with no options on create or to preserve existing options on replace or edit. A supplied object replaces the entire map; use `{}` to clear it. Null is not accepted for the map or its entries. Empty maps are omitted from responses. Do not include credentials or secrets in this field. Successful requests that supply startup options can include advisory messages in the top-level `messages` array.

### 4XX

Update Hyperdrive Failure Response.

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

- `errors` (`patch-hyperdrive.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`patch-hyperdrive.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`patch-hyperdrive.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`patch-hyperdrive.response.4XX.success`; boolean, required) — Return the status of the API call success.
  - one of `false` · example: `false`


Source: https://developers.cloudflare.com/api/hyperdrive/methods/edit/index.md
