---
title: "Create Sink"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Sink

Path: API Reference › Pipelines › Sinks

`POST /accounts/{account_id}/pipelines/v1/sinks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/sinks`

Create a new Sink.

Accepted token permissions (at least one required): `Pipelines Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`postV4AccountsByAccount_idPipelinesV1Sinks.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.name`; string, required) — Defines the name of the Sink.
  - maxLength: `128` · minLength: `1` · example: `"my_sink"`
- `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.type`; string, required) — Specifies the type of sink.
  - one of `"r2"`, `"r2_data_catalog"`, `"basin_catalog"` · example: `"r2"`
- `config` (`postV4AccountsByAccount_idPipelinesV1Sinks.config`; one of, optional) — Defines the configuration of the R2 Sink.
  - every option has:
    - `rolling_policy` (`<option>.rolling_policy`; object, optional) — Rolling policy for file sinks (when & why to close a file and open a new one).
      - `file_size_bytes` (`<option>.rolling_policy.file_size_bytes`; integer, optional) — Files will be rolled after reaching this number of bytes
        - format: `uint64` · minimum: `0`
      - `inactivity_seconds` (`<option>.rolling_policy.inactivity_seconds`; integer, optional) — Number of seconds of inactivity to wait before rolling over to a new file
        - format: `uint64` · minimum: `1`
      - `interval_seconds` (`<option>.rolling_policy.interval_seconds`; integer, optional) — Number of seconds to wait before rolling over to a new file
        - format: `uint64` · minimum: `1`
  - one of the following, each adding:
    - `cloudflare-pipelines_r2Table`
      - `account_id` (`cloudflare-pipelines_r2Table.account_id`; string, required) — Cloudflare Account ID for the bucket
      - `bucket` (`cloudflare-pipelines_r2Table.bucket`; string, required) — R2 Bucket to write to
      - `credentials` (`cloudflare-pipelines_r2Table.credentials`; object, required)
        - `access_key_id` (`cloudflare-pipelines_r2Table.credentials.access_key_id`; string, required) — Cloudflare Account ID for the bucket
          - format: `var-str`
        - `secret_access_key` (`cloudflare-pipelines_r2Table.credentials.secret_access_key`; string, required) — Cloudflare Account ID for the bucket
          - format: `var-str`
      - `file_naming` (`cloudflare-pipelines_r2Table.file_naming`; object, optional) — Controls filename prefix/suffix and strategy.
        - `prefix` (`cloudflare-pipelines_r2Table.file_naming.prefix`; string, optional) — The prefix to use in file name. i.e prefix-<uuid>.parquet
        - `strategy` (`cloudflare-pipelines_r2Table.file_naming.strategy`; string, optional) — Filename generation strategy.
          - one of `"serial"`, `"uuid"`, `"uuid_v7"`, `"ulid"`
        - `suffix` (`cloudflare-pipelines_r2Table.file_naming.suffix`; string, optional) — This will overwrite the default file suffix. i.e .parquet, use with caution
      - `jurisdiction` (`cloudflare-pipelines_r2Table.jurisdiction`; string, optional) — Jurisdiction this bucket is hosted in
      - `partitioning` (`cloudflare-pipelines_r2Table.partitioning`; object, optional) — Data-layout partitioning for sinks.
        - `time_pattern` (`cloudflare-pipelines_r2Table.partitioning.time_pattern`; string, optional) — The pattern of the date string
          - example: `"year=%Y/month=%m/day=%d/hour=%H"`
      - `path` (`cloudflare-pipelines_r2Table.path`; string, optional) — Subpath within the bucket to write to
    - `cloudflare-pipelines_r2_data_catalogTable`
      - `account_id` (`cloudflare-pipelines_r2_data_catalogTable.account_id`; string, required) — Cloudflare Account ID
        - format: `uri` · example: `"6791973bbe876d621f9e557f891e90b3"`
      - `bucket` (`cloudflare-pipelines_r2_data_catalogTable.bucket`; string, required) — The R2 Bucket that hosts this catalog
        - example: `"my-bucket"`
      - `table_name` (`cloudflare-pipelines_r2_data_catalogTable.table_name`; string, required) — Table name
      - `token` (`cloudflare-pipelines_r2_data_catalogTable.token`; string, required) — Authentication token
        - format: `var-str` · example: `"\"asdfkj2h34kjhkj\""`
      - `namespace` (`cloudflare-pipelines_r2_data_catalogTable.namespace`; string, optional) — Table namespace
- `format` (`postV4AccountsByAccount_idPipelinesV1Sinks.format`; cloudflare-pipelines\_SinkFormat, optional) — Defines the output data format of a sink.
  - one of the following:
    - `cloudflare-pipelines_SinkJsonFormat` (`json`)
      - `type` (`cloudflare-pipelines_SinkJsonFormat.type`; string, required)
        - one of `"json"`
      - `decimal_encoding` (`cloudflare-pipelines_SinkJsonFormat.decimal_encoding`; string, optional)
        - one of `"number"`, `"string"`, `"bytes"`
      - `timestamp_format` (`cloudflare-pipelines_SinkJsonFormat.timestamp_format`; string, optional)
        - one of `"rfc3339"`, `"unix_millis"`
      - `unstructured` (`cloudflare-pipelines_SinkJsonFormat.unstructured`; boolean, optional)
      - `compression` (`cloudflare-pipelines_SinkJsonFormat.compression`; string, optional) — Specifies the compression applied to JSON sink output.
        - one of `"uncompressed"`, `"gzip"` · default: `"uncompressed"`
    - `cloudflare-pipelines_SinkParquetFormat` (`parquet`)
      - `type` (`cloudflare-pipelines_SinkParquetFormat.type`; string, required)
        - one of `"parquet"`
      - `compression` (`cloudflare-pipelines_SinkParquetFormat.compression`; string, optional)
        - one of `"uncompressed"`, `"snappy"`, `"gzip"`, `"zstd"`, `"lz4"`
      - `row_group_bytes` (`cloudflare-pipelines_SinkParquetFormat.row_group_bytes`; integer, optional, nullable)
        - format: `int64` · minimum: `0`
  - discriminator: `type`
- `schema` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema`; object, optional) — Defines the schema of the events in the data stream.
  - `fields` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields`; array of cloudflare-pipelines\_SourceField, optional)
    - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.name`; string, required)
    - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.metadata_key`; string, optional, nullable)
    - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.required`; boolean, optional)
    - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.sql_name`; string, optional)
    - and one of the following:
      - `Int32`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.1.type`; string, required)
          - one of `"int32"`
      - `Int64`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.2.type`; string, required)
          - one of `"int64"`
      - `Float32`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.3.type`; string, required)
          - one of `"float32"`
      - `Float64`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.4.type`; string, required)
          - one of `"float64"`
      - `Bool`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.5.type`; string, required)
          - one of `"bool"`
      - `String`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.6.type`; string, required)
          - one of `"string"`
      - `Binary`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.7.type`; string, required)
          - one of `"binary"`
      - `Timestamp`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.8.type`; string, required)
          - one of `"timestamp"`
        - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.8.unit`; string, optional)
          - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
      - `Json`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.9.type`; string, required)
          - one of `"json"`
      - `Struct`
        - `fields` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields`; array of cloudflare-pipelines\_SourceField, required)
          - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.name`; string, required)
          - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.metadata_key`; string, optional, nullable)
          - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.required`; boolean, optional)
          - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.sql_name`; string, optional)
          - and one of the following:
            - `Int32`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.1.type`; string, required)
                - one of `"int32"`
            - `Int64`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.2.type`; string, required)
                - one of `"int64"`
            - `Float32`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.3.type`; string, required)
                - one of `"float32"`
            - `Float64`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.4.type`; string, required)
                - one of `"float64"`
            - `Bool`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.5.type`; string, required)
                - one of `"bool"`
            - `String`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.6.type`; string, required)
                - one of `"string"`
            - `Binary`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.7.type`; string, required)
                - one of `"binary"`
            - `Timestamp`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.8.type`; string, required)
                - one of `"timestamp"`
              - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.8.unit`; string, optional)
                - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
            - `Json`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.9.type`; string, required)
                - one of `"json"`
            - `Struct`
            - `List`
              - `items` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items`; cloudflare-pipelines\_SourceField, required)
                - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.name`; string, required)
                - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.metadata_key`; string, optional, nullable)
                - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.required`; boolean, optional)
                - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.sql_name`; string, optional)
                - and one of the following:
                  - `Int32`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.1.type`; string, required)
                      - one of `"int32"`
                  - `Int64`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.2.type`; string, required)
                      - one of `"int64"`
                  - `Float32`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.3.type`; string, required)
                      - one of `"float32"`
                  - `Float64`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.4.type`; string, required)
                      - one of `"float64"`
                  - `Bool`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.5.type`; string, required)
                      - one of `"bool"`
                  - `String`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.6.type`; string, required)
                      - one of `"string"`
                  - `Binary`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.7.type`; string, required)
                      - one of `"binary"`
                  - `Timestamp`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.8.type`; string, required)
                      - one of `"timestamp"`
                    - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.8.unit`; string, optional)
                      - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                  - `Json`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.items.9.type`; string, required)
                      - one of `"json"`
                  - `Struct`
                  - `List`
                - discriminator: `type`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.fields.11.type`; string, required)
                - one of `"list"`
          - discriminator: `type`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.type`; string, required)
          - one of `"struct"`
        - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.10.name`; string, optional, nullable)
      - `List`
        - `items` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items`; cloudflare-pipelines\_SourceField, required)
          - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.name`; string, required)
          - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.metadata_key`; string, optional, nullable)
          - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.required`; boolean, optional)
          - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.sql_name`; string, optional)
          - and one of the following:
            - `Int32`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.1.type`; string, required)
                - one of `"int32"`
            - `Int64`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.2.type`; string, required)
                - one of `"int64"`
            - `Float32`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.3.type`; string, required)
                - one of `"float32"`
            - `Float64`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.4.type`; string, required)
                - one of `"float64"`
            - `Bool`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.5.type`; string, required)
                - one of `"bool"`
            - `String`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.6.type`; string, required)
                - one of `"string"`
            - `Binary`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.7.type`; string, required)
                - one of `"binary"`
            - `Timestamp`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.8.type`; string, required)
                - one of `"timestamp"`
              - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.8.unit`; string, optional)
                - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
            - `Json`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.9.type`; string, required)
                - one of `"json"`
            - `Struct`
              - `fields` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields`; array of cloudflare-pipelines\_SourceField, required)
                - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.name`; string, required)
                - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.metadata_key`; string, optional, nullable)
                - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.required`; boolean, optional)
                - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.sql_name`; string, optional)
                - and one of the following:
                  - `Int32`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.1.type`; string, required)
                      - one of `"int32"`
                  - `Int64`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.2.type`; string, required)
                      - one of `"int64"`
                  - `Float32`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.3.type`; string, required)
                      - one of `"float32"`
                  - `Float64`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.4.type`; string, required)
                      - one of `"float64"`
                  - `Bool`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.5.type`; string, required)
                      - one of `"bool"`
                  - `String`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.6.type`; string, required)
                      - one of `"string"`
                  - `Binary`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.7.type`; string, required)
                      - one of `"binary"`
                  - `Timestamp`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.8.type`; string, required)
                      - one of `"timestamp"`
                    - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.8.unit`; string, optional)
                      - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                  - `Json`
                    - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.fields.9.type`; string, required)
                      - one of `"json"`
                  - `Struct`
                  - `List`
                - discriminator: `type`
              - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.type`; string, required)
                - one of `"struct"`
              - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.items.10.name`; string, optional, nullable)
            - `List`
          - discriminator: `type`
        - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.fields.11.type`; string, required)
          - one of `"list"`
    - discriminator: `type`
  - `inferred` (`postV4AccountsByAccount_idPipelinesV1Sinks.schema.inferred`; boolean, optional, nullable)

## Example request

```json
{
  "config": {
    "account_id": "string",
    "bucket": "string",
    "credentials": {
      "access_key_id": "string",
      "secret_access_key": "string"
    },
    "file_naming": {
      "prefix": "string",
      "strategy": "serial",
      "suffix": "string"
    },
    "jurisdiction": "string",
    "partitioning": {
      "time_pattern": "year=%Y/month=%m/day=%d/hour=%H"
    },
    "path": "string",
    "rolling_policy": {
      "file_size_bytes": 0,
      "inactivity_seconds": 1,
      "interval_seconds": 1
    }
  },
  "format": {
    "decimal_encoding": "number",
    "timestamp_format": "rfc3339",
    "unstructured": true,
    "compression": "uncompressed",
    "type": "json"
  },
  "name": "my_sink",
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
  "type": "r2"
}
```

## Code samples

### cf CLI

```cf
cf pipelines sinks create \
    --name <name> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/sinks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"my_sink","type":"r2"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sink = await client.pipelines.sinks.create({
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
  name: 'my_sink',
  type: 'r2',
});

