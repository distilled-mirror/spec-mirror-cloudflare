---
title: "List dataset permissions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List dataset permissions

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Permissions

`GET /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/permissions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/permissions`

Lists the access grants on a dataset.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PermissionList.path.account_id`; string, required) — Account ID.
- `dataset_id` (`get_PermissionList.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access permissions list \
    --dataset-id <dataset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/permissions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the list of permissions.

#### Example

```json
[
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
]
```

- `createdAt` (`get_PermissionList.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `resourceType` (`get_PermissionList.response.200.resourceType`; string, required)
  - one of `"dataset"` · example: `"dataset"`
- `role` (`get_PermissionList.response.200.role`; string, required)
  - one of `"read"`, `"write"` · example: `"read"`
- `subjectId` (`get_PermissionList.response.200.subjectId`; string, required)
  - example: `"123"`
- `subjectType` (`get_PermissionList.response.200.subjectType`; string, required)
  - one of `"account"`, `"group"` · example: `"account"`
- `updatedAt` (`get_PermissionList.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`get_PermissionList.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `resourceId` (`get_PermissionList.response.200.resourceId`; string, optional) — The resource ID this permission applies to account_id or group_id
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

- `errors` (`get_PermissionList.response.400.errors`; array of object, required)
  - `message` (`get_PermissionList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_PermissionList.response.400.result`; object, required)
- `success` (`get_PermissionList.response.400.success`; boolean, required)

### 404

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

- `errors` (`get_PermissionList.response.404.errors`; array of object, required)
  - `message` (`get_PermissionList.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_PermissionList.response.404.result`; object, required)
- `success` (`get_PermissionList.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/permissions/methods/list/index.md
