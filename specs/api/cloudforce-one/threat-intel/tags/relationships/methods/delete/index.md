---
title: "Delete a tag relationship"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a tag relationship

Path: API Reference › Cloudforce One › Threat Intel › Tags › Relationships

`DELETE /accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/relationships/{rel_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/relationships/{rel_uuid}`

Deletes a tag relationship by its UUID. `datasetId` is required. Returns `deleted: false` if the relationship doesn't exist.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_TagRelationshipDelete.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`delete_TagRelationshipDelete.path.tag_uuid`; string, required) — Tag UUID.
- `rel_uuid` (`delete_TagRelationshipDelete.path.rel_uuid`; string, required) — Relationship UUID.
  - format: `uuid`

## Query parameters

- `datasetId` (`delete_TagRelationshipDelete.query.datasetId`; string, required) — Dataset UUID containing the relationship.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags relationships delete <rel-uuid> \
    --tag-uuid <tag-uuid> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/$TAG_UUID/relationships/$REL_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "datasetId=$DATASETID"
```

## Responses

### 200

Returns whether the relationship was deleted.

#### Example

```json
{
  "result": {
    "deleted": true
  },
  "success": true
}
```

- `result` (`delete_TagRelationshipDelete.response.200.result`; object, optional)
  - `deleted` (`delete_TagRelationshipDelete.response.200.result.deleted`; boolean, optional)
- `success` (`delete_TagRelationshipDelete.response.200.success`; boolean, optional)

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

- `errors` (`delete_TagRelationshipDelete.response.400.errors`; array of object, required)
  - `message` (`delete_TagRelationshipDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_TagRelationshipDelete.response.400.result`; object, required)
- `success` (`delete_TagRelationshipDelete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/relationships/methods/delete/index.md
