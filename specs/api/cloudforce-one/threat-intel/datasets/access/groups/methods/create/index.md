---
title: "Create an account group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an account group

Path: API Reference › Cloudforce One › Threat Intel › Datasets › Access › Groups

`POST /accounts/{account_id}/cloudforce-one/events/dataset/-/groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/-/groups`

Creates a named group of accounts. To give the group access to a dataset, use `threat-intel datasets access permissions create`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_GroupCreate.path.account_id`; string, required) — Account ID.

## Request body

- `description` (`post_GroupCreate.description`; string, required)
  - example: `"Cloudforce subscribers"`
- `name` (`post_GroupCreate.name`; string, required)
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
cf cloudforce-one threat-intel datasets access groups create \
    --description <description> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/-/groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"Cloudforce subscribers","name":"cloudforce-subscribers"}'
```

## Responses

### 200

Returns the created group.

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

- `createdAt` (`post_GroupCreate.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `description` (`post_GroupCreate.response.200.description`; string, required)
  - example: `"Cloudforce subscribers"`
- `name` (`post_GroupCreate.response.200.name`; string, required)
  - example: `"loudforce-subscribers"`
- `updatedAt` (`post_GroupCreate.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`post_GroupCreate.response.200.uuid`; string, required)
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

- `errors` (`post_GroupCreate.response.400.errors`; array of object, required)
  - `message` (`post_GroupCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_GroupCreate.response.400.result`; object, required)
- `success` (`post_GroupCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/access/groups/methods/create/index.md
