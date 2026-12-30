---
title: "List available analytics datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List available analytics datasets

Path: API Reference › Analytics › SQL › Accounts › Introspection

`GET /accounts/{account_id}/analytics/sql/introspection`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/analytics/sql/introspection`

Returns the dataset catalogue for the account in the path. Dataset and column discovery options are identical to the legacy introspection endpoint.

Accepted token permissions (at least one required): `Account Analytics Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`sql-api-introspection-account-scoped.path.account_id`; string, required) — 32-character hexadecimal account identifier (account tag).
  - pattern: `^[a-f0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`

## Query parameters

- `include_columns` (`sql-api-introspection-account-scoped.query.include_columns`; boolean, optional) — Include column metadata for each returned dataset. Defaults to true when `dataset_name` is supplied, false otherwise.
- `include_custom_attributes` (`sql-api-introspection-account-scoped.query.include_custom_attributes`; boolean, optional, deprecated) — Deprecated. Use `include_attributes` instead. Include a capped set of custom attribute names and types observed during the preceding seven days, as `custom_attributes`. Requires a nonempty dataset_name.
  - default: `false`
- `include_attributes` (`sql-api-introspection-account-scoped.query.include_attributes`; boolean, optional) — Include a capped set of attribute names and types observed during the preceding seven days, as `attributes`. Requires a nonempty dataset_name. Replaces `include_custom_attributes`, which is deprecated.
  - default: `false`
- `include_wae` (`sql-api-introspection-account-scoped.query.include_wae`; boolean, optional) — Include Workers Analytics Engine datasets, which are discovered from the account's own data. Set to `false` to return only datasets described from the static catalogue, which avoids that lookup.
  - default: `true`
- `include_lex` (`sql-api-introspection-account-scoped.query.include_lex`; boolean, optional) — Include Log Explorer datasets, which are listed only where the account has them. Set to `false` to return only datasets described from the static catalogue, which avoids that lookup.
  - default: `true`
- `dataset_name` (`sql-api-introspection-account-scoped.query.dataset_name`; string, optional) — Return only the dataset with this exact name. An empty value is treated as if the parameter had been omitted, and does not filter the catalogue. A name that matches no dataset in this deployment's catalogue is rejected with `422`; a dataset that exists but is not describable here is rejected identically, so the two cases cannot be told apart. A Workers Analytics Engine dataset is named in full, as `events.analyticsEngine.<dataset_name>`; the namespace on its own returns every such dataset the account has. A `dataset_name` the account does not have is rejected with `422` like any other unknown name.
  - example: `"events.httpRequests"`

## Code samples

### cf CLI

