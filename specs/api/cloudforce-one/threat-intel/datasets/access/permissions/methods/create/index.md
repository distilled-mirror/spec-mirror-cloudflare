---
title: "Grant access to a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Grant access to a dataset

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Permissions

`POST /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/permissions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/permissions`

Gives an account or account group (`subjectType` and `subjectId`) `read` or `write` access to a dataset.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_PermissionCreate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`post_PermissionCreate.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Request body

- `role` (`post_PermissionCreate.role`; string, required)
  - one of `"read"`, `"write"` · example: `"read"`
- `subjectId` (`post_PermissionCreate.subjectId`; string, required)
  - example: `"123"`
- `subjectType` (`post_PermissionCreate.subjectType`; string, required)
  - one of `"account"`, `"group"` · example: `"account"`

## Example request

```json
{
  "role": "read",
  "subjectId": "123",
  "subjectType": "account"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access permissions create <dataset-id> \
    --role <role> \
    --subject-id <subject-id> \
    --subject-type <subject-type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/permissions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"role":"read","subjectId":"123","subjectType":"account"}'
```

## Responses

### 200

Returns the created permission.

#### Example

```json
{
  "createdAt": "2022-04-01T00:00:00Z",
  "resourceId": "08846b9f-dba9-4410-be6f-cf883b5ea8d2",
  "resourceType": "dataset",
  "role": "read",
  "subjectId": "123",
  "subjectType": "account",
  "updatedAt": "2022-04-01T00:00:00Z",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `createdAt` (`post_PermissionCreate.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `resourceType` (`post_PermissionCreate.response.200.resourceType`; string, required)
  - one of `"dataset"` · example: `"dataset"`
- `role` (`post_PermissionCreate.response.200.role`; string, required)
  - one of `"read"`, `"write"` · example: `"read"`
- `subjectId` (`post_PermissionCreate.response.200.subjectId`; string, required)
  - example: `"123"`
- `subjectType` (`post_PermissionCreate.response.200.subjectType`; string, required)
  - one of `"account"`, `"group"` · example: `"account"`
- `updatedAt` (`post_PermissionCreate.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`post_PermissionCreate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `resourceId` (`post_PermissionCreate.response.200.resourceId`; string, optional) — The resource ID this permission applies to account_id or group_id
  - example: `"08846b9f-dba9-4410-be6f-cf883b5ea8d2"`

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`post_PermissionCreate.response.400.errors`; array of object, required)
  - `message` (`post_PermissionCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_PermissionCreate.response.400.result`; object, required)
- `success` (`post_PermissionCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/permissions/methods/create/index.md
