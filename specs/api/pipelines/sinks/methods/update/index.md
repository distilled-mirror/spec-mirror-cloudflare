---
title: "Update Sink"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Sink

Path: API Reference › Pipelines › Sinks

`PATCH /accounts/{account_id}/pipelines/v1/sinks/{sink_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/sinks/{sink_id}`

Update a Sink's credentials or rolling policy, creating a new version of the Sink. Only `credentials` and `rolling_policy` (R2) or `token` and `rolling_policy` (Basin Catalog, including Sinks created with the legacy `r2_data_catalog` type) can be changed; omitted fields keep their current values. Secrets are never returned in responses. Pipelines that use the Sink keep their current version until they are moved to the latest one with Update Pipeline Tables.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `sink_id` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.path.sink_id`; string, required) — Specifies the publid ID of the sink.
  - maxLength: `32` · minLength: `32` · example: `"0223105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `config` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.config`; any of, required) — Defines the Sink configuration fields to change. At least one field is required; omitted fields keep their current values.
  - every option has:
    - `rolling_policy` (`<option>.rolling_policy`; object, optional) — Rolling policy for file sinks (when & why to close a file and open a new one).
      - `file_size_bytes` (`<option>.rolling_policy.file_size_bytes`; integer, optional) — Files will be rolled after reaching this number of bytes
        - format: `uint64` · minimum: `0`
      - `inactivity_seconds` (`<option>.rolling_policy.inactivity_seconds`; integer, optional) — Number of seconds of inactivity to wait before rolling over to a new file
        - format: `uint64` · minimum: `1`
      - `interval_seconds` (`<option>.rolling_policy.interval_seconds`; integer, optional) — Number of seconds to wait before rolling over to a new file
        - format: `uint64` · minimum: `1`
  - any of the following, each adding:
    - `cloudflare-pipelines_r2TableUpdate`
      - `credentials` (`cloudflare-pipelines_r2TableUpdate.credentials`; object, optional) — R2 credentials to change. Omitted fields keep their current values.
        - `access_key_id` (`cloudflare-pipelines_r2TableUpdate.credentials.access_key_id`; string, optional) — R2 Access Key ID
          - format: `var-str`
        - `secret_access_key` (`cloudflare-pipelines_r2TableUpdate.credentials.secret_access_key`; string, optional) — R2 Secret Access Key
          - format: `var-str`
    - `cloudflare-pipelines_basin_catalogTableUpdate`
      - `token` (`cloudflare-pipelines_basin_catalogTableUpdate.token`; string, optional) — Authentication token
        - format: `var-str` · example: `"\"asdfkj2h34kjhkj\""`

## Example request

```json
{
  "config": {
    "credentials": {
      "access_key_id": "string",
      "secret_access_key": "string"
    },
    "rolling_policy": {
      "file_size_bytes": 0,
      "inactivity_seconds": 1,
      "interval_seconds": 1
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf pipelines sinks update <sink-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/sinks/$SINK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"config":{}}'
```

## Responses

### 200

Indicates a successfully updated Sink.

#### Example

```json
{
  "result": {
    "config": {
      "account_id": "string",
      "bucket": "string",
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
    "latest": 2,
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
    "type": "r2",
    "used_by": [
      {
        "href": "http://example.com",
        "id": "01234567890123457689012345678901",
        "type": "pipeline"
      }
    ],
    "version": 2
  },
  "success": true
}
```

