---
title: "Change a dataset permission"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change a dataset permission

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Permissions

`PUT /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/permissions/{grant_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/permissions/{grant_id}`

Changes the `role` of an access grant to `read` or `write`.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put_PermissionUpdate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`put_PermissionUpdate.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`
- `grant_id` (`put_PermissionUpdate.path.grant_id`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

## Request body

- `role` (`put_PermissionUpdate.role`; string, required)
  - one of `"read"`, `"write"` · example: `"read"`

## Example request

```json
{
  "role": "read"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access permissions update <grant-id> \
    --dataset-id <dataset-id> \
    --role <role>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/permissions/$GRANT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"role":"read"}'
```

## Responses

### 200

Permission updated successfully

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`put_PermissionUpdate.response.200.message`; string, optional)
- `success` (`put_PermissionUpdate.response.200.success`; boolean, optional)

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

- `errors` (`put_PermissionUpdate.response.400.errors`; array of object, required)
  - `message` (`put_PermissionUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`put_PermissionUpdate.response.400.result`; object, required)
- `success` (`put_PermissionUpdate.response.400.success`; boolean, required)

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

- `errors` (`put_PermissionUpdate.response.404.errors`; array of object, required)
  - `message` (`put_PermissionUpdate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`put_PermissionUpdate.response.404.result`; object, required)
- `success` (`put_PermissionUpdate.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/permissions/methods/update/index.md
