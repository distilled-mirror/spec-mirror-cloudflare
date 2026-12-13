---
title: "Create Stream"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Stream

Path: API Reference › Pipelines › Streams

`POST /accounts/{account_id}/pipelines/v1/streams`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/streams`

Create a new Stream.

Accepted token permissions (at least one required): `Pipelines Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`postV4AccountsByAccount_idPipelinesV1Streams.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `name` (`postV4AccountsByAccount_idPipelinesV1Streams.name`; string, required) — Specifies the name of the Stream.
  - maxLength: `128` · minLength: `1` · example: `"my_stream"`
- `format` (`postV4AccountsByAccount_idPipelinesV1Streams.format`; cloudflare-pipelines\_Format, optional) — Defines the data format of the events.
  - one of the following:
    - `Json`
      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.format.1.type`; string, required)
        - one of `"json"`
      - `decimal_encoding` (`postV4AccountsByAccount_idPipelinesV1Streams.format.1.decimal_encoding`; string, optional)
        - one of `"number"`, `"string"`, `"bytes"`
      - `timestamp_format` (`postV4AccountsByAccount_idPipelinesV1Streams.format.1.timestamp_format`; string, optional)
        - one of `"rfc3339"`, `"unix_millis"`
      - `unstructured` (`postV4AccountsByAccount_idPipelinesV1Streams.format.1.unstructured`; boolean, optional)
    - `Parquet`
      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.format.2.type`; string, required)
        - one of `"parquet"`
      - `compression` (`postV4AccountsByAccount_idPipelinesV1Streams.format.2.compression`; string, optional)
        - one of `"uncompressed"`, `"snappy"`, `"gzip"`, `"zstd"`, `"lz4"`
      - `row_group_bytes` (`postV4AccountsByAccount_idPipelinesV1Streams.format.2.row_group_bytes`; integer, optional, nullable)
        - format: `int64` · minimum: `0`
  - discriminator: `type`
- `http` (`postV4AccountsByAccount_idPipelinesV1Streams.http`; object, optional)
  - default: `{"authentication":false,"enabled":true}`
  - `authentication` (`postV4AccountsByAccount_idPipelinesV1Streams.http.authentication`; boolean, required) — Indicates that authentication is required for the HTTP endpoint.
    - example: `false`
  - `enabled` (`postV4AccountsByAccount_idPipelinesV1Streams.http.enabled`; boolean, required) — Indicates that the HTTP endpoint is enabled.
    - example: `true`
  - `cors` (`postV4AccountsByAccount_idPipelinesV1Streams.http.cors`; object, optional) — Specifies the CORS options for the HTTP endpoint.
    - example: `{}`
    - `origins` (`postV4AccountsByAccount_idPipelinesV1Streams.http.cors.origins`; array of string, optional)
- `schema` (`postV4AccountsByAccount_idPipelinesV1Streams.schema`; object, optional) — Defines the schema of the events in the data stream.
  - `fields` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields`; array of cloudflare-pipelines\_SourceField, optional)
    - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.name`; string, required)
    - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.metadata_key`; string, optional, nullable)
    - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.required`; boolean, optional)
    - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.sql_name`; string, optional)
    - and one of the following:
      - `Int32`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.1.type`; string, required)
          - one of `"int32"`
      - `Int64`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.2.type`; string, required)
          - one of `"int64"`
      - `Float32`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.3.type`; string, required)
          - one of `"float32"`
      - `Float64`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.4.type`; string, required)
          - one of `"float64"`
      - `Bool`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.5.type`; string, required)
          - one of `"bool"`
      - `String`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.6.type`; string, required)
          - one of `"string"`
      - `Binary`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.7.type`; string, required)
          - one of `"binary"`
      - `Timestamp`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.8.type`; string, required)
          - one of `"timestamp"`
        - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.8.unit`; string, optional)
          - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
      - `Json`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.9.type`; string, required)
          - one of `"json"`
      - `Struct`
        - `fields` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields`; array of cloudflare-pipelines\_SourceField, required)
          - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.name`; string, required)
          - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.metadata_key`; string, optional, nullable)
          - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.required`; boolean, optional)
          - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.sql_name`; string, optional)
          - and one of the following:
            - `Int32`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.1.type`; string, required)
                - one of `"int32"`
            - `Int64`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.2.type`; string, required)
                - one of `"int64"`
            - `Float32`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.3.type`; string, required)
                - one of `"float32"`
            - `Float64`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.4.type`; string, required)
                - one of `"float64"`
            - `Bool`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.5.type`; string, required)
                - one of `"bool"`
            - `String`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.6.type`; string, required)
                - one of `"string"`
            - `Binary`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.7.type`; string, required)
                - one of `"binary"`
            - `Timestamp`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.8.type`; string, required)
                - one of `"timestamp"`
              - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.8.unit`; string, optional)
                - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
            - `Json`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.9.type`; string, required)
                - one of `"json"`
            - `Struct`
            - `List`
              - `items` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items`; cloudflare-pipelines\_SourceField, required)
                - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.name`; string, required)
                - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.metadata_key`; string, optional, nullable)
                - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.required`; boolean, optional)
                - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.sql_name`; string, optional)
                - and one of the following:
                  - `Int32`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.1.type`; string, required)
                      - one of `"int32"`
                  - `Int64`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.2.type`; string, required)
                      - one of `"int64"`
                  - `Float32`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.3.type`; string, required)
                      - one of `"float32"`
                  - `Float64`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.4.type`; string, required)
                      - one of `"float64"`
                  - `Bool`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.5.type`; string, required)
                      - one of `"bool"`
                  - `String`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.6.type`; string, required)
                      - one of `"string"`
                  - `Binary`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.7.type`; string, required)
                      - one of `"binary"`
                  - `Timestamp`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.8.type`; string, required)
                      - one of `"timestamp"`
                    - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.8.unit`; string, optional)
                      - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                  - `Json`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.items.9.type`; string, required)
                      - one of `"json"`
                  - `Struct`
                  - `List`
                - discriminator: `type`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.fields.11.type`; string, required)
                - one of `"list"`
          - discriminator: `type`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.type`; string, required)
          - one of `"struct"`
        - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.10.name`; string, optional, nullable)
      - `List`
        - `items` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items`; cloudflare-pipelines\_SourceField, required)
          - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.name`; string, required)
          - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.metadata_key`; string, optional, nullable)
          - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.required`; boolean, optional)
          - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.sql_name`; string, optional)
          - and one of the following:
            - `Int32`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.1.type`; string, required)
                - one of `"int32"`
            - `Int64`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.2.type`; string, required)
                - one of `"int64"`
            - `Float32`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.3.type`; string, required)
                - one of `"float32"`
            - `Float64`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.4.type`; string, required)
                - one of `"float64"`
            - `Bool`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.5.type`; string, required)
                - one of `"bool"`
            - `String`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.6.type`; string, required)
                - one of `"string"`
            - `Binary`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.7.type`; string, required)
                - one of `"binary"`
            - `Timestamp`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.8.type`; string, required)
                - one of `"timestamp"`
              - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.8.unit`; string, optional)
                - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
            - `Json`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.9.type`; string, required)
                - one of `"json"`
            - `Struct`
              - `fields` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields`; array of cloudflare-pipelines\_SourceField, required)
                - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.name`; string, required)
                - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.metadata_key`; string, optional, nullable)
                - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.required`; boolean, optional)
                - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.sql_name`; string, optional)
                - and one of the following:
                  - `Int32`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.1.type`; string, required)
                      - one of `"int32"`
                  - `Int64`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.2.type`; string, required)
                      - one of `"int64"`
                  - `Float32`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.3.type`; string, required)
                      - one of `"float32"`
                  - `Float64`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.4.type`; string, required)
                      - one of `"float64"`
                  - `Bool`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.5.type`; string, required)
                      - one of `"bool"`
                  - `String`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.6.type`; string, required)
                      - one of `"string"`
                  - `Binary`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.7.type`; string, required)
                      - one of `"binary"`
                  - `Timestamp`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.8.type`; string, required)
                      - one of `"timestamp"`
                    - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.8.unit`; string, optional)
                      - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                  - `Json`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.fields.9.type`; string, required)
                      - one of `"json"`
                  - `Struct`
                  - `List`
                - discriminator: `type`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.type`; string, required)
                - one of `"struct"`
              - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.items.10.name`; string, optional, nullable)
            - `List`
          - discriminator: `type`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.fields.11.type`; string, required)
          - one of `"list"`
    - discriminator: `type`
  - `inferred` (`postV4AccountsByAccount_idPipelinesV1Streams.schema.inferred`; boolean, optional, nullable)
