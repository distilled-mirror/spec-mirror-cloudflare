---
title: "Update an account group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an account group

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Groups

`PUT /accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}`

Replaces an account group's `name` and `description`.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put_GroupUpdate.path.account_id`; string, required) — Account ID.
- `group_id` (`put_GroupUpdate.path.group_id`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

## Request body

- `description` (`put_GroupUpdate.description`; string, required)
  - example: `"Cloudforce subscribers"`
- `name` (`put_GroupUpdate.name`; string, required)
  - example: `"cloudforce-subscribers"`

## Example request

```json
{
  "description": "Cloudforce subscribers",
  "name": "cloudforce-subscribers"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access groups update <group-id> \
    --description <description> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/-/groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"Cloudforce subscribers","name":"cloudforce-subscribers"}'
```

## Responses

### 200

Returns the updated group.

#### Example

```json
{
  "createdAt": "2022-04-01T00:00:00Z",
  "description": "Cloudforce subscribers",
  "name": "loudforce-subscribers",
  "updatedAt": "2022-04-01T00:00:00Z",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `createdAt` (`put_GroupUpdate.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `description` (`put_GroupUpdate.response.200.description`; string, required)
  - example: `"Cloudforce subscribers"`
- `name` (`put_GroupUpdate.response.200.name`; string, required)
  - example: `"loudforce-subscribers"`
- `updatedAt` (`put_GroupUpdate.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`put_GroupUpdate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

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

- `errors` (`put_GroupUpdate.response.400.errors`; array of object, required)
  - `message` (`put_GroupUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`put_GroupUpdate.response.400.result`; object, required)
- `success` (`put_GroupUpdate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/groups/methods/update/index.md
