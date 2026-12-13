---
title: "Create a tag relationship"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a tag relationship

Path: API Reference › Cloudforce One › Threat Intel › Tags › Relationships

`POST /accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/relationships`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/relationships`

Creates a relationship from a tag to an event or indicator (`targetType`) in the dataset given by `datasetId`. Relationships between two tags are not supported.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_TagRelationshipCreate.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`post_TagRelationshipCreate.path.tag_uuid`; string, required) — Tag UUID.

## Request body

- `datasetId` (`post_TagRelationshipCreate.datasetId`; string, required) — Dataset UUID where the relationship row will be stored (locates the Indicators DO).
  - minLength: `1`
- `targetId` (`post_TagRelationshipCreate.targetId`; string, required) — UUID of the target entity.
  - minLength: `1`
- `targetType` (`post_TagRelationshipCreate.targetType`; string, required) — Target type. "tag" is not allowed (tag↔tag relationships are not supported).
  - one of `"event"`, `"indicator"` · example: `"event"`
- `type` (`post_TagRelationshipCreate.type`; string, required) — Relationship type.
  - minLength: `1` · example: `"attributed-to"`
- `confidence` (`post_TagRelationshipCreate.confidence`; integer, optional) — Confidence score 0–100.
  - maximum: `100` · minimum: `0`
- `metadata` (`post_TagRelationshipCreate.metadata`; object, optional) — Arbitrary JSON metadata.

## Example request

```json
{
  "confidence": 100,
  "datasetId": "string",
  "metadata": {},
  "targetId": "string",
  "targetType": "event",
  "type": "attributed-to"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags relationships create <tag-uuid> \
    --dataset-id <dataset-id> \
    --target-id <target-id> \
    --target-type <target-type> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/$TAG_UUID/relationships \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"datasetId":"<datasetId>","targetId":"<targetId>","targetType":"event","type":"attributed-to"}'
```

## Responses

### 200

Returns the created relationship.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`post_TagRelationshipCreate.response.200.result`; object, required)
- `success` (`post_TagRelationshipCreate.response.200.success`; boolean, required)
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

- `errors` (`post_TagRelationshipCreate.response.400.errors`; array of object, required)
  - `message` (`post_TagRelationshipCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_TagRelationshipCreate.response.400.result`; object, required)
- `success` (`post_TagRelationshipCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/relationships/methods/create/index.md