console.log(sink.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sink = client.pipelines.sinks.create(
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
    name="my_sink",
    type="r2",
)
print(sink.id)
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
  sink, err := client.Pipelines.Sinks.New(context.TODO(), pipelines.SinkNewParams{
    AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("my_sink"),
    Type: cloudflare.F(pipelines.SinkNewParamsTypeR2),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sink.ID)
}

```

### Terraform

```terraform
resource "cloudflare_pipeline_sink" "example_pipeline_sink" {
  account_id = "0123105f4ecef8ad9ca31a8372d0c353"
  name = "my_sink"
  type = "r2"
  config = {
    account_id = "account_id"
    bucket = "bucket"
    credentials = {
      access_key_id = "access_key_id"
      secret_access_key = "secret_access_key"
    }
    file_naming = {
      prefix = "prefix"
      strategy = "serial"
      suffix = "suffix"
    }
    jurisdiction = "jurisdiction"
    partitioning = {
      time_pattern = "year=%Y/month=%m/day=%d/hour=%H"
    }
    path = "path"
    rolling_policy = {
      file_size_bytes = 0
      inactivity_seconds = 1
      interval_seconds = 1
    }
  }
  format = {
    type = "json"
    compression = "uncompressed"
    decimal_encoding = "number"
    timestamp_format = "rfc3339"
    unstructured = true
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
}

# Import an existing cloudflare_pipeline_sink:
# terraform import cloudflare_pipeline_sink.example '<account_id>/<sink_id>'
```

## Responses

### 200

Indicates a successfully created Sink.

#### Example

```json
{
  "result": {
    "config": {
      "account_id": "string",
      "bucket": "string",
      "credentials": {
        "access_key_id": "string",
        "secret_access_key": "string"
      },
      "file_naming": {
        "prefix": "string",
        "strategy": "serial",
        "suffix": "string"
      },
      "jurisdiction": "string",
      "partitioning": {
        "time_pattern": "year=%Y/month=%m/day=%d/hour=%H"
      },
      "path": "string",
      "rolling_policy": {
        "file_size_bytes": 0,
        "inactivity_seconds": 1,
        "interval_seconds": 1
      }
    },
    "created_at": "2019-08-24T14:15:22Z",
    "format": {
      "decimal_encoding": "number",
      "timestamp_format": "rfc3339",
      "unstructured": true,
      "compression": "uncompressed",
      "type": "json"
    },
    "id": "01234567890123457689012345678901",
    "modified_at": "2019-08-24T14:15:22Z",
    "name": "my_sink",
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
    "type": "r2"
  },
  "success": true
}
```

- `result` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result`; object, required)
  - `created_at` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.id`; string, required) — Indicates a unique identifier for this sink.
    - example: `"01234567890123457689012345678901"`
  - `modified_at` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.name`; string, required) — Defines the name of the Sink.
    - maxLength: `128` · minLength: `1` · example: `"my_sink"`
  - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.type`; string, required) — Specifies the type of sink.
    - one of `"r2"`, `"r2_data_catalog"`, `"basin_catalog"` · example: `"r2"`
  - `config` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.config`; one of, optional)
    - every option has:
      - `rolling_policy` (`<option>.rolling_policy`; object, optional) — Rolling policy for file sinks (when & why to close a file and open a new one).
        - `file_size_bytes` (`<option>.rolling_policy.file_size_bytes`; integer, optional) — Files will be rolled after reaching this number of bytes
          - format: `uint64` · minimum: `0`
        - `inactivity_seconds` (`<option>.rolling_policy.inactivity_seconds`; integer, optional) — Number of seconds of inactivity to wait before rolling over to a new file
          - format: `uint64` · minimum: `1`
        - `interval_seconds` (`<option>.rolling_policy.interval_seconds`; integer, optional) — Number of seconds to wait before rolling over to a new file
          - format: `uint64` · minimum: `1`
    - one of the following, each adding:
      - `cloudflare-pipelines_r2Table`
        - `account_id` (`cloudflare-pipelines_r2Table.account_id`; string, required) — Cloudflare Account ID for the bucket
        - `bucket` (`cloudflare-pipelines_r2Table.bucket`; string, required) — R2 Bucket to write to
        - `credentials` (`cloudflare-pipelines_r2Table.credentials`; object, required)
          - `access_key_id` (`cloudflare-pipelines_r2Table.credentials.access_key_id`; string, required) — Cloudflare Account ID for the bucket
            - format: `var-str`
          - `secret_access_key` (`cloudflare-pipelines_r2Table.credentials.secret_access_key`; string, required) — Cloudflare Account ID for the bucket
            - format: `var-str`
        - `file_naming` (`cloudflare-pipelines_r2Table.file_naming`; object, optional) — Controls filename prefix/suffix and strategy.
          - `prefix` (`cloudflare-pipelines_r2Table.file_naming.prefix`; string, optional) — The prefix to use in file name. i.e prefix-<uuid>.parquet
          - `strategy` (`cloudflare-pipelines_r2Table.file_naming.strategy`; string, optional) — Filename generation strategy.
            - one of `"serial"`, `"uuid"`, `"uuid_v7"`, `"ulid"`
          - `suffix` (`cloudflare-pipelines_r2Table.file_naming.suffix`; string, optional) — This will overwrite the default file suffix. i.e .parquet, use with caution
        - `jurisdiction` (`cloudflare-pipelines_r2Table.jurisdiction`; string, optional) — Jurisdiction this bucket is hosted in
        - `partitioning` (`cloudflare-pipelines_r2Table.partitioning`; object, optional) — Data-layout partitioning for sinks.
          - `time_pattern` (`cloudflare-pipelines_r2Table.partitioning.time_pattern`; string, optional) — The pattern of the date string
            - example: `"year=%Y/month=%m/day=%d/hour=%H"`
        - `path` (`cloudflare-pipelines_r2Table.path`; string, optional) — Subpath within the bucket to write to
      - `cloudflare-pipelines_r2_data_catalogTable`
        - `account_id` (`cloudflare-pipelines_r2_data_catalogTable.account_id`; string, required) — Cloudflare Account ID
          - format: `uri` · example: `"6791973bbe876d621f9e557f891e90b3"`
        - `bucket` (`cloudflare-pipelines_r2_data_catalogTable.bucket`; string, required) — The R2 Bucket that hosts this catalog
          - example: `"my-bucket"`
        - `table_name` (`cloudflare-pipelines_r2_data_catalogTable.table_name`; string, required) — Table name
        - `token` (`cloudflare-pipelines_r2_data_catalogTable.token`; string, required) — Authentication token
          - format: `var-str` · example: `"\"asdfkj2h34kjhkj\""`
        - `namespace` (`cloudflare-pipelines_r2_data_catalogTable.namespace`; string, optional) — Table namespace
  - `format` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.format`; cloudflare-pipelines\_SinkFormat, optional) — Defines the output data format of a sink.
    - one of the following:
      - `cloudflare-pipelines_SinkJsonFormat` (`json`)
        - `type` (`cloudflare-pipelines_SinkJsonFormat.type`; string, required)
          - one of `"json"`
        - `decimal_encoding` (`cloudflare-pipelines_SinkJsonFormat.decimal_encoding`; string, optional)
          - one of `"number"`, `"string"`, `"bytes"`
        - `timestamp_format` (`cloudflare-pipelines_SinkJsonFormat.timestamp_format`; string, optional)
          - one of `"rfc3339"`, `"unix_millis"`
        - `unstructured` (`cloudflare-pipelines_SinkJsonFormat.unstructured`; boolean, optional)
        - `compression` (`cloudflare-pipelines_SinkJsonFormat.compression`; string, optional) — Specifies the compression applied to JSON sink output.
          - one of `"uncompressed"`, `"gzip"` · default: `"uncompressed"`
      - `cloudflare-pipelines_SinkParquetFormat` (`parquet`)
        - `type` (`cloudflare-pipelines_SinkParquetFormat.type`; string, required)
          - one of `"parquet"`
        - `compression` (`cloudflare-pipelines_SinkParquetFormat.compression`; string, optional)
          - one of `"uncompressed"`, `"snappy"`, `"gzip"`, `"zstd"`, `"lz4"`
        - `row_group_bytes` (`cloudflare-pipelines_SinkParquetFormat.row_group_bytes`; integer, optional, nullable)
          - format: `int64` · minimum: `0`
    - discriminator: `type`
  - `schema` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema`; object, optional) — Defines the schema of the events in the data stream.
    - `fields` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields`; array of cloudflare-pipelines\_SourceField, optional)
      - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.name`; string, required)
      - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.metadata_key`; string, optional, nullable)
      - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.required`; boolean, optional)
      - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.sql_name`; string, optional)
      - and one of the following:
        - `Int32`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.1.type`; string, required)
            - one of `"int32"`
        - `Int64`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.2.type`; string, required)
            - one of `"int64"`
        - `Float32`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.3.type`; string, required)
            - one of `"float32"`
        - `Float64`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.4.type`; string, required)
            - one of `"float64"`
        - `Bool`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.5.type`; string, required)
            - one of `"bool"`
        - `String`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.6.type`; string, required)
            - one of `"string"`
        - `Binary`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.7.type`; string, required)
            - one of `"binary"`
        - `Timestamp`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.8.type`; string, required)
            - one of `"timestamp"`
          - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.8.unit`; string, optional)
            - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
        - `Json`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.9.type`; string, required)
            - one of `"json"`
        - `Struct`
          - `fields` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields`; array of cloudflare-pipelines\_SourceField, required)
            - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.name`; string, required)
            - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.metadata_key`; string, optional, nullable)
            - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.required`; boolean, optional)
            - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.sql_name`; string, optional)
            - and one of the following:
              - `Int32`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.1.type`; string, required)
                  - one of `"int32"`
              - `Int64`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.2.type`; string, required)
                  - one of `"int64"`
              - `Float32`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.3.type`; string, required)
                  - one of `"float32"`
              - `Float64`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.4.type`; string, required)
                  - one of `"float64"`
              - `Bool`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.5.type`; string, required)
                  - one of `"bool"`
              - `String`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.6.type`; string, required)
                  - one of `"string"`
              - `Binary`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.7.type`; string, required)
                  - one of `"binary"`
              - `Timestamp`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.8.type`; string, required)
                  - one of `"timestamp"`
                - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.8.unit`; string, optional)
                  - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
              - `Json`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.9.type`; string, required)
                  - one of `"json"`
              - `Struct`
              - `List`
                - `items` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items`; cloudflare-pipelines\_SourceField, required)
                  - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.name`; string, required)
                  - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.metadata_key`; string, optional, nullable)
                  - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.required`; boolean, optional)
                  - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.sql_name`; string, optional)
                  - and one of the following:
                    - `Int32`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.1.type`; string, required)
                        - one of `"int32"`
                    - `Int64`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.2.type`; string, required)
                        - one of `"int64"`
                    - `Float32`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.3.type`; string, required)
                        - one of `"float32"`
                    - `Float64`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.4.type`; string, required)
                        - one of `"float64"`
                    - `Bool`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.5.type`; string, required)
                        - one of `"bool"`
                    - `String`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.6.type`; string, required)
                        - one of `"string"`
                    - `Binary`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.7.type`; string, required)
                        - one of `"binary"`
                    - `Timestamp`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.8.type`; string, required)
                        - one of `"timestamp"`
                      - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.8.unit`; string, optional)
                        - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                    - `Json`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.items.9.type`; string, required)
                        - one of `"json"`
                    - `Struct`
                    - `List`
                  - discriminator: `type`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.fields.11.type`; string, required)
                  - one of `"list"`
            - discriminator: `type`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.type`; string, required)
            - one of `"struct"`
          - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.10.name`; string, optional, nullable)
        - `List`
          - `items` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items`; cloudflare-pipelines\_SourceField, required)
            - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.name`; string, required)
            - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.metadata_key`; string, optional, nullable)
            - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.required`; boolean, optional)
            - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.sql_name`; string, optional)
            - and one of the following:
              - `Int32`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.1.type`; string, required)
                  - one of `"int32"`
              - `Int64`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.2.type`; string, required)
                  - one of `"int64"`
              - `Float32`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.3.type`; string, required)
                  - one of `"float32"`
              - `Float64`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.4.type`; string, required)
                  - one of `"float64"`
              - `Bool`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.5.type`; string, required)
                  - one of `"bool"`
              - `String`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.6.type`; string, required)
                  - one of `"string"`
              - `Binary`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.7.type`; string, required)
                  - one of `"binary"`
              - `Timestamp`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.8.type`; string, required)
                  - one of `"timestamp"`
                - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.8.unit`; string, optional)
                  - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
              - `Json`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.9.type`; string, required)
                  - one of `"json"`
              - `Struct`
                - `fields` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields`; array of cloudflare-pipelines\_SourceField, required)
                  - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.name`; string, required)
                  - `metadata_key` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.metadata_key`; string, optional, nullable)
                  - `required` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.required`; boolean, optional)
                  - `sql_name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.sql_name`; string, optional)
                  - and one of the following:
                    - `Int32`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.1.type`; string, required)
                        - one of `"int32"`
                    - `Int64`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.2.type`; string, required)
                        - one of `"int64"`
                    - `Float32`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.3.type`; string, required)
                        - one of `"float32"`
                    - `Float64`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.4.type`; string, required)
                        - one of `"float64"`
                    - `Bool`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.5.type`; string, required)
                        - one of `"bool"`
                    - `String`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.6.type`; string, required)
                        - one of `"string"`
                    - `Binary`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.7.type`; string, required)
                        - one of `"binary"`
                    - `Timestamp`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.8.type`; string, required)
                        - one of `"timestamp"`
                      - `unit` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.8.unit`; string, optional)
                        - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                    - `Json`
                      - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.fields.9.type`; string, required)
                        - one of `"json"`
                    - `Struct`
                    - `List`
                  - discriminator: `type`
                - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.type`; string, required)
                  - one of `"struct"`
                - `name` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.items.10.name`; string, optional, nullable)
              - `List`
            - discriminator: `type`
          - `type` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.fields.11.type`; string, required)
            - one of `"list"`
      - discriminator: `type`
    - `inferred` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.result.schema.inferred`; boolean, optional, nullable)
- `success` (`postV4AccountsByAccount_idPipelinesV1Sinks.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in creating a Sink.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/sinks/methods/create/index.md
