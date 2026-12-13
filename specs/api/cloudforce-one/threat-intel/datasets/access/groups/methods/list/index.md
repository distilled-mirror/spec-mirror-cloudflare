---
title: "List account groups"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account groups

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Groups

`GET /accounts/{account_id}/cloudforce-one/events/dataset/-/groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/-/groups`

Lists the account groups. A group is a set of accounts that can be given access to a dataset with `threat-intel datasets access permissions create`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_GroupList.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets access groups list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/-/groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the list of groups.

#### Example

```json
[
  {
    "createdAt": "2022-04-01T00:00:00Z",
    "description": "Cloudforce subscribers",
    "name": "loudforce-subscribers",
    "updatedAt": "2022-04-01T00:00:00Z",
    "uuid": "12345678-1234-1234-1234-1234567890ab"
  }
]
```

- `createdAt` (`get_GroupList.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `description` (`get_GroupList.response.200.description`; string, required)
  - example: `"Cloudforce subscribers"`
- `name` (`get_GroupList.response.200.name`; string, required)
  - example: `"loudforce-subscribers"`
- `updatedAt` (`get_GroupList.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`get_GroupList.response.200.uuid`; string, required)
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

- `errors` (`get_GroupList.response.400.errors`; array of object, required)
  - `message` (`get_GroupList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_GroupList.response.400.result`; object, required)
- `success` (`get_GroupList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/groups/methods/list/index.md
