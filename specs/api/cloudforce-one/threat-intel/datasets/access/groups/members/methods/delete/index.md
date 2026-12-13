---
title: "Remove an account from a group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove an account from a group

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Groups › Members

`DELETE /accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}/members/{member_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}/members/{member_id}`

Removes an account from an account group.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_GroupMemberDelete.path.account_id`; string, required) — Account ID.
- `group_id` (`delete_GroupMemberDelete.path.group_id`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `member_id` (`delete_GroupMemberDelete.path.member_id`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access groups members delete <member-id> \
    --group-id <group-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/-/groups/$GROUP_ID/members/$MEMBER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the created group member.

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`delete_GroupMemberDelete.response.200.message`; string, optional)
- `success` (`delete_GroupMemberDelete.response.200.success`; boolean, optional)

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

- `errors` (`delete_GroupMemberDelete.response.400.errors`; array of object, required)
  - `message` (`delete_GroupMemberDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_GroupMemberDelete.response.400.result`; object, required)
- `success` (`delete_GroupMemberDelete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/groups/members/methods/delete/index.md
