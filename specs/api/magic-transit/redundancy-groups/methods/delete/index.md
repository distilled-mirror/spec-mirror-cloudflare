---
title: "Delete a Redundancy Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Redundancy Group

Path: API Reference › Magic Transit › Redundancy Groups

`DELETE /accounts/{account_id}/magic/redundancy_groups/{redundancy_group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/redundancy_groups/{redundancy_group_id}`

Deletes a redundancy group. Member tunnels are not deleted — their redundancy_group_id is cleared.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-redundancy-groups-delete-redundancy-group.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `redundancy_group_id` (`magic-redundancy-groups-delete-redundancy-group.path.redundancy_group_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit redundancy-groups delete <redundancy-group-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/redundancy_groups/$REDUNDANCY_GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Redundancy Group response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "deleted": true,
    "deleted_redundancy_group": {
      "created_on": "2019-08-24T14:15:22Z",
      "description": "Primary tunnel redundancy group",
      "id": "a1b2c3d4e5f647890a1b2c3d4e5f6789",
      "modified_on": "2019-08-24T14:15:22Z",
      "name": "primary-group"
    }
  },
  "success": true
}
```

- `errors` (`magic-redundancy-groups-delete-redundancy-group.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-redundancy-groups-delete-redundancy-group.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-redundancy-groups-delete-redundancy-group.response.200.errors.message`; string, required)
- `messages` (`magic-redundancy-groups-delete-redundancy-group.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-redundancy-groups-delete-redundancy-group.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-redundancy-groups-delete-redundancy-group.response.200.messages.message`; string, required)
- `result` (`magic-redundancy-groups-delete-redundancy-group.response.200.result`; object, required)
  - `deleted` (`magic-redundancy-groups-delete-redundancy-group.response.200.result.deleted`; boolean, required)
  - `deleted_redundancy_group` (`magic-redundancy-groups-delete-redundancy-group.response.200.result.deleted_redundancy_group`; object, required)
    - `created_on` (`magic-redundancy-groups-delete-redundancy-group.response.200.result.deleted_redundancy_group.created_on`; string, optional)
      - format: `date-time`
    - `description` (`magic-redundancy-groups-delete-redundancy-group.response.200.result.deleted_redundancy_group.description`; string, optional) — Optional description
      - example: `"Primary tunnel redundancy group"`
    - `id` (`magic-redundancy-groups-delete-redundancy-group.response.200.result.deleted_redundancy_group.id`; string, optional) — Redundancy group identifier
      - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
    - `modified_on` (`magic-redundancy-groups-delete-redundancy-group.response.200.result.deleted_redundancy_group.modified_on`; string, optional)
      - format: `date-time`
    - `name` (`magic-redundancy-groups-delete-redundancy-group.response.200.result.deleted_redundancy_group.name`; string, optional) — Human-readable name
      - example: `"primary-group"`
- `success` (`magic-redundancy-groups-delete-redundancy-group.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete Redundancy Group response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`magic-redundancy-groups-delete-redundancy-group.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-redundancy-groups-delete-redundancy-group.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-redundancy-groups-delete-redundancy-group.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-redundancy-groups-delete-redundancy-group.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/redundancy-groups/methods/delete/index.md
