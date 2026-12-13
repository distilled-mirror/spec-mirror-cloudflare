---
title: "Update a tag relationship"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a tag relationship

Path: API Reference › Cloudforce One › Threat Intel › Tags › Relationships

`PATCH /accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/relationships/{rel_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/relationships/{rel_uuid}`

Updates the given fields of a tag relationship and leaves the other fields unchanged. `datasetId` is required.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_TagRelationshipUpdate.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`patch_TagRelationshipUpdate.path.tag_uuid`; string, required) — Tag UUID.
- `rel_uuid` (`patch_TagRelationshipUpdate.path.rel_uuid`; string, required) — Relationship UUID.
  - format: `uuid`

## Query parameters

- `datasetId` (`patch_TagRelationshipUpdate.query.datasetId`; string, required) — Dataset UUID containing the relationship.

## Request body

- `confidence` (`patch_TagRelationshipUpdate.confidence`; integer, optional, nullable) — Updated confidence. null clears it.
  - maximum: `100` · minimum: `0`
- `metadata` (`patch_TagRelationshipUpdate.metadata`; object, optional, nullable) — Updated metadata. null clears it.
- `type` (`patch_TagRelationshipUpdate.type`; string, optional) — Updated relationship type.
  - minLength: `1`

## Example request

```json
{
  "confidence": 100,
  "metadata": {},
  "type": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags relationships edit <rel-uuid> \
    --tag-uuid <tag-uuid> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/$TAG_UUID/relationships/$REL_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "datasetId=$DATASETID" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Returns the updated relationship.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`patch_TagRelationshipUpdate.response.200.result`; object, required)
- `success` (`patch_TagRelationshipUpdate.response.200.success`; boolean, required)
  - example: `true`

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

- `errors` (`patch_TagRelationshipUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_TagRelationshipUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_TagRelationshipUpdate.response.400.result`; object, required)
- `success` (`patch_TagRelationshipUpdate.response.400.success`; boolean, required)

### 404

Not Found.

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

- `errors` (`patch_TagRelationshipUpdate.response.404.errors`; array of object, required)
  - `message` (`patch_TagRelationshipUpdate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_TagRelationshipUpdate.response.404.result`; object, required)
- `success` (`patch_TagRelationshipUpdate.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/relationships/methods/edit/index.md
