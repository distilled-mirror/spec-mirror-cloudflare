---
title: "Update Pipeline Tables"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Pipeline Tables

Path: API Reference › Pipelines

`POST /accounts/{account_id}/pipelines/v1/pipelines/{pipeline_id}/update_tables`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/pipelines/{pipeline_id}/update_tables`

Move a Pipeline to the latest version of every stream and sink it uses, such as after updating a Sink. A running Pipeline restarts on the latest versions from a final checkpoint; a paused or stopped Pipeline uses them once it starts.

Accepted token permissions (at least one required): `Pipelines Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `pipeline_id` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.path.pipeline_id`; string, required) — Specifies the public ID of the pipeline.
  - maxLength: `32` · minLength: `32` · example: `"043e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf pipelines update-tables <pipeline-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/pipelines/$PIPELINE_ID/update_tables \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Indicates that the Pipeline was moved to the latest table versions.

#### Example

```json
{
  "result": {
    "created_at": "string",
    "failure_reason": "string",
    "id": "01234567890123457689012345678901",
    "modified_at": "string",
    "name": "my_pipeline",
    "outdated": false,
    "sql": "insert into sink select * from source;",
    "status": "string",
    "tables": [
      {
        "id": "1c9200d5872c018bb34e93e2cd8a438e",
        "latest": 5,
        "name": "my_table",
        "type": "stream",
        "version": 4
      }
    ]
  },
  "success": true
}
```

- `result` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result`; object, required)
  - `created_at` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.created_at`; string, required)
  - `id` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.id`; string, required) — Indicates a unique identifier for this pipeline.
    - example: `"01234567890123457689012345678901"`
  - `modified_at` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.modified_at`; string, required)
  - `name` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.name`; string, required) — Indicates the name of the Pipeline.
    - maxLength: `128` · minLength: `1` · example: `"my_pipeline"`
  - `outdated` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.outdated`; boolean, required) — Indicates that a stream or sink has a newer version than the one this pipeline uses. Update Pipeline Tables moves the pipeline to the latest versions.
    - example: `false`
  - `sql` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.sql`; string, required) — Specifies SQL for the Pipeline processing flow.
    - example: `"insert into sink select * from source;"`
  - `status` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.status`; string, required) — Indicates the current status of the Pipeline.
  - `tables` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.tables`; array of object, required) — List of streams and sinks used by this pipeline.
    - `id` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.tables.id`; string, required) — Unique identifier for the connection (stream or sink).
      - example: `"1c9200d5872c018bb34e93e2cd8a438e"`
    - `latest` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.tables.latest`; integer, required) — Latest available version of the connection.
      - example: `5`
    - `name` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.tables.name`; string, required) — Name of the connection.
      - maxLength: `128` · minLength: `1` · example: `"my_table"`
    - `type` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.tables.type`; string, required) — Type of the connection.
      - one of `"stream"`, `"sink"` · example: `"stream"`
    - `version` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.tables.version`; integer, required) — Current version of the connection used by this pipeline.
      - example: `4`
  - `failure_reason` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.result.failure_reason`; string, optional) — Indicates the reason for the failure of the Pipeline.
- `success` (`postV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_idUpdateTables.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in updating the Pipeline's tables. Returns 400 when the Pipeline ID is malformed, 404 when the Pipeline does not exist, 409 when its tables changed during the update, and 422 when its SQL does not plan against the latest table versions.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/methods/update-tables/index.md