- `worker_binding` (`postV4AccountsByAccount_idPipelinesV1Streams.worker_binding`; object, optional)
  - default: `{"enabled":true}`
  - `enabled` (`postV4AccountsByAccount_idPipelinesV1Streams.worker_binding.enabled`; boolean, required) — Indicates that the worker binding is enabled.
    - example: `true`

## Example request

```json
{
  "format": {
    "decimal_encoding": "number",
    "timestamp_format": "rfc3339",
    "unstructured": true,
    "type": "json"
  },
  "http": {
    "authentication": false,
    "enabled": true
  },
  "name": "my_stream",
  "schema": {
    "fields": [
      {
        "type": "int32",
        "metadata_key": "string",
        "name": "string",
        "required": true,
        "sql_name": "string"
      }
    ],
    "inferred": true
  },
  "worker_binding": {
    "enabled": true
  }
}
```

## Code samples

### cf CLI

```cf
cf pipelines streams create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/streams \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"my_stream"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const stream = await client.pipelines.streams.create({
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
  name: 'my_stream',
});

console.log(stream.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
stream = client.pipelines.streams.create(
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
    name="my_stream",
)
print(stream.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/pipelines"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  stream, err := client.Pipelines.Streams.New(context.TODO(), pipelines.StreamNewParams{
    AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("my_stream"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", stream.ID)
}

```

