---
title: "Queue table maintenance"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Queue table maintenance

Path: API Reference › Basin Catalog › Namespaces › Tables › Maintenance Configs

`POST /accounts/{account_id}/basin-catalog/{bucket_name}/namespaces/{namespace}/tables/{table_name}/maintenance-configs/{configuration_type}/queue`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/namespaces/{namespace}/tables/{table_name}/maintenance-configs/{configuration_type}/queue`

Queue maintenance for normal polling. This request does not start a run.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-queue-table-maintenance.path.account_id`; string, required) — Use this to identify the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-queue-table-maintenance.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`
- `namespace` (`basin-queue-table-maintenance.path.namespace`; string, required)
- `table_name` (`basin-queue-table-maintenance.path.table_name`; string, required)
- `configuration_type` (`basin-queue-table-maintenance.path.configuration_type`; string, required)
  - one of `"compaction"`, `"snapshot_expiration"`

## Request body

_Required._

- `request_id` (`basin-queue-table-maintenance.request_id`; string, optional, nullable)
  - format: `uuid`

## Example request

```json
{
  "request_id": "266ea41d-adf5-480b-af50-15b940c2b846"
}
```

## Code samples

### cf CLI

```cf
cf basin-catalog namespaces tables maintenance-configs queue <configuration-type> \
    --bucket-name <bucket-name> \
    --namespace <namespace> \
    --table-name <table-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/namespaces/$NAMESPACE/tables/$TABLE_NAME/maintenance-configs/$CONFIGURATION_TYPE/queue \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 202

Maintenance was queued for normal polling.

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
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "message": "string",
    "queued": true,
    "request_id": "266ea41d-adf5-480b-af50-15b940c2b846"
  }
}
```

- `errors` (`basin-queue-table-maintenance.response.202.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-queue-table-maintenance.response.202.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-queue-table-maintenance.response.202.errors.message`; string, required) — Describes the error.
- `messages` (`basin-queue-table-maintenance.response.202.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-queue-table-maintenance.response.202.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-queue-table-maintenance.response.202.messages.message`; string, required) — Contains the message text.
- `success` (`basin-queue-table-maintenance.response.202.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-queue-table-maintenance.response.202.result`; object, optional)
  - `message` (`basin-queue-table-maintenance.response.202.result.message`; string, required)
  - `queued` (`basin-queue-table-maintenance.response.202.result.queued`; boolean, required)
  - `request_id` (`basin-queue-table-maintenance.response.202.result.request_id`; string, optional, nullable)
    - format: `uuid`

### 400

Bad request.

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

- `errors` (`basin-queue-table-maintenance.response.400.errors`; array of object, optional)
  - `code` (`basin-queue-table-maintenance.response.400.errors.code`; integer, optional)
  - `message` (`basin-queue-table-maintenance.response.400.errors.message`; string, optional)
- `messages` (`basin-queue-table-maintenance.response.400.messages`; array of object, optional)
- `success` (`basin-queue-table-maintenance.response.400.success`; boolean, optional)
  - one of `false`

### 403

Forbidden.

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

- `errors` (`basin-queue-table-maintenance.response.403.errors`; array of object, optional)
  - `code` (`basin-queue-table-maintenance.response.403.errors.code`; integer, optional)
  - `message` (`basin-queue-table-maintenance.response.403.errors.message`; string, optional)
- `messages` (`basin-queue-table-maintenance.response.403.messages`; array of object, optional)
- `success` (`basin-queue-table-maintenance.response.403.success`; boolean, optional)
  - one of `false`

### 404

Table or maintenance configuration not found.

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

- `errors` (`basin-queue-table-maintenance.response.404.errors`; array of object, optional)
  - `code` (`basin-queue-table-maintenance.response.404.errors.code`; integer, optional)
  - `message` (`basin-queue-table-maintenance.response.404.errors.message`; string, optional)
- `messages` (`basin-queue-table-maintenance.response.404.messages`; array of object, optional)
- `success` (`basin-queue-table-maintenance.response.404.success`; boolean, optional)
  - one of `false`

### 409

Maintenance is currently assigned to an executor.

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

- `errors` (`basin-queue-table-maintenance.response.409.errors`; array of object, optional)
  - `code` (`basin-queue-table-maintenance.response.409.errors.code`; integer, optional)
  - `message` (`basin-queue-table-maintenance.response.409.errors.message`; string, optional)
- `messages` (`basin-queue-table-maintenance.response.409.messages`; array of object, optional)
- `success` (`basin-queue-table-maintenance.response.409.success`; boolean, optional)
  - one of `false`

### 429

Manual queue request limit reached.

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

- `errors` (`basin-queue-table-maintenance.response.429.errors`; array of object, optional)
  - `code` (`basin-queue-table-maintenance.response.429.errors.code`; integer, optional)
  - `message` (`basin-queue-table-maintenance.response.429.errors.message`; string, optional)
- `messages` (`basin-queue-table-maintenance.response.429.messages`; array of object, optional)
- `success` (`basin-queue-table-maintenance.response.429.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/namespaces/tables/maintenance-configs/methods/queue/index.md
