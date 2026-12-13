---
title: "Get an account group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an account group

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Groups

`GET /accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}`

Returns an account group by its ID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_GroupRead.path.account_id`; string, required) — Account ID.
- `group_id` (`get_GroupRead.path.group_id`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access groups get <group-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/-/groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Return the group.

#### Example

```json
{
  "createdAt": "2022-04-01T00:00:00Z",
  "description": "Cloudforce subscribers",
  "members": [
    {
      "accountId": "123",
      "accountTag": "5e785ae7a11e4c3c8df4bce13f1b9c02",
      "createdAt": "2022-04-01T00:00:00Z",
      "updatedAt": "2022-04-01T00:00:00Z",
      "uuid": "12345678-1234-1234-1234-1234567890ab"
    }
  ],
  "name": "loudforce-subscribers",
  "updatedAt": "2022-04-01T00:00:00Z",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `createdAt` (`get_GroupRead.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `description` (`get_GroupRead.response.200.description`; string, required)
  - example: `"Cloudforce subscribers"`
- `members` (`get_GroupRead.response.200.members`; array of object, required)
  - `accountId` (`get_GroupRead.response.200.members.accountId`; string, required)
    - example: `"123"`
  - `uuid` (`get_GroupRead.response.200.members.uuid`; string, required)
    - example: `"12345678-1234-1234-1234-1234567890ab"`
  - `accountTag` (`get_GroupRead.response.200.members.accountTag`; string, optional)
    - example: `"5e785ae7a11e4c3c8df4bce13f1b9c02"`
  - `createdAt` (`get_GroupRead.response.200.members.createdAt`; string, optional)
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
  - `updatedAt` (`get_GroupRead.response.200.members.updatedAt`; string, optional)
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `name` (`get_GroupRead.response.200.name`; string, required)
  - example: `"loudforce-subscribers"`
- `updatedAt` (`get_GroupRead.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`get_GroupRead.response.200.uuid`; string, required)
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

- `errors` (`get_GroupRead.response.400.errors`; array of object, required)
  - `message` (`get_GroupRead.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_GroupRead.response.400.result`; object, required)
- `success` (`get_GroupRead.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/groups/methods/get/index.md