### Terraform

```terraform
resource "cloudflare_pipeline_stream" "example_pipeline_stream" {
  account_id = "0123105f4ecef8ad9ca31a8372d0c353"
  name = "my_stream"
  format = {
    type = "json"
    decimal_encoding = "number"
    timestamp_format = "rfc3339"
    unstructured = true
  }
  http = {
    authentication = false
    enabled = true
    cors = {
      origins = ["string"]
    }
  }
  schema = {
    fields = [{
      type = "int32"
      metadata_key = "metadata_key"
      name = "name"
      required = true
      sql_name = "sql_name"
    }]
    inferred = true
  }
  worker_binding = {
    enabled = true
  }
}

# Import an existing cloudflare_pipeline_stream:
# terraform import cloudflare_pipeline_stream.example '<account_id>/<stream_id>'
```

## Responses

### 200

Indicates a successfully created Stream.

#### Example

```json
{
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "endpoint": "https://01234567890123457689012345678901.ingest.cloudflare.com/v1",
    "format": {
      "decimal_encoding": "number",
      "timestamp_format": "rfc3339",
      "unstructured": true,
      "type": "json"
    },
    "http": {
      "authentication": false,
      "cors": {},
      "enabled": true
    },
    "id": "01234567890123457689012345678901",
    "modified_at": "2019-08-24T14:15:22Z",
    "name": "my_stream",
    "schema": {
      "fields": [
        {
          "type": "int32",
          "metadata_key": "string",
          "name": "string",
          "required": true,
          "sql_name": "string"
        }
      ],
      "inferred": true
    },
    "version": 3,
    "worker_binding": {
      "enabled": true
    }
  },
  "success": true
}
```

