---
title: "Delete an account group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an account group

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Groups

`DELETE /accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}`

Deletes an account group by its ID.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_GroupDelete.path.account_id`; string, required) — Account ID.
- `group_id` (`delete_GroupDelete.path.group_id`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access groups delete <group-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/-/groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Group deleted successfully.

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`delete_GroupDelete.response.200.message`; string, optional)
- `success` (`delete_GroupDelete.response.200.success`; boolean, optional)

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

- `errors` (`delete_GroupDelete.response.400.errors`; array of object, required)
  - `message` (`delete_GroupDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_GroupDelete.response.400.result`; object, required)
- `success` (`delete_GroupDelete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/groups/methods/delete/index.md
