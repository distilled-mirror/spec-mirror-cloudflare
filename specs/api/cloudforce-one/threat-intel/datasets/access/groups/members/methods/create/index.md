---
title: "Add an account to a group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add an account to a group

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Groups › Members

`POST /accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}/members`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/-/groups/{group_id}/members`

Adds an account to an account group. Identify the account by `accountId` or `accountTag`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_GroupMemberCreate.path.account_id`; string, required) — Account ID.
- `group_id` (`post_GroupMemberCreate.path.group_id`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

## Request body

- `accountId` (`post_GroupMemberCreate.accountId`; string, optional)
  - example: `"123"`
- `accountTag` (`post_GroupMemberCreate.accountTag`; string, optional)
  - example: `"5e785ae7a11e4c3c8df4bce13f1b9c02"`

## Example request

```json
{
  "accountId": "123",
  "accountTag": "5e785ae7a11e4c3c8df4bce13f1b9c02"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access groups members create <group-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/-/groups/$GROUP_ID/members \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"accountId":"123","accountTag":"5e785ae7a11e4c3c8df4bce13f1b9c02"}'
```

## Responses

### 200

Returns the created group member.

#### Example

```json
{
  "accountId": "123",
  "accountTag": "5e785ae7a11e4c3c8df4bce13f1b9c02",
  "createdAt": "2022-04-01T00:00:00Z",
  "updatedAt": "2022-04-01T00:00:00Z",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `accountId` (`post_GroupMemberCreate.response.200.accountId`; string, required)
  - example: `"123"`
- `uuid` (`post_GroupMemberCreate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `accountTag` (`post_GroupMemberCreate.response.200.accountTag`; string, optional)
  - example: `"5e785ae7a11e4c3c8df4bce13f1b9c02"`
- `createdAt` (`post_GroupMemberCreate.response.200.createdAt`; string, optional)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `updatedAt` (`post_GroupMemberCreate.response.200.updatedAt`; string, optional)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`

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

- `errors` (`post_GroupMemberCreate.response.400.errors`; array of object, required)
  - `message` (`post_GroupMemberCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_GroupMemberCreate.response.400.result`; object, required)
- `success` (`post_GroupMemberCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/groups/members/methods/create/index.md