- `result` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result`; object, required)
  - `created_at` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `http` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.http`; object, required)
    - `authentication` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.http.authentication`; boolean, required) — Indicates that authentication is required for the HTTP endpoint.
      - example: `false`
    - `enabled` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.http.enabled`; boolean, required) — Indicates that the HTTP endpoint is enabled.
      - example: `true`
    - `cors` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.http.cors`; object, optional) — Specifies the CORS options for the HTTP endpoint.
      - example: `{}`
      - `origins` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.http.cors.origins`; array of string, optional)
  - `id` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.id`; string, required) — Indicates a unique identifier for this stream.
    - example: `"01234567890123457689012345678901"`
  - `modified_at` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.name`; string, required) — Indicates the name of the Stream.
    - maxLength: `128` · minLength: `1` · example: `"my_stream"`
  - `version` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.version`; integer, required) — Indicates the current version of this stream.
    - example: `3`
  - `worker_binding` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.worker_binding`; object, required)
    - `enabled` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.worker_binding.enabled`; boolean, required) — Indicates that the worker binding is enabled.
      - example: `true`
  - `endpoint` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.endpoint`; string, optional) — Indicates the endpoint URL of this stream.
    - format: `uri` · example: `"https://01234567890123457689012345678901.ingest.cloudflare.com/v1"`
  - `format` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.format`; cloudflare-pipelines\_Format, optional) — Defines the data format of the events.
    - one of the following:
      - `Json`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.format.1.type`; string, required)
          - one of `"json"`
        - `decimal_encoding` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.format.1.decimal_encoding`; string, optional)
          - one of `"number"`, `"string"`, `"bytes"`
        - `timestamp_format` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.format.1.timestamp_format`; string, optional)
          - one of `"rfc3339"`, `"unix_millis"`
        - `unstructured` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.format.1.unstructured`; boolean, optional)
      - `Parquet`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.format.2.type`; string, required)
          - one of `"parquet"`
        - `compression` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.format.2.compression`; string, optional)
          - one of `"uncompressed"`, `"snappy"`, `"gzip"`, `"zstd"`, `"lz4"`
        - `row_group_bytes` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.format.2.row_group_bytes`; integer, optional, nullable)
          - format: `int64` · minimum: `0`
    - discriminator: `type`
  - `schema` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema`; object, optional) — Defines the schema of the events in the data stream.
    - `fields` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields`; array of cloudflare-pipelines\_SourceField, optional)
      - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.name`; string, required)
      - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.metadata_key`; string, optional, nullable)
      - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.required`; boolean, optional)
      - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.sql_name`; string, optional)
      - and one of the following:
        - `Int32`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.1.type`; string, required)
            - one of `"int32"`
        - `Int64`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.2.type`; string, required)
            - one of `"int64"`
        - `Float32`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.3.type`; string, required)
            - one of `"float32"`
        - `Float64`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.4.type`; string, required)
            - one of `"float64"`
        - `Bool`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.5.type`; string, required)
            - one of `"bool"`
        - `String`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.6.type`; string, required)
            - one of `"string"`
        - `Binary`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.7.type`; string, required)
            - one of `"binary"`
        - `Timestamp`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.8.type`; string, required)
            - one of `"timestamp"`
          - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.8.unit`; string, optional)
            - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
        - `Json`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.9.type`; string, required)
            - one of `"json"`
        - `Struct`
          - `fields` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields`; array of cloudflare-pipelines\_SourceField, required)
            - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.name`; string, required)
            - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.metadata_key`; string, optional, nullable)
            - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.required`; boolean, optional)
            - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.sql_name`; string, optional)
            - and one of the following:
              - `Int32`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.1.type`; string, required)
                  - one of `"int32"`
              - `Int64`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.2.type`; string, required)
                  - one of `"int64"`
              - `Float32`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.3.type`; string, required)
                  - one of `"float32"`
              - `Float64`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.4.type`; string, required)
                  - one of `"float64"`
              - `Bool`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.5.type`; string, required)
                  - one of `"bool"`
              - `String`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.6.type`; string, required)
                  - one of `"string"`
              - `Binary`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.7.type`; string, required)
                  - one of `"binary"`
              - `Timestamp`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.8.type`; string, required)
                  - one of `"timestamp"`
                - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.8.unit`; string, optional)
                  - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
              - `Json`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.9.type`; string, required)
                  - one of `"json"`
              - `Struct`
              - `List`
                - `items` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items`; cloudflare-pipelines\_SourceField, required)
                  - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.name`; string, required)
                  - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.metadata_key`; string, optional, nullable)
                  - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.required`; boolean, optional)
                  - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.sql_name`; string, optional)
                  - and one of the following:
                    - `Int32`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.1.type`; string, required)
                        - one of `"int32"`
                    - `Int64`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.2.type`; string, required)
                        - one of `"int64"`
                    - `Float32`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.3.type`; string, required)
                        - one of `"float32"`
                    - `Float64`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.4.type`; string, required)
                        - one of `"float64"`
                    - `Bool`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.5.type`; string, required)
                        - one of `"bool"`
                    - `String`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.6.type`; string, required)
                        - one of `"string"`
                    - `Binary`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.7.type`; string, required)
                        - one of `"binary"`
                    - `Timestamp`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.8.type`; string, required)
                        - one of `"timestamp"`
                      - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.8.unit`; string, optional)
                        - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                    - `Json`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.items.9.type`; string, required)
                        - one of `"json"`
                    - `Struct`
                    - `List`
                  - discriminator: `type`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.fields.11.type`; string, required)
                  - one of `"list"`
            - discriminator: `type`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.type`; string, required)
            - one of `"struct"`
          - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.10.name`; string, optional, nullable)
        - `List`
          - `items` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items`; cloudflare-pipelines\_SourceField, required)
            - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.name`; string, required)
            - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.metadata_key`; string, optional, nullable)
            - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.required`; boolean, optional)
            - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.sql_name`; string, optional)
            - and one of the following:
              - `Int32`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.1.type`; string, required)
                  - one of `"int32"`
              - `Int64`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.2.type`; string, required)
                  - one of `"int64"`
              - `Float32`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.3.type`; string, required)
                  - one of `"float32"`
              - `Float64`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.4.type`; string, required)
                  - one of `"float64"`
              - `Bool`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.5.type`; string, required)
                  - one of `"bool"`
              - `String`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.6.type`; string, required)
                  - one of `"string"`
              - `Binary`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.7.type`; string, required)
                  - one of `"binary"`
              - `Timestamp`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.8.type`; string, required)
                  - one of `"timestamp"`
                - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.8.unit`; string, optional)
                  - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
              - `Json`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.9.type`; string, required)
                  - one of `"json"`
              - `Struct`
                - `fields` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields`; array of cloudflare-pipelines\_SourceField, required)
                  - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.name`; string, required)
                  - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.metadata_key`; string, optional, nullable)
                  - `required` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.required`; boolean, optional)
                  - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.sql_name`; string, optional)
                  - and one of the following:
                    - `Int32`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.1.type`; string, required)
                        - one of `"int32"`
                    - `Int64`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.2.type`; string, required)
                        - one of `"int64"`
                    - `Float32`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.3.type`; string, required)
                        - one of `"float32"`
                    - `Float64`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.4.type`; string, required)
                        - one of `"float64"`
                    - `Bool`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.5.type`; string, required)
                        - one of `"bool"`
                    - `String`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.6.type`; string, required)
                        - one of `"string"`
                    - `Binary`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.7.type`; string, required)
                        - one of `"binary"`
                    - `Timestamp`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.8.type`; string, required)
                        - one of `"timestamp"`
                      - `unit` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.8.unit`; string, optional)
                        - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                    - `Json`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.fields.9.type`; string, required)
                        - one of `"json"`
                    - `Struct`
                    - `List`
                  - discriminator: `type`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.type`; string, required)
                  - one of `"struct"`
                - `name` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.items.10.name`; string, optional, nullable)
              - `List`
            - discriminator: `type`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.fields.11.type`; string, required)
            - one of `"list"`
      - discriminator: `type`
    - `inferred` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.result.schema.inferred`; boolean, optional, nullable)
- `success` (`postV4AccountsByAccount_idPipelinesV1Streams.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in creating a Stream.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/streams/methods/create/index.md
