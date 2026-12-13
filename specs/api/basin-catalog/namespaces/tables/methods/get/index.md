---
title: "Get table details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get table details

Path: API Reference › Basin Catalog › Namespaces › Tables

`GET /accounts/{account_id}/basin-catalog/{bucket_name}/namespaces/{namespace}/tables/{table_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/namespaces/{namespace}/tables/{table_name}`

Returns full Apache Iceberg metadata for a single table: schema,
partition specs, sort orders, properties, and recent snapshot history.
Designed for catalog introspection UIs that need per-table details
without holding R2 credentials.

The `metadata.snapshots`, `metadata.snapshot-log`, and
`metadata.metadata-log` arrays are pruned to the most recent 10
entries by `timestamp-ms`. Use `total_snapshots` and
`returned_snapshots` to surface the truncation to end users.

Accepted token permissions (at least one required): `Workers R2 SQL Read`, `Workers R2 Data Catalog Write`, `Workers R2 Data Catalog Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-get-table.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-get-table.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`
- `namespace` (`basin-get-table.path.namespace`; string, required) — The namespace identifier. For nested namespaces, use %1F as separator (e.g., "bronze%1Fanalytics").
  - example: `"bronze"`
- `table_name` (`basin-get-table.path.table_name`; string, required) — The table name within the given namespace.
  - example: `"events"`

## Code samples

### cf CLI

```cf
cf basin-catalog namespaces tables get <table-name> \
    --bucket-name <bucket-name> \
    --namespace <namespace>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/namespaces/$NAMESPACE/tables/$TABLE_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Table details retrieved successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "identifier": {
      "name": "events",
      "namespace": [
        "bronze"
      ]
    },
    "metadata": {
      "current-schema-id": 1,
      "current-snapshot-id": 3055729675574597000,
      "default-spec-id": 0,
      "format-version": 2,
      "location": "s3://my-bucket/__r2_data_catalog/wh-id/table-id",
      "partition-specs": [
        {
          "fields": [
            {
              "field-id": 1000,
              "name": "user_id_bucket",
              "source-id": 1,
              "transform": "bucket[16]"
            }
          ],
          "spec-id": 0
        }
      ],
      "properties": {
        "write.parquet.compression-codec": "zstd"
      },
      "schemas": [
        {
          "type": "struct",
          "fields": [
            {
              "id": 1,
              "name": "user_id",
              "required": true,
              "type": "long"
            }
          ],
          "schema-id": 1
        }
      ],
      "snapshots": [
        {
          "sequence-number": 1,
          "snapshot-id": 3055729675574597000,
          "summary": {
            "operation": "append"
          },
          "timestamp-ms": 1555100955770
        }
      ],
      "table-uuid": "550e8400-e29b-41d4-a716-446655440000"
    },
    "metadata_location": "s3://my-bucket/__r2_data_catalog/wh-id/table-id/metadata/00001-abc.metadata.json",
    "returned_snapshots": 10,
    "table_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "total_snapshots": 122113
  },
  "success": true
}
```

