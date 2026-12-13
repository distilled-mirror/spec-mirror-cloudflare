---
title: "Create a new collection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new collection

Path: API Reference › Cloudforce One › Stakeout › Collections

`POST /accounts/{account_id}/cloudforce-one/v2/collections`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/collections`

Creates a collection with four patterns: schema-only (empty collection), rows-only (inferred schema), schema+rows (validated data), or file upload (CSV/JSON/JSONL)

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_CollectionCreate.path.account_id`; string, required) — Account ID

## Request body (application/json)

Every option has:

- `name` (`<option>.name`; string, required)
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_]+$`
- `description` (`<option>.description`; string, optional)
  - maxLength: `500`
- `metadata` (`<option>.metadata`; object, optional)
- `project_id` (`<option>.project_id`; string, optional)
- `tags` (`<option>.tags`; array of string, optional)

Any of the following, each adding:

- `object` (`post_CollectionCreate.1`)
  - `columns` (`post_CollectionCreate.1.columns`; array of object, required)
    - `name` (`post_CollectionCreate.1.columns.name`; string, required)
      - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_]+$`
    - `type` (`post_CollectionCreate.1.columns.type`; string, required)
      - one of `"text"`, `"number"`, `"boolean"`, `"date"`
    - `default` (`post_CollectionCreate.1.columns.default`; object, optional, nullable) — Default value for the column (type depends on column type)
    - `required` (`post_CollectionCreate.1.columns.required`; boolean, optional)
      - default: `false`
- `object` (`post_CollectionCreate.2`)
  - `rows` (`post_CollectionCreate.2.rows`; array of object, required)
- `object` (`post_CollectionCreate.3`)
  - `columns` (`post_CollectionCreate.3.columns`; array of object, required)
    - `name` (`post_CollectionCreate.3.columns.name`; string, required)
      - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_]+$`
    - `type` (`post_CollectionCreate.3.columns.type`; string, required)
      - one of `"text"`, `"number"`, `"boolean"`, `"date"`
    - `default` (`post_CollectionCreate.3.columns.default`; object, optional, nullable) — Default value for the column (type depends on column type)
    - `required` (`post_CollectionCreate.3.columns.required`; boolean, optional)
      - default: `false`
  - `rows` (`post_CollectionCreate.3.rows`; array of object, required)

## Example request

```json
{
  "columns": [
    {
      "default": {},
      "name": "string",
      "required": false,
      "type": "text"
    }
  ],
  "description": "string",
  "metadata": {},
  "name": "string",
  "project_id": "string",
  "tags": [
    "string"
  ]
}
```

## Request body (multipart/form-data)

- `file` (`post_CollectionCreate.multipart-form-data.file`; string, required) — File to upload (CSV, JSON, or JSONL)
  - format: `binary`
- `name` (`post_CollectionCreate.multipart-form-data.name`; string, required) — Collection name (alphanumeric with underscores)
- `description` (`post_CollectionCreate.multipart-form-data.description`; string, optional) — Optional description
- `metadata` (`post_CollectionCreate.multipart-form-data.metadata`; string, optional) — Optional custom metadata as JSON object (e.g., '{"key":"value"}')
- `project_id` (`post_CollectionCreate.multipart-form-data.project_id`; string, optional) — Optional project ID
- `tags` (`post_CollectionCreate.multipart-form-data.tags`; string, optional) — Optional tags as JSON array (e.g., '["tag1","tag2"]')

### Example

```text
{
  "description": "string",
  "file": "<file>",
  "metadata": "string",
  "name": "string",
  "project_id": "string",
  "tags": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/collections \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"columns":[{"name":"<name>","type":"text"}],"name":"<name>"}'
```

## Responses

### 201

Collection created successfully

#### Example

```json
{
  "result": {
    "columns": [
      {
        "default_value": "string",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string",
        "position": 0,
        "required": true,
        "type": "text"
      }
    ],
    "created_at": "2019-08-24T14:15:22Z",
    "created_by": "string",
    "description": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "item_count": 0,
    "name": "string",
    "project_id": "string",
    "status": "ready",
    "tags": [
      "string"
    ],
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `result` (`post_CollectionCreate.response.201.result`; object, required)
  - `columns` (`post_CollectionCreate.response.201.result.columns`; array of object, required)
    - `default_value` (`post_CollectionCreate.response.201.result.columns.default_value`; string, required, nullable)
    - `id` (`post_CollectionCreate.response.201.result.columns.id`; string, required)
      - format: `uuid`
    - `name` (`post_CollectionCreate.response.201.result.columns.name`; string, required)
    - `position` (`post_CollectionCreate.response.201.result.columns.position`; integer, required)
      - minimum: `0`
    - `required` (`post_CollectionCreate.response.201.result.columns.required`; boolean, required)
    - `type` (`post_CollectionCreate.response.201.result.columns.type`; string, required)
      - one of `"text"`, `"number"`, `"boolean"`, `"date"`
  - `created_at` (`post_CollectionCreate.response.201.result.created_at`; string, required)
    - format: `date-time`
  - `created_by` (`post_CollectionCreate.response.201.result.created_by`; string, required)
  - `id` (`post_CollectionCreate.response.201.result.id`; string, required)
    - format: `uuid`
  - `item_count` (`post_CollectionCreate.response.201.result.item_count`; integer, required)
    - minimum: `0`
  - `name` (`post_CollectionCreate.response.201.result.name`; string, required)
  - `status` (`post_CollectionCreate.response.201.result.status`; string, required)
    - one of `"ready"`, `"processing"`, `"failed"`
  - `updated_at` (`post_CollectionCreate.response.201.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`post_CollectionCreate.response.201.result.description`; string, optional)
  - `project_id` (`post_CollectionCreate.response.201.result.project_id`; string, optional)
  - `tags` (`post_CollectionCreate.response.201.result.tags`; array of string, optional)
- `success` (`post_CollectionCreate.response.201.success`; boolean, required)
  - one of `true`

### 400

Invalid request - validation failed

### 409

Collection with this name already exists

### 413

File too large (max 10MB) or too many rows (max 300,000)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/collections/methods/create/index.md