- `result` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result`; object, required)
  - `created_at` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.id`; string, required) — Indicates a unique identifier for this sink.
    - example: `"01234567890123457689012345678901"`
  - `latest` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.latest`; integer, required) — Indicates the latest version of this sink.
    - example: `2`
  - `modified_at` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.name`; string, required) — Defines the name of the Sink.
    - maxLength: `128` · minLength: `1` · example: `"my_sink"`
  - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.type`; string, required) — Specifies the type of sink.
    - one of `"r2"`, `"r2_data_catalog"`, `"basin_catalog"` · example: `"r2"`
  - `version` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.version`; integer, required) — Indicates the version of this sink.
    - example: `2`
  - `config` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.config`; one of, optional) — Defines the configuration of the R2 Sink.
    - every option has:
      - `rolling_policy` (`<option>.rolling_policy`; object, optional) — Rolling policy for file sinks (when & why to close a file and open a new one).
        - `file_size_bytes` (`<option>.rolling_policy.file_size_bytes`; integer, optional) — Files will be rolled after reaching this number of bytes
          - format: `uint64` · minimum: `0`
        - `inactivity_seconds` (`<option>.rolling_policy.inactivity_seconds`; integer, optional) — Number of seconds of inactivity to wait before rolling over to a new file
          - format: `uint64` · minimum: `1`
        - `interval_seconds` (`<option>.rolling_policy.interval_seconds`; integer, optional) — Number of seconds to wait before rolling over to a new file
          - format: `uint64` · minimum: `1`
    - one of the following, each adding:
      - `cloudflare-pipelines_r2TablePublic`
        - `account_id` (`cloudflare-pipelines_r2TablePublic.account_id`; string, required) — Cloudflare Account ID for the bucket
        - `bucket` (`cloudflare-pipelines_r2TablePublic.bucket`; string, required) — R2 Bucket to write to
        - `file_naming` (`cloudflare-pipelines_r2TablePublic.file_naming`; object, optional) — Controls filename prefix/suffix and strategy.
          - `prefix` (`cloudflare-pipelines_r2TablePublic.file_naming.prefix`; string, optional) — The prefix to use in file name. i.e prefix-<uuid>.parquet
          - `strategy` (`cloudflare-pipelines_r2TablePublic.file_naming.strategy`; string, optional) — Filename generation strategy.
            - one of `"serial"`, `"uuid"`, `"uuid_v7"`, `"ulid"`
          - `suffix` (`cloudflare-pipelines_r2TablePublic.file_naming.suffix`; string, optional) — This will overwrite the default file suffix. i.e .parquet, use with caution
        - `jurisdiction` (`cloudflare-pipelines_r2TablePublic.jurisdiction`; string, optional) — Jurisdiction this bucket is hosted in
        - `partitioning` (`cloudflare-pipelines_r2TablePublic.partitioning`; object, optional) — Data-layout partitioning for sinks.
          - `time_pattern` (`cloudflare-pipelines_r2TablePublic.partitioning.time_pattern`; string, optional) — The pattern of the date string
            - example: `"year=%Y/month=%m/day=%d/hour=%H"`
        - `path` (`cloudflare-pipelines_r2TablePublic.path`; string, optional) — Subpath within the bucket to write to
      - `cloudflare-pipelines_r2_data_catalogTablePublic`
        - `account_id` (`cloudflare-pipelines_r2_data_catalogTablePublic.account_id`; string, required) — Cloudflare Account ID
          - format: `uri` · example: `"6791973bbe876d621f9e557f891e90b3"`
        - `bucket` (`cloudflare-pipelines_r2_data_catalogTablePublic.bucket`; string, required) — The R2 Bucket that hosts this catalog
          - example: `"my-bucket"`
        - `table_name` (`cloudflare-pipelines_r2_data_catalogTablePublic.table_name`; string, required) — Table name
        - `namespace` (`cloudflare-pipelines_r2_data_catalogTablePublic.namespace`; string, optional) — Table namespace
  - `format` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.format`; cloudflare-pipelines\_SinkFormat, optional) — Defines the output data format of a sink.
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
  - `schema` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema`; object, optional) — Defines the schema of the events in the data stream.
    - `fields` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields`; array of cloudflare-pipelines\_SourceField, optional)
      - `name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.name`; string, required)
      - `metadata_key` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.metadata_key`; string, optional, nullable)
      - `required` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.required`; boolean, optional)
      - `sql_name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.sql_name`; string, optional)
      - and one of the following:
        - `Int32`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.1.type`; string, required)
            - one of `"int32"`
        - `Int64`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.2.type`; string, required)
            - one of `"int64"`
        - `Float32`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.3.type`; string, required)
            - one of `"float32"`
        - `Float64`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.4.type`; string, required)
            - one of `"float64"`
        - `Bool`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.5.type`; string, required)
            - one of `"bool"`
        - `String`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.6.type`; string, required)
            - one of `"string"`
        - `Binary`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.7.type`; string, required)
            - one of `"binary"`
        - `Timestamp`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.8.type`; string, required)
            - one of `"timestamp"`
          - `unit` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.8.unit`; string, optional)
            - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
        - `Json`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.9.type`; string, required)
            - one of `"json"`
        - `Struct`
          - `fields` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields`; array of cloudflare-pipelines\_SourceField, required)
            - `name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.name`; string, required)
            - `metadata_key` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.metadata_key`; string, optional, nullable)
            - `required` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.required`; boolean, optional)
            - `sql_name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.sql_name`; string, optional)
            - and one of the following:
              - `Int32`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.1.type`; string, required)
                  - one of `"int32"`
              - `Int64`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.2.type`; string, required)
                  - one of `"int64"`
              - `Float32`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.3.type`; string, required)
                  - one of `"float32"`
              - `Float64`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.4.type`; string, required)
                  - one of `"float64"`
              - `Bool`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.5.type`; string, required)
                  - one of `"bool"`
              - `String`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.6.type`; string, required)
                  - one of `"string"`
              - `Binary`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.7.type`; string, required)
                  - one of `"binary"`
              - `Timestamp`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.8.type`; string, required)
                  - one of `"timestamp"`
                - `unit` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.8.unit`; string, optional)
                  - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
              - `Json`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.9.type`; string, required)
                  - one of `"json"`
              - `Struct`
              - `List`
                - `items` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items`; cloudflare-pipelines\_SourceField, required)
                  - `name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.name`; string, required)
                  - `metadata_key` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.metadata_key`; string, optional, nullable)
                  - `required` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.required`; boolean, optional)
                  - `sql_name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.sql_name`; string, optional)
                  - and one of the following:
                    - `Int32`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.1.type`; string, required)
                        - one of `"int32"`
                    - `Int64`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.2.type`; string, required)
                        - one of `"int64"`
                    - `Float32`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.3.type`; string, required)
                        - one of `"float32"`
                    - `Float64`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.4.type`; string, required)
                        - one of `"float64"`
                    - `Bool`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.5.type`; string, required)
                        - one of `"bool"`
                    - `String`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.6.type`; string, required)
                        - one of `"string"`
                    - `Binary`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.7.type`; string, required)
                        - one of `"binary"`
                    - `Timestamp`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.8.type`; string, required)
                        - one of `"timestamp"`
                      - `unit` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.8.unit`; string, optional)
                        - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                    - `Json`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.items.9.type`; string, required)
                        - one of `"json"`
                    - `Struct`
                    - `List`
                  - discriminator: `type`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.fields.11.type`; string, required)
                  - one of `"list"`
            - discriminator: `type`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.type`; string, required)
            - one of `"struct"`
          - `name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.10.name`; string, optional, nullable)
        - `List`
          - `items` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items`; cloudflare-pipelines\_SourceField, required)
            - `name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.name`; string, required)
            - `metadata_key` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.metadata_key`; string, optional, nullable)
            - `required` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.required`; boolean, optional)
            - `sql_name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.sql_name`; string, optional)
            - and one of the following:
              - `Int32`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.1.type`; string, required)
                  - one of `"int32"`
              - `Int64`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.2.type`; string, required)
                  - one of `"int64"`
              - `Float32`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.3.type`; string, required)
                  - one of `"float32"`
              - `Float64`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.4.type`; string, required)
                  - one of `"float64"`
              - `Bool`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.5.type`; string, required)
                  - one of `"bool"`
              - `String`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.6.type`; string, required)
                  - one of `"string"`
              - `Binary`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.7.type`; string, required)
                  - one of `"binary"`
              - `Timestamp`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.8.type`; string, required)
                  - one of `"timestamp"`
                - `unit` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.8.unit`; string, optional)
                  - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
              - `Json`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.9.type`; string, required)
                  - one of `"json"`
              - `Struct`
                - `fields` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields`; array of cloudflare-pipelines\_SourceField, required)
                  - `name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.name`; string, required)
                  - `metadata_key` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.metadata_key`; string, optional, nullable)
                  - `required` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.required`; boolean, optional)
                  - `sql_name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.sql_name`; string, optional)
                  - and one of the following:
                    - `Int32`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.1.type`; string, required)
                        - one of `"int32"`
                    - `Int64`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.2.type`; string, required)
                        - one of `"int64"`
                    - `Float32`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.3.type`; string, required)
                        - one of `"float32"`
                    - `Float64`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.4.type`; string, required)
                        - one of `"float64"`
                    - `Bool`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.5.type`; string, required)
                        - one of `"bool"`
                    - `String`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.6.type`; string, required)
                        - one of `"string"`
                    - `Binary`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.7.type`; string, required)
                        - one of `"binary"`
                    - `Timestamp`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.8.type`; string, required)
                        - one of `"timestamp"`
                      - `unit` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.8.unit`; string, optional)
                        - one of `"second"`, `"millisecond"`, `"microsecond"`, `"nanosecond"`
                    - `Json`
                      - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.fields.9.type`; string, required)
                        - one of `"json"`
                    - `Struct`
                    - `List`
                  - discriminator: `type`
                - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.type`; string, required)
                  - one of `"struct"`
                - `name` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.items.10.name`; string, optional, nullable)
              - `List`
            - discriminator: `type`
          - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.fields.11.type`; string, required)
            - one of `"list"`
      - discriminator: `type`
    - `inferred` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.schema.inferred`; boolean, optional, nullable)
  - `used_by` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.used_by`; array of object, optional) — Lists the pipelines that use this sink. Omitted when no pipeline uses it.
    - `href` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.used_by.href`; string, required) — Indicates the API URL of the pipeline.
      - format: `uri`
    - `id` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.used_by.id`; string, required) — Indicates the unique identifier of the pipeline.
      - example: `"01234567890123457689012345678901"`
    - `type` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result.used_by.type`; string, required) — Indicates the type of resource using this sink.
      - one of `"pipeline"` · example: `"pipeline"`
- `success` (`patchV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in updating a Sink. Returns 400 when the request body is malformed, has unknown fields, or has an empty `config`; 404 when the Sink does not exist; 409 when the Sink was updated concurrently; and 422 when the configuration is invalid or changes an immutable field.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/sinks/methods/update/index.md