```cf
cf sql datasets
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/analytics/sql/introspection \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Dataset catalogue returned successfully.

#### Example

```json
{
  "datasets": [
    {
      "attributes": [
        {
          "data_type": "String",
          "name": "string"
        }
      ],
      "category": "HTTP Traffic",
      "columns": [
        {
          "data_type": "String",
          "description": "string",
          "hidden": true,
          "name": "clientRequestPath"
        }
      ],
      "custom_attributes": [
        {
          "data_type": "String",
          "name": "string"
        }
      ],
      "description": "string",
      "hidden": true,
      "kind": {
        "availability": [
          {
            "scope": "account",
            "zone": "023e105f4ecef8ad9ca31a8372d0c353"
          }
        ]
      },
      "name": "events.httpRequests",
      "title": "HTTP Requests"
    }
  ]
}
```

- `datasets` (`sql-api-introspection-account-scoped.response.200.datasets`; array of object, required) — Datasets visible through the Analytics SQL API.
  - `category` (`sql-api-introspection-account-scoped.response.200.datasets.category`; string, required) — Human-readable dataset category from the catalogue metadata.
    - example: `"HTTP Traffic"`
  - `description` (`sql-api-introspection-account-scoped.response.200.datasets.description`; string, required) — Human-readable description of the dataset.
  - `hidden` (`sql-api-introspection-account-scoped.response.200.datasets.hidden`; boolean, required) — Whether the dataset is de-emphasised in catalogue listings. A presentation hint only: a hidden dataset is still returned here and is just as queryable as any other.
  - `kind` (`sql-api-introspection-account-scoped.response.200.datasets.kind`; object, required) — What kind of dataset this is. Determines aggregation rules and sampling behavior. Exactly one of `events`, `states`, or `logs` is present.
    - `availability` (`sql-api-introspection-account-scoped.response.200.datasets.kind.availability`; array of object, optional) — Scopes the dataset is enabled for, as reported by the service that owns it. Absent when availability is not applicable to the dataset.
      - `scope` (`sql-api-introspection-account-scoped.response.200.datasets.kind.availability.scope`; string, required) — Whether the dataset is enabled for the whole account or for a single zone.
        - one of `"account"`, `"zone"`
      - `zone` (`sql-api-introspection-account-scoped.response.200.datasets.kind.availability.zone`; string, optional) — Zone tag. Present only when `scope` is `zone`.
        - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `events` (`sql-api-introspection-account-scoped.response.200.datasets.kind.events`; object, optional) — Row-per-event analytics dataset. Aggregations describe the cumulative effect of those events.
      - `sampling` (`sql-api-introspection-account-scoped.response.200.datasets.kind.events.sampling`; string, required) — Whether the dataset is sampled. `unsampled` means every row is recorded. `adaptive` means Adaptive Bit Rate (ABR) sampling is applied: each stored row represents one or more original events. Aggregates that count, total, or average values (`COUNT(*)`, `countIf`, `SUM`, `AVG`, `topK`) apply the stored sample weight automatically. Do not weight them again by aggregating the weight column itself (usually `sampleInterval`): for example, `SUM(sampleInterval)` applies the weight twice and over-counts. `sumConfidence` applies the same weight on adaptive ClickHouse datasets to estimate a total and its sampling uncertainty; unsampled datasets and Log Explorer are rejected. `sumIfConfidence` estimates the same interval over the rows a condition selects, and reports `sampleSize` for those rows only. `countConfidence` estimates a weighted row count with the same contract, and `countIfConfidence` does the same for the rows a condition selects; use `countIfConfidence(column IS NOT NULL, level)` to estimate a count of non-NULL values. Functions with an explicit weight argument (`quantileWeighted`, `topKWeighted`) use the weight the caller passes.
        - one of `"unsampled"`, `"adaptive"`
    - `logs` (`sql-api-introspection-account-scoped.response.200.datasets.kind.logs`; object, optional) — Row-per-log dataset intended for record retrieval.
      - `sampling` (`sql-api-introspection-account-scoped.response.200.datasets.kind.logs.sampling`; string, required) — Whether the dataset is sampled. `unsampled` means every row is recorded. `adaptive` means Adaptive Bit Rate (ABR) sampling is applied: each stored row represents one or more original events. Aggregates that count, total, or average values (`COUNT(*)`, `countIf`, `SUM`, `AVG`, `topK`) apply the stored sample weight automatically. Do not weight them again by aggregating the weight column itself (usually `sampleInterval`): for example, `SUM(sampleInterval)` applies the weight twice and over-counts. `sumConfidence` applies the same weight on adaptive ClickHouse datasets to estimate a total and its sampling uncertainty; unsampled datasets and Log Explorer are rejected. `sumIfConfidence` estimates the same interval over the rows a condition selects, and reports `sampleSize` for those rows only. `countConfidence` estimates a weighted row count with the same contract, and `countIfConfidence` does the same for the rows a condition selects; use `countIfConfidence(column IS NOT NULL, level)` to estimate a count of non-NULL values. Functions with an explicit weight argument (`quantileWeighted`, `topKWeighted`) use the weight the caller passes.
        - one of `"unsampled"`, `"adaptive"`
    - `states` (`sql-api-introspection-account-scoped.response.200.datasets.kind.states`; object, optional) — Snapshot/state dataset. Only `valid_aggregations` are valid aggregations for this dataset.
      - `sampling` (`sql-api-introspection-account-scoped.response.200.datasets.kind.states.sampling`; string, required) — Whether the dataset is sampled. `unsampled` means every row is recorded. `adaptive` means Adaptive Bit Rate (ABR) sampling is applied: each stored row represents one or more original events. Aggregates that count, total, or average values (`COUNT(*)`, `countIf`, `SUM`, `AVG`, `topK`) apply the stored sample weight automatically. Do not weight them again by aggregating the weight column itself (usually `sampleInterval`): for example, `SUM(sampleInterval)` applies the weight twice and over-counts. `sumConfidence` applies the same weight on adaptive ClickHouse datasets to estimate a total and its sampling uncertainty; unsampled datasets and Log Explorer are rejected. `sumIfConfidence` estimates the same interval over the rows a condition selects, and reports `sampleSize` for those rows only. `countConfidence` estimates a weighted row count with the same contract, and `countIfConfidence` does the same for the rows a condition selects; use `countIfConfidence(column IS NOT NULL, level)` to estimate a count of non-NULL values. Functions with an explicit weight argument (`quantileWeighted`, `topKWeighted`) use the weight the caller passes.
        - one of `"unsampled"`, `"adaptive"`
      - `valid_aggregations` (`sql-api-introspection-account-scoped.response.200.datasets.kind.states.valid_aggregations`; array of string, required) — Which aggregation function names are allowed for this dataset.
        - example: `["count","max"]`
  - `name` (`sql-api-introspection-account-scoped.response.200.datasets.name`; string, required) — Dataset name used in SQL queries.
    - example: `"events.httpRequests"`
  - `title` (`sql-api-introspection-account-scoped.response.200.datasets.title`; string, required) — Human-readable title of the dataset.
    - example: `"HTTP Requests"`
  - `attributes` (`sql-api-introspection-account-scoped.response.200.datasets.attributes`; array of object, optional) — Present when `include_attributes` is true and the dataset supports attributes. Replaces `custom_attributes`, which is deprecated; while both exist, the two fields carry identical data.
    - `data_type` (`sql-api-introspection-account-scoped.response.200.datasets.attributes.data_type`; string, required) — ClickHouse type of the attribute value.
      - example: `"String"`
    - `name` (`sql-api-introspection-account-scoped.response.200.datasets.attributes.name`; string, required) — Attribute name.
  - `columns` (`sql-api-introspection-account-scoped.response.200.datasets.columns`; array of object, optional) — Present when `include_columns` is true, which also defaults to true when `dataset_name` is supplied.
    - `data_type` (`sql-api-introspection-account-scoped.response.200.datasets.columns.data_type`; string, required) — SQL data type of the column.
      - example: `"String"`
    - `description` (`sql-api-introspection-account-scoped.response.200.datasets.columns.description`; string, required) — Human-readable description of the column.
    - `hidden` (`sql-api-introspection-account-scoped.response.200.datasets.columns.hidden`; boolean, required) — Whether the column is de-emphasised in column listings. A presentation hint only: a hidden column is still returned here, is still selectable by name, and is still included by `SELECT *`.
    - `name` (`sql-api-introspection-account-scoped.response.200.datasets.columns.name`; string, required) — Column name used in SQL queries.
      - example: `"clientRequestPath"`
  - `custom_attributes` (`sql-api-introspection-account-scoped.response.200.datasets.custom_attributes`; array of object, optional, deprecated) — Deprecated. Use `attributes` instead. Present when `include_custom_attributes` is true and the dataset supports custom attributes.
    - `data_type` (`sql-api-introspection-account-scoped.response.200.datasets.custom_attributes.data_type`; string, required) — ClickHouse type of the attribute value.
      - example: `"String"`
    - `name` (`sql-api-introspection-account-scoped.response.200.datasets.custom_attributes.name`; string, required) — Attribute name.

### 400

The request is malformed, or authentication was rejected by the API gateway before the request reached the SQL service.

#### Example

```json
{
  "code": 0,
  "error_chain": [
    {
      "code": 0,
      "error_chain": [],
      "message": "string"
    }
  ],
  "message": "string"
}
```

One of the following:

- `analytics-sql_ApiErrorResponse`
  - `code` (`analytics-sql_ApiErrorResponse.code`; integer, required) — Machine-readable error code.
    - format: `int64` · minimum: `0`
  - `message` (`analytics-sql_ApiErrorResponse.message`; string, required) — Human-readable error message.
  - `error_chain` (`analytics-sql_ApiErrorResponse.error_chain`; array of object, optional) — Additional errors that caused this error.
    - `code` (`analytics-sql_ApiErrorResponse.error_chain.code`; integer, required) — Machine-readable error code.
      - format: `int64` · minimum: `0`
    - `message` (`analytics-sql_ApiErrorResponse.error_chain.message`; string, required) — Human-readable error message.
    - `error_chain` (`analytics-sql_ApiErrorResponse.error_chain.error_chain`; array of analytics-sql\_ApiErrorResponse, optional) — Additional errors that caused this error.
- `analytics-sql_GatewayApiErrorResponse`
  - `errors` (`analytics-sql_GatewayApiErrorResponse.errors`; array of object, required)
    - `code` (`analytics-sql_GatewayApiErrorResponse.errors.code`; integer, required) — Machine-readable error code.
      - format: `int64` · minimum: `0`
    - `message` (`analytics-sql_GatewayApiErrorResponse.errors.message`; string, required) — Human-readable error message.
    - `error_chain` (`analytics-sql_GatewayApiErrorResponse.errors.error_chain`; array of object, optional) — Additional errors that caused this error.
      - `code` (`analytics-sql_GatewayApiErrorResponse.errors.error_chain.code`; integer, required) — Machine-readable error code.
        - format: `int64` · minimum: `0`
      - `message` (`analytics-sql_GatewayApiErrorResponse.errors.error_chain.message`; string, required) — Human-readable error message.
      - `error_chain` (`analytics-sql_GatewayApiErrorResponse.errors.error_chain.error_chain`; array of analytics-sql\_ApiErrorResponse, optional) — Additional errors that caused this error.
  - `messages` (`analytics-sql_GatewayApiErrorResponse.messages`; array of object, required)
    - `code` (`analytics-sql_GatewayApiErrorResponse.messages.code`; integer, required) — Machine-readable error code.
      - format: `int64` · minimum: `0`
    - `message` (`analytics-sql_GatewayApiErrorResponse.messages.message`; string, required) — Human-readable error message.
    - `error_chain` (`analytics-sql_GatewayApiErrorResponse.messages.error_chain`; array of object, optional) — Additional errors that caused this error.
      - `code` (`analytics-sql_GatewayApiErrorResponse.messages.error_chain.code`; integer, required) — Machine-readable error code.
        - format: `int64` · minimum: `0`
      - `message` (`analytics-sql_GatewayApiErrorResponse.messages.error_chain.message`; string, required) — Human-readable error message.
      - `error_chain` (`analytics-sql_GatewayApiErrorResponse.messages.error_chain.error_chain`; array of analytics-sql\_ApiErrorResponse, optional) — Additional errors that caused this error.
  - `result` (`analytics-sql_GatewayApiErrorResponse.result`; object, required, nullable)
  - `success` (`analytics-sql_GatewayApiErrorResponse.success`; boolean, required)
    - one of `false`

### 403

Authentication failed or the caller does not have Account Analytics Read permission on the specified account.

#### Example

```text
Authorization error
```

#### Body (text/plain)

Type: `string`

### 422

The request could not be processed. This is returned when the account tag is invalid or unknown, when `include_custom_attributes` or `include_attributes` is set without a `dataset_name`, when a Workers Analytics Engine `dataset_name` is supplied alongside `include_wae=false` or contains characters a dataset name cannot contain, or when the supplied criteria match no dataset that this deployment can describe — either because no such dataset exists or because it is not describable here. The message names the criteria that matched nothing.

#### Example

```text
Input was invalid: There are no introspectable datasets matching the provided criteria (dataset_name=`events.nonexistent`)
```

#### Body (text/plain)

Type: `string`

### 500

An internal error occurred.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`

### 503

The authorization service is temporarily unavailable.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`


Source: https://developers.cloudflare.com/api/analytics/sql/accounts/introspection/methods/get/index.md
