---
title: "Revoke access to a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke access to a dataset

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Permissions

`DELETE /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/permissions/{grant_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/permissions/{grant_id}`

Removes an access grant from a dataset.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_PermissionDelete.path.account_id`; string, required) — Account ID.
- `dataset_id` (`delete_PermissionDelete.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`
- `grant_id` (`delete_PermissionDelete.path.grant_id`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access permissions delete <grant-id> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/permissions/$GRANT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Permission deleted successfully

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`delete_PermissionDelete.response.200.message`; string, optional)
- `success` (`delete_PermissionDelete.response.200.success`; boolean, optional)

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

- `errors` (`delete_PermissionDelete.response.400.errors`; array of object, required)
  - `message` (`delete_PermissionDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_PermissionDelete.response.400.result`; object, required)
- `success` (`delete_PermissionDelete.response.400.success`; boolean, required)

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

- `errors` (`delete_PermissionDelete.response.404.errors`; array of object, required)
  - `message` (`delete_PermissionDelete.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_PermissionDelete.response.404.result`; object, required)
- `success` (`delete_PermissionDelete.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/permissions/methods/delete/index.md