- `errors` (`basin-get-table.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-get-table.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-get-table.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`basin-get-table.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-get-table.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-get-table.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`basin-get-table.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-get-table.response.200.result`; object, optional) — Single-table detail response wrapping standard Iceberg `TableMetadata` with snapshot-pruning counters.
  - `identifier` (`basin-get-table.response.200.result.identifier`; object, required) — Specifies a unique table identifier within a catalog.
    - `name` (`basin-get-table.response.200.result.identifier.name`; string, required) — Specifies the table name.
      - example: `"events"`
    - `namespace` (`basin-get-table.response.200.result.identifier.namespace`; array of string, required) — Specifies the hierarchical namespace parts as an array of strings. For example, ["bronze", "analytics"] represents the namespace "bronze.analytics".
      - example: `["bronze","analytics"]`
  - `metadata` (`basin-get-table.response.200.result.metadata`; object, required) — Contains standard Apache Iceberg table metadata (format version 1 or 2). See https://iceberg.apache.org/spec/#table-metadata-fields for the full field reference. Uses the `s3://` URI scheme for S3 compatibility, regardless of the underlying R2 backend. Limits the `snapshots`, `snapshot-log`, and `metadata-log` arrays to the most recent 10 entries (by `timestamp-ms`). Always keeps the current snapshot (via `current-snapshot-id`) even when it falls outside that window.
    - example: `{"current-schema-id":1,"current-snapshot-id":3055729675574597000,"default-sort-order-id":0,"default-spec-id":0,"format-version":2,"last-column-id":3,"last-sequence-number":34,"last-updated-ms":1602638573590,"location":"s3://my-bucket/__r2_data_catalog/wh-id/table-id","metadata-log":[],"partition-specs":[{"fields":[{"field-id":1000,"name":"user_id_bucket","source-id":1,"transform":"bucket[16]"}],"spec-id":0}],"properties":{"write.parquet.compression-codec":"zstd"},"refs":{"main":{"snapshot-id":3055729675574597000,"type":"branch"}},"schemas":[{"fields":[{"id":1,"name":"user_id","required":true,"type":"long"},{"id":2,"name":"email","required":true,"type":"string"}],"identifier-field-ids":[1],"schema-id":1,"type":"struct"}],"snapshot-log":[{"snapshot-id":3055729675574597000,"timestamp-ms":1555100955770}],"snapshots":[{"manifest-list":"s3://my-bucket/__r2_data_catalog/wh-id/table-id/metadata/snap-3055729675574597004.avro","schema-id":1,"sequence-number":1,"snapshot-id":3055729675574597000,"summary":{"operation":"append"},"timestamp-ms":1555100955770}],"sort-orders":[{"fields":[],"order-id":0}],"table-uuid":"550e8400-e29b-41d4-a716-446655440000"}`
  - `returned_snapshots` (`basin-get-table.response.200.result.returned_snapshots`; integer, required) — Describes the number of snapshots that appear in `metadata.snapshots`. Caps the list at 10 (the most recent by `timestamp-ms`), but if the current snapshot falls outside the recent window, the result includes it in the set, leading to a possible total of 11.
    - minimum: `0` · example: `10`
  - `table_uuid` (`basin-get-table.response.200.result.table_uuid`; string, required) — Contains the Iceberg table UUID, stable across renames.
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `total_snapshots` (`basin-get-table.response.200.result.total_snapshots`; integer, required) — Indicates the total number of snapshots stored for the table, before pruning.
    - minimum: `0` · example: `122113`
  - `metadata_location` (`basin-get-table.response.200.result.metadata_location`; string, optional) — Specifies the S3-compatible URI to the current Iceberg metadata file in R2. Omitted for staged tables that have not yet been committed.
    - example: `"s3://my-bucket/__r2_data_catalog/wh-id/table-id/metadata/00001-abc.metadata.json"`

### 400

Bad request (e.g., malformed namespace).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-table.response.400.errors`; array of object, optional)
  - `code` (`basin-get-table.response.400.errors.code`; integer, optional)
  - `message` (`basin-get-table.response.400.errors.message`; string, optional)
- `messages` (`basin-get-table.response.400.messages`; array of object, optional)
- `success` (`basin-get-table.response.400.success`; boolean, optional)
  - one of `false`

### 401

Authentication failed.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-table.response.401.errors`; array of object, optional)
  - `code` (`basin-get-table.response.401.errors.code`; integer, optional)
  - `message` (`basin-get-table.response.401.errors.message`; string, optional)
- `messages` (`basin-get-table.response.401.messages`; array of object, optional)
- `success` (`basin-get-table.response.401.success`; boolean, optional)
  - one of `false`

### 403

Forbidden — JWT claims do not match account.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-table.response.403.errors`; array of object, optional)
  - `code` (`basin-get-table.response.403.errors.code`; integer, optional)
  - `message` (`basin-get-table.response.403.errors.message`; string, optional)
- `messages` (`basin-get-table.response.403.messages`; array of object, optional)
- `success` (`basin-get-table.response.403.success`; boolean, optional)
  - one of `false`

### 404

Catalog, namespace, or table not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-table.response.404.errors`; array of object, optional)
  - `code` (`basin-get-table.response.404.errors.code`; integer, optional)
  - `message` (`basin-get-table.response.404.errors.message`; string, optional)
- `messages` (`basin-get-table.response.404.messages`; array of object, optional)
- `success` (`basin-get-table.response.404.success`; boolean, optional)
  - one of `false`

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-get-table.response.500.errors`; array of object, optional)
  - `code` (`basin-get-table.response.500.errors.code`; integer, optional)
  - `message` (`basin-get-table.response.500.errors.message`; string, optional)
- `messages` (`basin-get-table.response.500.messages`; array of object, optional)
- `success` (`basin-get-table.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/namespaces/tables/methods/get/index.md
